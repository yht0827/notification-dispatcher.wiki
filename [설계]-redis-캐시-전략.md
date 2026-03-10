# 캐시 전략 정리

## 결론

| 항목 | 현재 결정 |
|------|-----------|
| 현재 적용 캐시 | unread count, group detail, notification detail, group list latest 60 |
| 캐시 저장소 | Redis |
| 전략 | cache-aside |
| source of truth | DB |
| TTL | unread/detail/list 모두 `30s` |
| 캐시 무효화 | write 성공 후 evict |
| 목록 캐시 범위 | `clientId`별 최신 60개 |
| 스탬피드 대응 | 미적용 |

현재 캐시는 아래 4개 조회에만 적용한다.

- `GET /api/v1/notifications/unread-count?receiver=...`
- `GET /api/v1/notifications/groups/{groupId}`
- `GET /api/v1/notifications/{notificationId}`
- `GET /api/v1/notifications/groups` 최신 60개 슬라이스

## 조회 예제

HTTP 예제:

- [notification-api.http](/Users/ht/Desktop/notification-dispatcher/http/notification-api.http)

권장 확인 순서:

1. 첫 조회로 cold miss를 만든다.
2. 같은 요청을 한 번 더 호출해 warm hit를 본다.
3. 읽음 처리나 상태 전이 후 다시 조회해 evict가 실제로 반영되는지 본다.

현재 `.http` 예제에는 아래 흐름이 들어 있다.

1. unread count cold/warm
2. group detail cold/warm
3. notification detail cold/warm
4. group list latest 60 cold/warm

## 왜 cache-aside인가

현재 구조에서는 cache-aside가 가장 단순하고 안전하다.

1. DB가 최종 정합성 원천이다.
2. Redis는 조회 성능 최적화만 담당한다.
3. 쓰기 성공 후 관련 키만 지우면 된다.
4. `@Cacheable`보다 서비스/리포지토리에서 흐름을 명시적으로 드러내는 편이 무효화 포인트를 관리하기 쉽다.

즉 현재 캐시는 조회 가속과 DB 부하 완화를 위한 것이지, Redis를 진실 원천으로 쓰는 모델이 아니다.

## 현재 적용 범위

### 1. unread count 조회

엔드포인트:

```http
GET /api/v1/notifications/unread-count?receiver=user@example.com
```

구현 위치:

- [NotificationController.java](/Users/ht/Desktop/notification-dispatcher/api/src/main/java/com/example/api/controller/NotificationController.java)
- [NotificationQueryService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationQueryService.java)
- [NotificationUnreadCountCacheRepository.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/port/out/cache/NotificationUnreadCountCacheRepository.java)
- [NotificationUnreadCountCacheRepositoryImpl.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/repository/NotificationUnreadCountCacheRepositoryImpl.java)

조회 기준:

1. `clientId + receiver`
2. 최근 7일
3. `notification_read_status` row가 없으면 unread

### 2. group detail 조회

엔드포인트:

```http
GET /api/v1/notifications/groups/{groupId}
```

구현 위치:

- [NotificationQueryService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationQueryService.java)
- [NotificationGroupDetailCacheRepository.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/port/out/cache/NotificationGroupDetailCacheRepository.java)
- [NotificationGroupDetailCacheRepositoryImpl.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/repository/NotificationGroupDetailCacheRepositoryImpl.java)

조회 기준:

1. `groupId`
2. 최근 7일 상세 조회 대상만 캐시
3. 자식 알림의 `isRead/readAt`를 포함한 결과 전체를 JSON으로 저장
4. stale hit면 조회 중에 evict 후 DB fallback

### 3. notification detail 조회

엔드포인트:

```http
GET /api/v1/notifications/{notificationId}
```

구현 위치:

- [NotificationQueryService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationQueryService.java)
- [NotificationDetailCacheRepository.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/port/out/cache/NotificationDetailCacheRepository.java)
- [NotificationDetailCacheRepositoryImpl.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/repository/NotificationDetailCacheRepositoryImpl.java)

조회 기준:

1. `notificationId`
2. 최근 7일 상세 조회 대상만 캐시
3. `isRead/readAt`를 포함한 결과 전체를 JSON으로 저장
4. stale hit면 조회 중에 evict 후 DB fallback

### 4. group list 최신 60개 조회

엔드포인트:

```http
GET /api/v1/notifications/groups?size=20
```

구현 위치:

- [NotificationQueryService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationQueryService.java)
- [NotificationGroupListCacheRepository.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/port/out/cache/NotificationGroupListCacheRepository.java)
- [NotificationGroupListCacheRepositoryImpl.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/repository/NotificationGroupListCacheRepositoryImpl.java)

동작 방식:

