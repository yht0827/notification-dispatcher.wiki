# Redis 캐시 전략

## 1. 목적
 
관리자 페이지의 통계 조회 API에 Redis 캐시를 도입하여 DB 부하를 줄이고 응답 속도를 개선한다. 캐시 전략, TTL 선택 근거, 무효화 정책을 정리한다.
 
## 2. 결론
 
**관리자 조회 API에 Redis 캐시(TTL=60s)를 적용한다.**
 
- 글로벌 stats: 평균 721ms → 35ms, RPS 53 → 210으로 개선
- clientId별 stats: 평균 3.13s → 58ms, RPS 14 → 192로 개선
- 캐시 무효화는 상태 변경 후 `AFTER_COMMIT`에서 `evictAll()`로 처리
 
---
 
## 3. 캐시 대상
 
| API | 설명 | 캐시 적용 |
|---|---|---|
| `GET /api/admin/v1/stats` | 글로벌 발송 통계 | 적용 |
| `GET /api/admin/v1/stats/{clientId}` | clientId별 발송 통계 | 적용 |
| 쓰기 API | 발송/수정 등 | 미적용 |
 
관리자 페이지의 읽기 API만 캐시 대상이다. 쓰기 API는 캐시를 거치지 않고 DB에 직접 반영한다.
 
---
 
## 4. 캐시 전략
 
### 4.1 패턴: Cache-Aside
 
```
요청 → Redis 조회
  ├─ HIT  → Redis 값 반환 (DB 미접근)
  └─ MISS → DB 조회 → Redis 저장 (TTL=60s) → 반환
```
 
Cache-Aside를 선택한 이유는 애플리케이션이 캐시 적재 시점을 직접 제어할 수 있고, Redis 장애 시 DB fallback이 자연스럽기 때문이다.
 
### 4.2 검토했지만 채택하지 않은 패턴
 
| 패턴 | 미채택 사유 |
|---|---|
| Write-Through | 관리자 조회는 읽기 위주라 쓰기 시점 캐시 갱신의 이점이 적음 |
| Write-Behind | 비동기 쓰기 복잡도 대비 이점이 없음 (조회 캐시이므로) |
| Read-Through | Cache-Aside와 유사하나 캐시 라이브러리 의존이 늘어남 |
 
### 4.3 캐시 무효화
 
| 전략 | 설명 |
|---|---|
| TTL 만료 | 60초 후 자동 만료, 다음 조회 시 DB에서 재적재 |
| 이벤트 기반 무효화 | 상태 변경 트랜잭션의 `AFTER_COMMIT`에서 `evictAll()` 호출 |
 
TTL 만료가 기본이고, 쓰기 작업 후에는 이벤트 기반으로 즉시 무효화하여 stale 데이터 노출을 최소화한다.
 
### 4.4 Redis 장애 시 동작
 
Cache-Aside 패턴이므로 Redis 장애 시 모든 요청이 DB로 fallback된다. 관리자 페이지 트래픽은 전체 대비 미미하므로 DB에 큰 부담은 없다.
 
---
 
## 5. 코드 구조
 
### 5.1 설정
 
```yaml
cache:
  stats:
    enabled: true       # false면 DB 직접 조회, true면 Redis 캐시 적용
    ttl-seconds: 60
```
 
### 5.2 관련 클래스
 
| 클래스 | 역할 |
|---|---|
| `CachedAdminNotificationStatsService` | cache off → DB 직접 조회, cache on → `RedisStatsCache`를 통해 hit/miss 처리 |
| `RedisStatsCache` | Redis key 조회, miss 시 loader 실행 후 TTL과 함께 저장 |
| `AdminStatsChangedEvent` | 관리자 통계 변경 이벤트 |
| `AdminStatsCacheEvictionListener` | `AFTER_COMMIT` 시점에 `evictAll()` 실행 |
 
### 5.3 핵심 코드
 
```java
// CachedAdminNotificationStatsService
if (!cacheProperties.enabled()) {
    return NotificationStatsResult.from(statsRepository.countByStatus());
}
return cache.get(RedisStatsCache.allKey(),
    () -> NotificationStatsResult.from(statsRepository.countByStatus()));
```
 
