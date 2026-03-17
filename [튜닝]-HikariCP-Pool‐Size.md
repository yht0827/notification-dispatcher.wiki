## 1. 개요

HikariCP `maximum-pool-size`를 10 → 20 → 30 → 50 → 80으로 변경하며 처리량·지연·DB 부하를 측정하고, 최적 운영값(knee point)을 결정한다.

## 2. 결론

현재 운영 기본값은 `maximum-pool-size=30` 유지가 맞다.
## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 인프라 | AWS `c6i.large` EC2 |
| 실행 구성 | `app + MySQL + Redis + RabbitMQ + mock` |
| 아키텍처 | `async`, `batch consumer` |
| consumer | `concurrency=6`, `prefetch=10` |
| outbox | `100 / 1000ms` |
| retry | `1`, `0ms` |
| circuit breaker | `failure-rate=30`, `sliding-window=20`, `open=10s` |
| app rate limiter | `100000` |
| mock | `ALWAYS_SUCCESS`, `fixed 100ms`, failure off, rate-limit off |
| workload | `receivers=1`, `VU=50`, `duration=60s`, `sleep=0.5` |

## 4. 테스트 조건

| pool | RPS | 평균 | p95 | p99 | p99.9 | failed | Pending max | Threads Connected max | Work queue max |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `10` | `82.52/s` | `101.22ms` | `271.35ms` | `723.71ms` | `998.53ms` | `0.00%` | `16` | `11` | `3955` |
| `20` | `89.46/s` | `55.37ms` | `152.22ms` | `258.87ms` | `362.94ms` | `0.00%` | `3` | `22` | `4224` |
| `30` | `93.22/s` | `33.11ms` | `84.03ms` | `155.09ms` | `217.79ms` | `0.00%` | `3` | `22` | `4416` |
| `50` | `92.88/s` | `33.10ms` | `89.17ms` | `170.70ms` | `226.81ms` | `0.00%` | `1` | `21` | `4534` |
| `80` | `93.58/s` | `31.21ms` | `74.59ms` | `139.98ms` | `183.13ms` | `0.00%` | `0` | `22` | `4456` |

## 해석

- `10 -> 20`: 가장 큰 개선 구간이다. RPS가 올라가고 pending이 `16 -> 3`으로 줄었다.
- `20 -> 30`: tail latency가 한 번 더 안정화된다. `p95 152ms -> 84ms`, `p99 258ms -> 155ms`.
- `30 -> 50`: 사실상 횡보다. RPS, 평균, p95 차이가 작다.
- `50 -> 80`: 수치는 가장 좋지만 이득이 작다. 이 workload에선 `threads_connected`도 거의 늘지 않아 풀 자체가 이미 병목이 아니다.

즉 knee point는 여전히 `30`이다. `50`, `80`은 과도 확장에 가깝다.