1. `clientId`별 최신 60개를 한 키에 저장한다.
2. `cursorId == null`이면 최신 60개를 먼저 만들고 첫 슬라이스를 반환한다.
3. 이후 cursor가 이 최신 60개 안에서 해결되면 DB를 치지 않고 slice만 잘라 반환한다.
4. 더 깊은 cursor는 DB fallback으로 처리한다.

## 캐시 키

unread count:

```text
notification:unread-count:{clientId}:{base64url(receiver)}
```

group detail:

```text
notification:group-detail:{groupId}
```

notification detail:

```text
notification:detail:{notificationId}
```

group list latest:

```text
notification:group-list:{clientId}:latest
```

## TTL

현재 TTL:

```yaml
notification:
  cache:
    unread-count-ttl: 30s
    group-detail-ttl: 30s
    notification-detail-ttl: 30s
    group-list-ttl: 30s
    group-list-latest-limit: 60
```

설정 위치:

- [application.yml](/Users/ht/Desktop/notification-dispatcher/app/src/main/resources/application.yml)
- [NotificationCacheProperties.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/config/redis/NotificationCacheProperties.java)

### 왜 30초인가

`30초`는 보수적인 시작값이다.

1. unread count와 detail/list는 약간 stale해도 즉시 장애로 이어지지 않는다.
2. 너무 길면 읽음 처리나 상태 전이 직후 값 반영이 늦다.
3. 너무 짧으면 캐시 이득이 줄어든다.
4. 현재는 write 후 evict도 같이 하기 때문에 TTL은 안전망 역할에 가깝다.

즉 최신성은 주로 evict로 맞추고, TTL은 fallback이다.

## 캐시 무효화 시점

### 1. 신규 알림 생성

위치:

- [NotificationWriteService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationWriteService.java)

동작:

1. `request()` 성공
2. receiver별 unread count 캐시 삭제
3. `clientId`의 group list latest 캐시 삭제

### 2. 개별 읽음 처리

동작:

1. `markAsRead()` 성공
2. 해당 `notificationId` detail 캐시 삭제
3. 해당 notification의 receiver unread count 캐시 삭제
4. 해당 알림이 속한 `groupId` detail 캐시 삭제
5. 해당 그룹의 `clientId` list latest 캐시 삭제

### 3. 그룹 전체 읽음 처리

동작:

1. `markGroupAsRead()` 성공
2. 그룹 내 notification detail 캐시 삭제
3. 그룹 내 receiver unread count 캐시 삭제
4. 해당 `groupId` detail 캐시 삭제
5. 해당 그룹의 `clientId` list latest 캐시 삭제

### 4. 발송 상태 전이

위치:

- [NotificationDispatchService.java](/Users/ht/Desktop/notification-dispatcher/application/src/main/java/com/example/application/service/NotificationDispatchService.java)

동작:

1. notification 상태 변경 성공
2. 해당 notification detail 캐시 삭제
3. 해당 group detail 캐시 삭제
4. 해당 `clientId` list latest 캐시 삭제

### 5. archive 실행

위치:

- [NotificationArchiveService.java](/Users/ht/Desktop/notification-dispatcher/infrastructure/src/main/java/com/example/infrastructure/polling/NotificationArchiveService.java)

동작:

1. archive/delete 대상 notification detail 캐시 삭제
2. archive/delete 대상 group detail 캐시 삭제
3. archive/delete 대상 group들의 `clientId` list latest 캐시 삭제
4. unread count는 개별 receiver 재계산 대상이라 별도 evict로 정리 가능

## 조회 시 evict 동작

일반 조회 hit/miss마다 evict를 하지는 않는다.

- `unread count`: 조회 중 evict 없음
- `group list latest 60`: 조회 중 evict 없음
- `group detail` / `notification detail`: cache hit인데 최근 7일 범위를 벗어난 stale 데이터일 때만 조회 중 evict 후 DB fallback

즉 detail 계열의 조회 중 evict는 stale cleanup 용도다.

## 캐시 성능 테스트

원본 결과:

- [summary.json](/Users/ht/Desktop/notification-dispatcher/results/cache-benchmark-r1/summary.json)
- [summary.md](/Users/ht/Desktop/notification-dispatcher/results/cache-benchmark-r1/summary.md)
- [run-cache-benchmark.sh](/Users/ht/Desktop/notification-dispatcher/scripts/run-cache-benchmark.sh)

조건:

1. `DB only` vs `Redis warm hit`
2. `VU15`
3. `20s`
4. `all-platform(false,false)`
5. benchmark 전용 seed 데이터

### 결과 요약

