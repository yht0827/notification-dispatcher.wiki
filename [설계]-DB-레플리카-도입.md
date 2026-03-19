
## 1. 목적
 
단일 MySQL 인스턴스에서 읽기/쓰기가 모두 처리되는 구조를 Master-Replica로 분리하여, 조회 성능을 개선하고 읽기/쓰기 부하를 분산한다.
 
## 2. 결론
 
**Master-Replica 구조를 채택한다.**
 
- read-heavy에서는 Master의 `Com_select`가 85,883 → 212로 **99.8% 감소**하며, 읽기 부하가 Replica로 완전히 이동했다.
- mixed 워크로드에서는 평균 204ms → 163ms, p95 773ms → 474ms로 **39% 개선**되었다.
- 고부하(VU=100+) write 구간은 Replica만으로 해결되지 않으며, write path 별도 튜닝이 필요하다.
 
---
 
## 3. 구조 설명
 
### 3.1 라우팅 방식
 
Spring의 `AbstractRoutingDataSource`를 사용하여 트랜잭션의 `readOnly` 속성에 따라 DataSource를 분기한다. `LazyConnectionDataSourceProxy`로 트랜잭션 시작 후 실제 커넥션을 선택한다.
 
```java
@Override
protected Object determineCurrentLookupKey() {
    return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
        ? "slave"
        : "master";
}
```
 
| 설정값 | 동작 |
|---|---|
| `routing.enabled=false` | 단일 DB (모든 쿼리가 Master로) |
| `routing.enabled=true` | readOnly=true → Replica, 나머지 → Master |
 
### 3.2 API별 라우팅 매핑
 
| 경로 | 라우팅 | 사유 |
|---|---|---|
| `POST /notifications` | Master | write 경로 |
| `PATCH /notifications/{id}/read` | Master | 상태 변경 write |
| `PATCH /notifications/groups/{groupId}/read` | Master | 상태 변경 write |
| `GET /notifications/groups` | Replica | `NotificationQueryService` readOnly |
| `GET /notifications/groups/{groupId}` | Replica | readOnly |
| `GET /notifications/groups/{groupId}/detail` | Replica | readOnly |
| `GET /notifications/receiver` | Replica | readOnly |
| `GET /notifications/{id}` | Replica | readOnly |
| `GET /notifications/unread-count` | Replica | readOnly (write 직후 최신성 필요 시 Master 승격 가능) |
| 관리자 stats (cache miss) | Replica | `AdminNotificationStatsService` readOnly |
| 관리자 stats (cache hit) | Redis | DB 미조회 |
| idempotency lookup | Master | stale read 방지, 강한 일관성 필요 |
 
### 3.3 라우팅 관련 코드 구조
 
| 클래스 | 역할 |
|---|---|
| `DataSourceRoutingConfig` | Master/Replica DataSource 빈 등록, `LazyConnectionDataSourceProxy` 설정 |
| `RoutingDataSource` | `readOnly` 여부에 따라 Master/Replica 분기 |
| `NotificationQueryService` | 클래스 레벨 `@Transactional(readOnly = true)`, 일반 조회 → Replica |
| `AdminNotificationStatsService` | `readOnly = true`, cache miss 시 Replica 조회 |
| `CachedAdminNotificationStatsService` | cache hit → Redis, miss → Replica |
| `NotificationIdempotencyLookupService` | `@Transactional` (readOnly 아님), Master 고정 |
 
---
 
## 4. 비교 대상
 
| 항목 | 단일 DB | Master-Replica |
|---|---|---|
| 읽기 경로 | Master | Replica |
| 쓰기 경로 | Master | Master |
| 읽기/쓰기 경합 | 동일 인스턴스에서 경합 | 분리되어 경합 감소 |
| 장애 영향 | DB 다운 시 전체 불가 | Master 다운 시 쓰기 불가, Replica로 읽기 유지 |
| 복잡도 | 낮음 | 라우팅 설정 + 복제 지연 관리 필요 |
 
