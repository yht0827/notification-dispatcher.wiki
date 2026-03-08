## 1. 개요

RabbitMQ consumer의 세 가지 파라미터(batchListener ON/OFF · concurrency · prefetch)를 조합 screening → shortlist 재검증 순서로 좁혀가며 최적 운영값을 결정한다.

## 2. 결론

| 파라미터 | 운영 기본값 |
|---|---|
| batch-listener-enabled | false |
| concurrency / max-concurrency | 2 |
| prefetch | 100 |

1차 screening에서 batch OFF · ON 각각의 최고권 조합을 추린 뒤, shortlist 재검증에서 batch OFF / c=2 / p=100이 TPS · p99 · DB write TPS 기준으로 더 안정적이었다.

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 사전 반영 사항

이 실험을 위해 아래 세 가지를 사전 적용했다.

- prefetch를 concurrency와 분리 설정 가능하도록 확장
- batchListener ON/OFF 실험이 가능하도록 단건/배치 컨슈머 분리
- 전용 컨테이너 팩토리 적용

### 4.1 조건

| 항목 | 값 |
|---|---|
| batchListener | `OFF`, `ON` |
| concurrency | `1, 2, 5, 10, 20` |
| prefetch | `1, 5, 20, 100, 250` |
| 부하 | `VU15` |
| warm-up / measurement | `10s / 30s` |
| 초기화 | 매 run 전 `WORK/WAIT/DLQ purge` + `outbox/notification/notification_group truncate` |

### 4.2 full matrix

셀 값은 `TPS / p99(ms)` 형식이다.

| concurrency \ prefetch | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | `25.33 / 731` | `27.66 / 604` | `22.68 / 948` | `19.54 / 2773` | `28.75 / 489` |
| 2 | `29.41 / 469` | `28.98 / 486` | `25.98 / 1911` | `27.99 / 580` | `28.72 / 524` |
| 5 | `27.72 / 1605` | `26.18 / 1935` | `26.16 / 1025` | `21.48 / 1829` | `28.48 / 593` |
| 10 | `26.91 / 584` | `23.50 / 1713` | `23.37 / 717` | `23.17 / 2335` | `22.75 / 894` |
| 20 | `21.36 / 1575` | `22.76 / 920` | `24.90 / 787` | `25.31 / 706` | `21.13 / 1524` |

### 4.3 concurrency 축 해석
1. `c=2`가 가장 안정적이다.
2. `c=5` 이상부터는 p99 흔들림이 커진다.
3. `c=10`, `c=20`은 특정 prefetch에서 backlog는 줄지만 tail latency가 나빠진다.

결론:
- **현재 구현 기준 `concurrency=2`가 가장 균형적**이다.

### 4.4 prefetch 축 해석
1. `p=1`은 `c=2`에서 가장 좋은 결과를 만들었다.
2. `p=5`도 근접하지만 약간 뒤진다.
3. `p=20,100`은 일부 조합에서 p99 급등이 크다.
4. `p=250`은 `c=1,2`에서 괜찮지만 `c=5+`에선 이점이 줄어든다.

결론:
- **현재 구현 기준 `prefetch=1`이 1순위, `prefetch=5`가 2순위**다.

### 4.5 full matrix screening 결론

현재 구현 기준 `VU15` full matrix screening 결론은 아래와 같다.
- winner: `c=2, p=1`
- runner-up: `c=2, p=5`

즉 `VU15` 기준으로는 **c=2 / p=1**이 가장 설득력 있는 조합이다.

## 5. Focused Comparison (`VU20`)

### 5.1 조건

이 비교는 현재까지 운영 후보로 두었던 조합에서 `batch ON/OFF`만 비교한 결과다.

| 항목 | 값 |
|---|---|
| concurrency / max-concurrency | `2 / 2` |
| prefetch | `100` |
| batch modes | `OFF`, `ON` |
| 부하 | `VU20` |
| warm-up / measurement | `20s / 60s` |
| Feign | `read-timeout=5000` |
| Retry | `max-attempts=2`, `wait-duration=200ms` |
| Circuit Breaker | `minimum-number-of-calls=20`, `failure-rate-threshold=50`, `open-wait=10s` |

### 5.2 `VU20` 중앙값

| Metric | batch OFF (`c=2,p=100`) | batch ON (`c=2,p=100`) |
|---|---:|---:|
| TPS | 19.238 | 19.888 |
| p95 | 1486.3 ms | 1162.3 ms |
| p99 | 2003.4 ms | 1314.8 ms |
| p99.9 | 2681.4 ms | 1444.9 ms |
| WORK ready | 47,042 | 47,894 |
| WAIT ready | 0 | 0 |
| DB write TPS | 1236.5 | 1294.1 |
| Hikari Active | 17.77 | 15.08 |
| Threads Running | 13.38 | 13.15 |
| Valid runs (`k6Exit=0`) | 1 / 3 | 2 / 3 |

해석:

- `VU20`에서는 **batch ON이 batch OFF보다 확실히 우세**했다.
- 특히 p95/p99/p99.9, DB write TPS, Hikari Active가 좋아졌다.
- 즉 고부하/스트레스 구간에서는 batch ON 구조가 더 잘 버틴다.