| Endpoint | Mode | TPS | avg(ms) | p95(ms) | Error | Hikari Active(avg) | DB Threads(avg) | DB CPU(avg) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Unread Count | DB only | 114.160 | 29.7 | 36.8 | 0.0000 | 0.40 | 2.20 | 0.120 |
| Unread Count | Redis warm hit | 130.165 | 13.2 | 23.5 | 0.0000 | 0.40 | 2.00 | 0.096 |
| Unread Count | Delta | TPS +14.02% | avg +55.45% | p95 +36.07% |  |  |  |  |
| Group Detail | DB only | 115.201 | 27.6 | 39.3 | 0.0000 | 22.20 | 3.20 | 0.227 |
| Group Detail | Redis warm hit | 129.952 | 13.7 | 22.2 | 0.0000 | 2.80 | 2.00 | 0.102 |
| Group Detail | Delta | TPS +12.80% | avg +50.46% | p95 +43.51% |  |  |  |  |
| Notification Detail | DB only | 116.299 | 26.9 | 37.5 | 0.0000 | 12.20 | 2.20 | 0.276 |
| Notification Detail | Redis warm hit | 129.390 | 14.2 | 22.7 | 0.0000 | 0.00 | 2.00 | 0.080 |
| Notification Detail | Delta | TPS +11.26% | avg +47.13% | p95 +39.32% |  |  |  |  |
| Group List Latest 60 | DB only | 121.793 | 21.8 | 31.9 | 0.0000 | 0.80 | 2.40 | 0.220 |
| Group List Latest 60 | Redis warm hit | 130.593 | 13.4 | 22.0 | 0.0000 | 2.20 | 2.00 | 0.065 |
| Group List Latest 60 | Delta | TPS +7.23% | avg +38.81% | p95 +31.03% |  |  |  |  |

## 유지 판단

### unread count

유지한다.

이유:

1. 구현이 단순하다.
2. 성능 이득이 명확하다.
3. invalidation 포인트가 관리 가능하다.

### group detail

유지한다.

이유:

1. payload가 크고 캐시 효과가 확실하다.
2. DB/Hikari 압박 감소가 크다.
3. 키가 `groupId` 단일이라 관리가 쉽다.

### notification detail

유지한다.

이유:

1. 구현 복잡도가 낮다.
2. 응답 시간과 DB CPU가 눈에 띄게 줄었다.

### group list latest 60

유지한다.

이유:

1. 개선폭은 detail 계열보다 작지만 여전히 TPS, avg, p95가 개선됐다.
2. 캐시 범위를 `최신 60개`로 제한해서 무효화 복잡도를 통제할 수 있다.
3. cursor 전체 캐시가 아니라 latest window 캐시라 리스크가 낮다.

즉 현재 판단은 **4개 모두 유지**다.

## Redis 모니터링

현재 Redis 모니터링은 이미 붙어 있다.

- Prometheus scrape:
  - [prometheus.yml](/Users/ht/Desktop/notification-dispatcher/docker/prometheus/prometheus.yml)
  - `job_name: redis`
- exporter:
  - [docker-compose.local.yml](/Users/ht/Desktop/notification-dispatcher/docker/docker-compose.local.yml)
  - `notification-redis-exporter`
- Grafana dashboard:
  - [load-test.json](/Users/ht/Desktop/notification-dispatcher/docker/grafana/provisioning/dashboards/load-test.json)

현재 바로 볼 수 있는 지표:

1. `Redis Memory`
   - `redis_memory_used_bytes`
   - `redis_memory_used_peak_bytes`
2. `Connected Clients`
   - `redis_connected_clients`
   - `redis_blocked_clients`
3. `Commands/s`
   - `rate(redis_commands_processed_total[1m])`
4. `Keyspace Hit/Miss`
   - `rate(redis_keyspace_hits_total[1m])`
   - `rate(redis_keyspace_misses_total[1m])`

현재 판단:

1. 메모리 사용량은 unread/detail/list 캐시 추가 후 오버헤드를 보는 데 충분하다.
2. `Commands/s`는 DB only 대비 Redis hit 시 Redis 부하가 얼마나 늘었는지 보는 기본 지표로 충분하다.
3. `Connected/Blocked clients`는 캐시 조회 폭주나 연결 문제를 보는 데 충분하다.
4. `Keyspace Hit/Miss`는 warm hit 비율이 실제로 올라가는지 보는 가장 직접적인 지표다.

추가 권장 지표:

1. 필요하면 `hit ratio`
2. `evicted keys`

즉 현재 단계에선 `memory`, `commands/s`, `clients`, `hit/miss`까지 보면 충분하고, 그 다음이 필요하면 `hit ratio`, `evicted keys`를 추가하면 된다.

## 하지 않는 것

1. `notification` 전체 목록 deep cursor 캐시
2. unread count Redis `INCR/DECR` source-of-truth 모델
3. cache stampede 대응

이유:

1. 현재는 `cache-aside + TTL + write 후 evict`면 충분하다.
2. hot-key/read 폭주 구조가 아직 확인되지 않았다.
3. 복잡도 대비 우선순위가 낮다.
