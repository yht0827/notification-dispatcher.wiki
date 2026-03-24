# DB 레플리카 도입

단일 MySQL에서 읽기/쓰기가 경합한다. Master-Replica로 분리해 읽기를 Replica로 내리고, Master를 쓰기에 집중시킨다.

## 결론

- read-heavy에서는 Master의 `Com_select`가 85,883 → 212로 99.8% 감소하며, 읽기 부하가 Replica로 완전히 이동했다.
- mixed 워크로드에서는 평균 204ms → 163ms, p95 773ms → 474ms로 39% 개선되었다.
- 고부하(VU=100+) write 구간은 Replica만으로 해결되지 않으며, write path 별도 튜닝이 필요하다.

---

## 구조

### 라우팅 방식

Spring의 `AbstractRoutingDataSource`를 사용하여 트랜잭션의 `readOnly` 속성에 따라 DataSource를 분기한다. `LazyConnectionDataSourceProxy`로 트랜잭션 시작 후 실제 커넥션을 선택한다.

```java
@Override
protected Object determineCurrentLookupKey() {
    return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
        ? "replica"
        : "master";
}
```

### 라우팅 결정 기준

| 쿼리 유형 | 라우팅 | 사유 |
|---|---|---|
| INSERT / UPDATE | Master | 쓰기 |
| 일반 조회 (목록, 상세, 통계) | Replica | 읽기 부하 분산 |
| idempotency lookup | Master | write 직후 강한 일관성 필요 |
| read-after-write 민감 조회 | Master | 복제 지연으로 stale read 방지 |

### 비교 대상

| 항목 | 단일 DB | Master-Replica |
|---|---|---|
| 읽기/쓰기 경합 | 동일 인스턴스 경합 | 분리되어 경합 감소 |
| 장애 영향 | DB 다운 시 전체 불가 | Master 다운 시 읽기는 Replica 유지 |
| 복잡도 | 낮음 | 라우팅 설정 + 복제 지연 관리 필요 |

---

## 테스트 환경

| 항목 | 값 |
|---|---|
| EC2 App | `c6i.large` |
| RDS Primary | `notification-db-master` |
| RDS Replica | `notification-db-replica` |
| 시드 데이터 | notification_group 1,000건, notification 5,000건 |

---

## 측정 결과

### Read-Heavy 워크로드

VU=50, 60s, Sleep=0.2s. 조회 비중: groups 50% / receiver 35% / unread 15%.

| 구성 | RPS | 평균 | p95 | Master Com_select Δ | Replica Com_select Δ |
|---|---:|---:|---:|---:|---:|
| 단일 DB | 114.14/s | 93ms | 264ms | +85,883 | +157 |
| Master-Replica | 152.80/s | 124ms | 323ms | +212 | +78,250 |

Master의 `Com_select`가 85,883 → 212로 급감했다. 평균 응답시간이 소폭 증가한 것은 네트워크 홉이 하나 늘어난 영향이다. read-heavy에서 Replica의 역할은 응답 지연 개선보다 **Master 읽기 부하 분산**이다.

### Mixed 워크로드

VU=50, 60s, Sleep=0.2s. read 70% / write 30%, write receivers=1.

| 구성 | RPS | 평균 | p95 | Master Com_select Δ | Replica Com_select Δ |
|---|---:|---:|---:|---:|---:|
| 단일 DB | 122.69/s | 204ms | 773ms | +52,962 | +97 |
| Master-Replica | 136.57/s | 163ms | 474ms | +10,378 | +49,117 |

쓰기가 섞이자 Replica의 효과가 뚜렷해졌다. 단일 DB에서 읽기와 쓰기가 경합하며 p95가 773ms까지 올라갔지만, Master-Replica에서 읽기가 분리되면서 474ms로 개선됐다.

---

## 해석

**Read-Heavy vs Mixed**

read-heavy에서는 응답시간보다 Master 부하 분산이 효과다. 실제 운영은 mixed에 가깝기 때문에 Replica의 이점은 mixed 워크로드에서 나타난다.

**고부하 구간 한계**

VU=100+ mixed처럼 쓰기 부하가 커지는 구간에서는 Replica만으로 해결되지 않는다. 커넥션 풀, Outbox 폴링 등 쓰기 경로 별도 튜닝이 필요하다.

**캐시 대신 Replica를 선택한 이유**

사용자 조회(그룹 목록, 알림 상세 등)는 요청마다 cursor, groupId, receiverId 등 파라미터가 달라 캐시 HIT율이 낮다. 동일 요청이 반복되는 관리자 통계는 Redis 캐시를, 파라미터가 분산되는 사용자 조회는 Replica를 선택했다.
