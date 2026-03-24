# Outbox Batch Size

## 1. 목적

`outbox.batch-size`와 `outbox.poll-interval-millis`의 운영 기본값을 결정한다. poller 처리량보다 API 요청 처리와 DB 자원을 두고 얼마나 경쟁하는지를 봤다.

## 2. 결론

**`outbox.batch-size=200`, `outbox.poll-interval-millis=500`**

- `200/500`이 단건·다중 수신 모두에서 baseline(`100/1000`)보다 나았다.
- 안정성 우선이면 `100/1000`도 된다.

---

## 3. 테스트 환경

### 3.1 인프라

| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, single consumer |

### 3.2 애플리케이션 설정

| 항목 | 값 |
|---|---|
| Consumer | `concurrency=4`, `prefetch=10` |
| Hikari | `maximum-pool-size=30` |
| Retry | `1회, 0ms` |
| Circuit Breaker | `failure-rate=50%, sliding-window=20, open=10s` |
| Rate Limiter | `60 req/s` |
| Feign Timeout | `connect=1000ms`, `read=5000ms` |

### 3.3 Mock 설정

| 항목 | 값 |
|---|---|
| 응답 모드 | ALWAYS_SUCCESS |
| 지연 | fixed 100ms |
| 실패 / Rate Limit | off / off |

### 3.4 워크로드

| 항목 | 값 |
|---|---|
| VU | 50 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 WORK·WAIT·DLQ purge + outbox·notification·notification_group truncate |

---

## 4. 파라미터
<img width="747" height="273" alt="image" src="https://github.com/user-attachments/assets/9743cad8-a16a-474d-b300-57482f863f0a" />


| 파라미터 | 의미 |
|---|---|
| `outbox.batch-size` | 한 번의 폴링에서 읽는 PENDING row 수. 크면 한 트랜잭션에서 더 많이 처리하지만 DB connection을 오래 점유할 수 있다. |
| `outbox.poll-interval-millis` | 폴링 주기(ms). 짧을수록 큐 적체를 빨리 줄이지만 API 트랜잭션과 DB connection을 두고 더 자주 경쟁한다. |

---

## 5. 측정 결과

### 5.1 Batch Size

`poll-interval=1000ms` 고정, `receivers=1`, `VU=50`.

| Batch Size | RPS | 평균 | p95 | p99 |
|---:|---:|---:|---:|---:|
| `100` | `77.05/s` | `144.96ms` | `342.32ms` | `1149.37ms` |
| `200` | `77.43/s` | `141.26ms` | `310.63ms` | `1623.94ms` |
| `500` | `77.36/s` | `141.95ms` | `356.46ms` | `1166.52ms` |

- `200`이 평균과 p95에서 나았다. `500`은 한 번에 너무 많이 읽어 p95가 다시 올라갔다.

### 5.2 Poll Interval

`batch-size=200` 고정, `receivers=1`, `VU=50`.

| Poll Interval | RPS | 평균 | p95 | p99 |
|---:|---:|---:|---:|---:|
| `1000ms` | `76.85/s` | `145.82ms` | `348.62ms` | `1185.17ms` |
| `500ms` | `78.74/s` | `130.81ms` | `327.38ms` | `1269.85ms` |
| `200ms` | `77.65/s` | `139.87ms` | `309.51ms` | `1186.76ms` |

- `500ms`가 RPS와 평균 모두 가장 좋았다. `200ms`는 p95가 조금 낫지만 RPS와 평균이 밀렸다.

### 5.3 다중 수신 검증

`receivers=5`, `VU=50`. baseline `100/1000` vs winner `200/500`.

| 케이스 | RPS | 평균 | p95 | p99 |
|---|---:|---:|---:|---:|
| Baseline (`100/1000`) | `71.75/s` | `192.09ms` | `450.36ms` | `1315.87ms` |
| Winner (`200/500`) | `72.84/s` | `180.43ms` | `402.06ms` | `1316.91ms` |

- 수신자가 여러 명인 경우에도 `200/500`이 평균과 p95 모두 baseline보다 나았다. API path 잠식 없이 처리량이 유지됐다.

---

## 6. 최종 결정

| 항목 | 값 | 사유 |
|---|---|---|
| `outbox.batch-size` | `200` | `100`·`500` 대비 평균과 p95가 안정적 |
| `outbox.poll-interval-millis` | `500` | RPS와 지연 모두 `1000ms`보다 나음 |
