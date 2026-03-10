# 캐시 전략 정리

## 요약

| 항목 | 결정 |
|------|------|
| 저장소 | Redis |
| 전략 | Cache-Aside (DB = source of truth) |
| TTL | 30s (안전망 역할, 최신성은 evict로 보장) |
| 무효화 | write 성공 후 evict |
| 스탬피드 대응 | 미적용 |

### 대상 엔드포인트

| 캐시 | 엔드포인트 | 캐시 키 |
|------|-----------|---------|
| Unread Count | `GET /notifications/unread-count?receiver=...` | `notification:unread-count:{clientId}:{base64url(receiver)}` |
| Group Detail | `GET /notifications/groups/{groupId}` | `notification:group-detail:{groupId}` |
| Notification Detail | `GET /notifications/{notificationId}` | `notification:detail:{notificationId}` |
| Group List (최신 60) | `GET /notifications/groups?size=20` | `notification:group-list:{clientId}:latest` |

## Cache-Aside 선택 이유

- DB가 정합성 원천이고, Redis는 조회 성능 최적화만 담당한다.
- 쓰기 성공 후 관련 키만 지우는 단순한 구조다.
- `@Cacheable` 대신 서비스/리포지토리에서 흐름을 명시적으로 드러내어 무효화 포인트를 관리하기 쉽다.

## 캐시 동작

### 조회 기준

**Unread Count** — `clientId + receiver` 기준, 최근 7일, `notification_read_status` row 없으면 unread.

**Group Detail** — `groupId` 기준, 최근 7일 대상만 캐시. 자식 알림의 `isRead/readAt` 포함 JSON 저장. stale hit 시 evict → DB fallback.

**Notification Detail** — `notificationId` 기준, 최근 7일 대상만 캐시. `isRead/readAt` 포함 JSON 저장. stale hit 시 evict → DB fallback.

**Group List** — `clientId`별 최신 60개를 한 키에 저장. `cursorId == null`이면 최신 60개를 캐시한 뒤 첫 슬라이스 반환. cursor가 60개 범위 안이면 DB 없이 slice 반환, 초과 시 DB fallback.

### TTL: 30s

- 읽음 처리나 상태 전이 직후 반영이 과도하게 늦어지지 않으면서, 캐시 이득도 확보할 수 있는 보수적 시작값이다.
- 최신성은 write 후 evict로 맞추고, TTL은 evict 누락 시 안전망 역할이다.

```yaml
notification:
  cache:
    unread-count-ttl: 30s
    group-detail-ttl: 30s
    notification-detail-ttl: 30s
    group-list-ttl: 30s
    group-list-latest-limit: 60
```

## 캐시 무효화

각 write 이벤트 성공 후 evict하는 키 목록:

| 이벤트 | evict 대상 |
|--------|-----------|
| 신규 알림 생성 | receiver unread count, clientId group list |
| 개별 읽음 처리 | notification detail, receiver unread count, groupId detail, clientId group list |
| 그룹 전체 읽음 | 그룹 내 notification detail, 그룹 내 receiver unread count, groupId detail, clientId group list |
| 발송 상태 전이 | notification detail, group detail, clientId group list |
| archive 실행 | 대상 notification detail, 대상 group detail, 대상 clientId group list (unread count는 별도 evict) |

### 조회 시 evict

일반 조회에서는 evict하지 않는다. 예외적으로 **group detail / notification detail**에서 cache hit이지만 최근 7일 범위를 벗어난 stale 데이터일 때만 evict → DB fallback으로 처리한다.

## 성능 테스트

조건: VU 15, 20s, `all-platform(false,false)`, benchmark 전용 seed 데이터.

### 응답 성능 비교

| Endpoint | 구분 | TPS | avg (ms) | p95 (ms) |
|----------|------|----:|--------:|---------:|
| Unread Count | DB only | 114.2 | 29.7 | 36.8 |
| | Redis | 130.2 | 13.2 | 23.5 |
| | **개선** | **+14%** | **-56%** | **-36%** |
| Group Detail | DB only | 115.2 | 27.6 | 39.3 |
| | Redis | 130.0 | 13.7 | 22.2 |
| | **개선** | **+13%** | **-50%** | **-44%** |
| Notification Detail | DB only | 116.3 | 26.9 | 37.5 |
| | Redis | 129.4 | 14.2 | 22.7 |
| | **개선** | **+11%** | **-47%** | **-39%** |
| Group List | DB only | 121.8 | 21.8 | 31.9 |
| | Redis | 130.6 | 13.4 | 22.0 |
| | **개선** | **+7%** | **-39%** | **-31%** |

### MySQL Query Rate

| DB only | Redis |
|---------|-------|
| <img width="500" alt="DB only - Query Rate" src="https://github.com/user-attachments/assets/b2f60922-9ed3-4674-b5e4-10ba5c83fb9f" /> | <img width="425" alt="Redis - Query Rate" src="https://github.com/user-attachments/assets/7a9dc994-2392-4c52-bba8-e124953c4903" /> |

쿼리 부하 ~500 → ~75 ops/s (약 85% 절감).

### MySQL CPU & Disk I/O

| DB only | Redis |
|---------|-------|
| <img width="500" alt="DB only - CPU & I/O" src="https://github.com/user-attachments/assets/49eb8aa9-83b1-47b3-85bf-d065756f1c37" /> | <img width="430" alt="Redis - CPU & I/O" src="https://github.com/user-attachments/assets/68812cc1-5a87-42d5-9ed6-43b768a8255d" /> |

CPU 19% → 10%, Write I/O ~7MB/s → 0에 수렴.

### HikariCP Connection Pool

| DB only | Redis |
|---------|-------|
| <img width="500" alt="DB only - HikariCP" src="https://github.com/user-attachments/assets/2524b90d-35e5-47b3-a17e-c45342fc24f5" /> | <img width="500" alt="Redis - HikariCP" src="https://github.com/user-attachments/assets/055dea09-f8a9-42b2-b9b7-658256b6d0a4" /> |

Active 커넥션 풀 대비 100% → 50%로 반감.

### 응답 시간

| DB only | Redis |
|---------|-------|
| <img width="500" alt="DB only - Response Time" src="https://github.com/user-attachments/assets/9b8f0d1b-7310-44d1-a806-b5f0bfcacb9b" /> | <img width="500" alt="Redis - Response Time" src="https://github.com/user-attachments/assets/cc618302-9d20-4b64-a21e-baac808a15f7" /> |

avg 22ms → 9.35ms (57% 단축), P99 206ms → 22.5ms (약 90% 개선).

### Redis 리소스

| Memory | Keyspace Hit/Miss |
|--------|-------------------|
| <img width="393" alt="Redis Memory" src="https://github.com/user-attachments/assets/fc5bd667-4bc5-4b72-82c1-7552e963a448" /> | <img width="391" alt="Redis Keyspace" src="https://github.com/user-attachments/assets/1f724a00-6d8e-477d-bca7-205ab96e57c1" /> |

메모리 사용 ~2MiB, hit rate 상승(5 → 15 ops/s), miss 0 유지.



