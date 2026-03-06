## 테스트 환경

| 항목 | 값 |
|------|----|
| 머신 | MacBookPro18,3 (Apple M1 Pro) |
| CPU | 8 Physical / 8 Logical |
| 메모리 | 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | Docker 28.5.2 / Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |
| 비고 | k6 + app + mock + MySQL + Redis + RabbitMQ + Prometheus + Grafana 동일 머신 |

## 공통 원칙

- `OFAT`: 한 번에 한 변수만 바꾼다.
- `VU`와 `duration`은 고정하고 비교한다.
- 동일 조건은 `r1/r2/r3`까지 돌리고 중앙값으로 판단한다.
- 각 run 전 `WORK/WAIT/DLQ purge` + `DB truncate` 후 시작한다.
- 실패 run은 성공 집계에 섞지 않고 별도 `FAILED`로 남긴다.
- 설정값, 시작/종료 시각, queue depth, DB 상태를 같이 저장한다.
- 빠른 screening은 `warm-up 20s + measure 60s`, 최종 확인은 더 길게 잡는다.

## 공통 기록 항목

| 항목 | 기준 |
|------|------|
| TPS | `http_reqs.rate` |
| 지연 | `p95`, `p99`, `p99.9` |
| 에러율 | `http_req_failed.value` |
| DB | `hikaricp active/pending`, `Threads_running`, `slow queries` |
| CPU | app `process/system CPU`, MySQL container CPU |
| Queue | `WORK/WAIT/DLQ ready/unacked` |
| Run 상태 | `PASS` / `FAILED` + 실패 원인 1줄 |
| 메타데이터 | `start/end epoch`, 설정 스냅샷, mock 모드 |

## 권장 시작값

현재 winner 기준 시작값:

| 영역 | 값 |
|------|----|
| App VT | `spring.threads.virtual.enabled=true` |
| Rabbit listener VT | `notification.rabbitmq.listener-virtual-threads=true` |
| Feign read-timeout | `5000ms` |
| Retry | `max-attempts=2`, `wait-duration=200ms`, `exponential-backoff=false` |
| Circuit Breaker | `minimum-number-of-calls=20`, `failure-rate-threshold=50`, `wait-duration-in-open-state=10s` |
| Hikari | `maximum-pool-size=30` |
| Outbox poll | `batch-size=100` |
| Rabbit consumer | `concurrency=2`, `max-concurrency=2`, `prefetch=100`, `batch-listener-enabled=false` |
| Mock 기본 성공 시나리오 | `ALWAYS_DELAY 300~2500ms`, `failure.enabled=false` |


## 측정 조건

- 각 run 시작 전 `notification.work/wait/dlq` purge
- DB 테스트 테이블 `outbox`, `notification`, `notification_group` truncate
- `queue-before` / `db-before` 0건 확인 후 측정 시작
- `warm-up duration`: `20s`
- `measure duration`: `60s`
- `k6 sleep`: `0.2s`

## 측정 값 요약

| VU | TPS | p95 | p99 | p99.9 | Error Rate | DB Active | DB Threads | CPU | WORK/WAIT/DLQ(after) |
|---:|----:|----:|----:|------:|-----------:|----------:|-----------:|----:|----------------------|
| 5 | 14.589 | 175.856ms | 259.932ms | 1221.878ms | 0.0000 | 10.923 | 3.308 | 0.053 / 0.487 | 38489 / 0 / 0 |
| 10 | 21.453 | 359.340ms | 395.708ms | 426.962ms | 0.0000 | 14.846 | 6.077 | 0.083 / 0.849 | 52416 / 0 / 0 |
| 15 | 21.694 | 693.796ms | 792.159ms | 945.108ms | 0.0000 | 19.846 | 9.692 | 0.094 / 0.980 | 53702 / 0 / 0 |
| 20 | 20.418 | 1088.630ms | 1811.315ms | 2141.503ms | 0.0000 | 25.077 | 14.462 | 0.097 / 0.992 | 53316 / 0 / 0 |

## 해석

- `VU10 ~ VU15` 구간까지는 TPS 증가와 tail latency가 비교적 안정적이다.
- `VU20`에서는 `p95<1000` threshold를 3회 모두 만족하지 못했다.
- 따라서 후속 실험 기준선은 `VU10/15/20`을 목적별로 따로 해석하는 편이 맞다.