```java
// RedisStatsCache — hit/miss 처리
NotificationStatsResult cached =
    (NotificationStatsResult) objectRedisTemplate.opsForValue().get(redisKey);
if (cached != null) {
    return cached;
}
NotificationStatsResult result = loader.get();
objectRedisTemplate.opsForValue().set(
    redisKey, result, cacheProperties.resolveTtlSeconds(), TimeUnit.SECONDS);
return result;
```
 
```java
// AdminStatsCacheEvictionListener — 쓰기 후 캐시 무효화
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onAdminStatsChanged(AdminStatsChangedEvent event) {
    cache.evictAll();
}
```
 
---
 
## 6. 테스트 환경
 
| 항목 | 값 |
|---|---|
| EC2 App | `c6i.large` |
| DB | RDS Primary + Read Replica |
| Redis | EC2 내부 `notification-redis` |
| 시드 데이터 | notification_group 10,000건, notification 100,000건 |
 
---
 
## 7. 측정 결과
 
### 7.1 글로벌 stats 비교
 
| 구성 | http_reqs | RPS | 평균 | p95 | Master Com_select Δ | Replica Com_select Δ | Redis hits Δ | Redis misses Δ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| DB only | 3,270 | 53.82/s | 721.82ms | 991.59ms | +159 | +3,420 | 0 | 0 |
| Redis cache (60s) | 12,632 | 210.12/s | 35.90ms | 104.70ms | +154 | +165 | +12,597 | +35 |
 
캐시 적용 후 평균 응답시간이 **95% 감소**(721 → 35ms)하고, RPS가 **4배** 증가했다. Replica의 Com_select가 3,420 → 165로 급감하여 DB 읽기 부하가 대부분 Redis로 이동했다.
 
### 7.2 TTL별 비교
 
| TTL | RPS | 평균 | p95 | Replica Com_select Δ | Redis hits Δ | Redis misses Δ |
|---:|---:|---:|---:|---:|---:|---:|
| 5s | 200.36/s | 47.27ms | 105.05ms | +789 | +17,469 | +622 |
| 15s | 209.63/s | 36.38ms | 102.44ms | +478 | +18,657 | +254 |
| 30s | 212.38/s | 33.38ms | 101.48ms | +298 | +19,034 | +125 |
| 60s | 214.53/s | 31.01ms | 101.87ms | +263 | +19,250 | +88 |
 
TTL을 늘릴수록 miss가 줄고 HIT율이 올라간다. 30s와 60s의 성능 차이는 크지 않지만, 60s가 miss 88건으로 가장 안정적이다. 관리자 대시보드 성격상 60초 이내의 데이터 지연은 허용 가능하므로 **TTL=60s를 채택한다.**
 
### 7.3 clientId별 stats 비교
 
| 구성 | http_reqs | RPS | 평균 | p95 | 실패율 |
|---|---:|---:|---:|---:|---:|
| DB only | 917 | 14.81/s | 3.13s | 4.35s | 0% |
| Redis cache (60s) | 11,546 | 192.04/s | 58.08ms | 111.09ms | 0% |
 
clientId별 stats는 글로벌보다 쿼리가 무거워 캐시 효과가 더 극적이다. 평균 응답시간이 **98% 감소**(3.13s → 58ms), RPS가 **13배** 증가했다.
 
---
 
## 8. 해석
 
### 왜 60초인가
 
- TTL 5s는 miss가 622건으로 잦아 DB 부하 감소 효과가 반감된다.
- TTL 30s와 60s는 성능 차이가 작지만, 60s가 miss 88건으로 가장 안정적이다.
- 관리자가 통계를 확인하는 주기는 분 단위 이상이므로, 60초 지연은 운영상 문제가 없다.
 
### 글로벌 vs clientId별
 
글로벌 stats는 단일 쿼리라 DB only에서도 721ms로 견딜 만하지만, clientId별 stats는 3.13s로 캐시 없이는 사실상 운영이 어렵다. 캐시의 가치는 clientId별 조회에서 더 크게 나타난다.
 
---
 
## 9. 최종 설정
 
```yaml
cache:
  stats:
    enabled: true
    ttl-seconds: 60
```
 
| 항목 | 값 |
|---|---|
| 캐시 패턴 | Cache-Aside |
| TTL | 60s |
| 무효화 | `AFTER_COMMIT` 시점 `evictAll()` |
| Redis 장애 시 | DB fallback (자동) |