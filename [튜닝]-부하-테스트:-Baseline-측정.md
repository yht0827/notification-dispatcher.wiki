## 1. 개요

- 모든 후속 실험의 기준선(baseline)을 확보하기 위한 테스트다.
- Mock은 성공 시나리오(800 – 4,000ms 지연, 실패 없음)로 고정하고, VU만 단계적으로 올려 시스템의 포화 지점을 식별한다.

## 2. 테스트 환경

| 항목 | 값 |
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

## 기준 설정

baseline을 잡을 때 고정한 값은 아래와 같다.

| 항목 | 값 |
| --- | --- |
| Consumer | `batch-listener-enabled=true` |
| Concurrency | `2`로 시작해 이후 `6`까지 확장 |
| Prefetch | `5`로 시작해 이후 `10` 채택 |
| Hikari | `30` |
| Outbox | `100 / 1000` |

## 측정 원칙

- 한 번에 하나의 값만 바꾼다.
- 각 run 시작 전 `WORK / WAIT / DLQ purge`와 DB 정리를 수행한다.
- `RPS`, `p95/p99/p99.9`, 실패율, `work queue max`, `Hikari Pending`을 공통 지표로 쓴다.
- stress 성격의 high-VU 결과는 baseline과 분리해서 해석한다.

## Baseline 결과

| VU | RPS | 평균 | p95 | p99.9 | `work queue max` | `Hikari Pending max` | 해석 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `10` | `18.05/s` | `50.27ms` | `120.33ms` | `527.77ms` | `1706` | `0` | tuning baseline |
| `30` | `49.05/s` | `108.45ms` | `313.23ms` | `1008.56ms` | `5339` | `0` | 안정 운영 범위 |
| `50` | `77.45/s` | `140.37ms` | `368.27ms` | `1281.31ms` | `8269` | `6` | 피크 허용 범위 |
| `60` | `84.36/s` | `203.83ms` | `503.67ms` | `1293.92ms` | `9152` | `24` | `p95` 기준 초과 |

### High-VU 참고값

| VU | p95 | 실패율 | `work queue max` | `Hikari Pending max` | 해석 |
| --- | ---: | ---: | ---: | ---: | --- |
| `80` | `414.03ms` | `0.75%` | `7065` | `8` | high-load |
| `120` | `712.29ms` | `0.99%` | `8277` | `42` | 첫 변곡점 |
| `180` | `1535.80ms` | `1.35%` | `8722` | `98` | degradation |
| `240` | `2783.04ms` | `3.17%` | `5233` | `131` | collapse 성격 |
| `300` | `2270.77ms` | `4.40%` | `6611` | `120` | 운영 불가 |

## 기준 해석

- `VU=10`은 후속 설정 비교용 baseline으로 가장 적절했다.
- `VU=30`은 steady-state 운영 구간으로 보기 좋다.
- `VU=50`은 피크 허용 범위로 쓸 수 있지만 후단 pressure가 뚜렷해진다.
- `VU=60`부터는 `p95` 기준을 넘겨 baseline보다는 상한 확인용 구간으로 보는 게 맞다.

## 최종 기준

이후 튜닝 문서에서 사용한 기준은 아래와 같다.

- baseline 비교값: `VU=10`
- tuning workload: `VU=50`
- upper bound 확인: `VU=60`
- high-VU stress: `VU=80+`