---
 
## 5. 테스트 환경
 
| 항목 | 값 |
|---|---|
| EC2 App | `c6i.large` |
| RDS Primary | `notification-db-master` |
| RDS Replica | `notification-db-replica` |
| 시드 데이터 | notification_group 1,000건, notification 5,000건 |
 
---
 
## 6. 측정 결과
 
### 6.1 Read-Heavy 워크로드
 
**조건:** VU=50, Duration=60s, Sleep=0.2s, groups 50% / receiver 35% / unread 15%
 
| 구성 | http_reqs | RPS | 평균 | p95 | 실패율 | Master Com_select Δ | Replica Com_select Δ |
|---|---:|---:|---:|---:|---:|---:|---:|
| 단일 DB | 10,186 | 114.14/s | 93.17ms | 264.76ms | 0.01% | +85,883 | +157 |
| Master-Replica | 9,215 | 152.80/s | 124.55ms | 323.17ms | 0.00% | +212 | +78,250 |
 
Master의 `Com_select`가 85,883 → 212로 급감했다. 읽기 부하가 거의 전량 Replica로 이동한 것을 확인할 수 있다. 평균 응답시간은 단일 DB가 더 낮았는데, 이는 네트워크 홉이 하나 늘어난 영향이다. read-heavy에서 레플리카의 핵심 가치는 latency 개선보다 **Master read offload**에 있다.
 
### 6.2 Mixed 워크로드
 
**조건:** VU=50, Duration=60s, Sleep=0.2s, read 70% / write 30%, write receivers=1
 
| 구성 | http_reqs | RPS | 평균 | p95 | 실패율 | Master Com_select Δ | Replica Com_select Δ |
|---|---:|---:|---:|---:|---:|---:|---:|
| 단일 DB | 7,394 | 122.69/s | 204.87ms | 773.47ms | 0.00% | +52,962 | +97 |
| Master-Replica | 8,230 | 136.57/s | 163.57ms | 474.82ms | 0.00% | +10,378 | +49,117 |
 
쓰기가 섞이자 레플리카의 효과가 뚜렷해졌다. 단일 DB에서는 읽기와 쓰기가 같은 인스턴스에서 경합하면서 p95가 773ms까지 올라갔지만, Master-Replica에서는 읽기가 분리되면서 p95가 474ms로 개선되었다. Master의 Com_select도 52,962 → 10,378로 줄어 쓰기 트랜잭션의 경합이 감소했다.
 
---
 
## 7. 해석
 
### Read-Heavy vs Mixed
 
read-heavy에서는 레플리카가 Master의 읽기 부하를 흡수하지만, 응답시간 자체는 단일 DB와 비슷하거나 약간 느리다. 반면 mixed 워크로드에서는 읽기/쓰기 경합이 해소되면서 평균, p95, RPS 모두 개선되었다. 실제 운영은 mixed에 가까우므로 레플리카의 실질적 이점은 mixed에서 나타난다.
 
### 고부하 구간 한계
 
read-heavy와 일반 mixed에서는 Replica의 offload 가치가 충분하다. 다만 VU=100+ mixed처럼 write pressure가 커지는 구간에서는 Replica만으로 해결되지 않으며, write path 별도 튜닝(커넥션 풀, Outbox 폴링 등)이 필요하다. 현재 결론은 **라우팅 유지 + 고부하 write path 별도 튜닝**이다.
 
---
 
## 8. 최종 설정
 
```yaml
datasource:
  routing:
    enabled: true
```
 
| 쿼리 유형 | 라우팅 | 사유 |
|---|---|---|
| INSERT / UPDATE | Master | 쓰기는 Master만 가능 |
| 일반 조회 (목록, 통계) | Replica | 읽기 부하 분산 |
| idempotency lookup | Master | write 직후 read 정합성 필요 |
| read-after-write 민감 조회 | Master | 복제 지연으로 인한 stale read 방지 |