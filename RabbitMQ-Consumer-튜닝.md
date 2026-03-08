## 1. 개요

RabbitMQ consumer 튜닝은 현재 구현 기준으로 다시 정리한다.

목적은 두 가지다.

1. 현재 batch 구현 기준에서 `concurrency / prefetch / batchListener` 조합을 다시 평가
2. 현재 운영 기본값을 어디까지 확정할 수 있는지 정리

## 2. 결론

| 파라미터 | 운영 기본값 |
|---|---|
| batch-listener-enabled | true |
| concurrency / max-concurrency | 2 |
| prefetch | 5 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro · 16 GB |
| 실행 모델 | 로컬 단일 머신 |
| app thread model | `all-platform` (`spring.threads.virtual.enabled=false`, `listener-virtual-threads=false`) |
| mock | `ALWAYS_DELAY`, `300~2500ms`, failure 없음 |

## 4. Full Matrix Screening (`VU15`, `r1`)

### 4.1 조건

| 항목 | 값 |
|---|---|
| batchListener | `OFF`, `ON` |
| concurrency | `1, 2, 5, 10, 20` |
| prefetch | `1, 5, 20, 100, 250` |
| 부하 | `VU15` |
| warm-up / measurement | `10s / 30s` |
| 초기화 | 매 run 전 `WORK/WAIT/DLQ purge` + `outbox/notification/notification_group truncate` |

### 4.2 batch OFF matrix

셀 값은 `TPS / p99(ms)` 형식이다.

| concurrency \ prefetch | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | `28.36 / 483` | `28.47 / 506` | `28.56 / 522` | `28.59 / 510` | `28.60 / 508` |
| 2 | `28.77 / 479` | `29.51 / 514` | `27.68 / 1317` | `27.22 / 1352` | `27.48 / 1342` |
| 5 | `28.36 / 546` | `28.45 / 533` | `29.55 / 477` | `28.30 / 573` | `28.75 / 774` |
| 10 | `28.41 / 549` | `29.21 / 497` | `27.78 / 785` | `28.44 / 506` | `29.82 / 473` |
| 20 | `29.72 / 503` | `29.08 / 726` | `27.93 / 1324` | `27.45 / 1287` | `27.76 / 1357` |

### 4.3 batch ON matrix

셀 값은 `TPS / p99(ms)` 형식이다.

| concurrency \ prefetch | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | `25.33 / 731` | `27.66 / 604` | `22.68 / 948` | `19.54 / 2773` | `28.75 / 489` |
| 2 | `29.41 / 469` | `28.98 / 486` | `25.98 / 1911` | `27.99 / 580` | `28.72 / 524` |
| 5 | `27.72 / 1605` | `26.18 / 1935` | `26.16 / 1025` | `21.48 / 1829` | `28.48 / 593` |
| 10 | `26.91 / 584` | `23.50 / 1713` | `23.37 / 717` | `23.17 / 2335` | `22.75 / 894` |
| 20 | `21.36 / 1575` | `22.76 / 920` | `24.90 / 787` | `25.31 / 706` | `21.13 / 1524` |

### 4.4 concurrency 축 해석

#### batch OFF

1. `c=1`은 안정적이지만 상한이 낮다.
2. `c=2`는 `p=5`에서 TPS가 높았지만 `p=20/100/250`에서 p99가 급격히 나빠졌다.
3. `c=5`는 `p=20`에서 TPS와 p99가 같이 좋다.
4. `c=10`은 `p=250`에서 raw TPS 최고치가 나왔지만 DB active가 높다.
5. `c=20`은 TPS는 높게 나올 수 있지만 DB pressure가 크고 tail이 흔들린다.

#### batch ON

1. `c=2`가 가장 안정적이다.
2. `c=5` 이상부터는 p99 흔들림이 커진다.
3. `c=10`, `c=20`은 특정 prefetch에서 backlog는 줄지만 tail latency가 나빠진다.

결론:
- **현재 구현 기준 batch ON은 `concurrency=2`가 가장 균형적**이다.

### 4.5 prefetch 축 해석

#### batch OFF

1. `p=1,5`는 전반적으로 안정적이다.
2. `p=20`은 `c=5`에서 좋은 결과가 나왔지만 `c=2,20`에서는 크게 흔들렸다.
3. `p=100,250`은 일부 조합에서 TPS가 높지만 DB active가 올라간다.

#### batch ON

1. `p=1`은 `c=2`에서 가장 좋은 결과를 만들었다.
2. `p=5`도 근접하지만 약간 뒤진다.
3. `p=20,100`은 일부 조합에서 p99 급등이 크다.
4. `p=250`은 `c=1,2`에서 괜찮지만 `c=5+`에선 이점이 줄어든다.

결론:
- **현재 구현 기준 batch ON은 `prefetch=1`이 1순위, `prefetch=5`가 2순위**다.

### 4.6 full matrix screening 결론

현재 구현 기준 `VU15` full matrix screening 결론은 아래와 같다.

1. **batch OFF 후보**
   - raw max: `c=10, p=250`
   - balanced: `c=5, p=20`
2. **batch ON 후보**
   - winner: `c=2, p=1`
   - runner-up: `c=2, p=5`

즉 `VU15` 기준으로는 **batch ON / c=2 / p=1**이 가장 설득력 있는 조합이다.

## 5. Focused Comparison (`VU20`)

### 5.1 조건

이 비교는 `batch ON / concurrency=2`를 고정하고, `prefetch` 후보 `1 / 5 / 100`만 다시 본 결과다.

| 항목 | 값 |
|---|---|
| batchListener | `ON` |
| concurrency / max-concurrency | `2 / 2` |
| prefetch 후보 | `1`, `5`, `100` |
| 부하 | `VU20` |
| warm-up / measurement | `20s / 60s` |
| Feign | `read-timeout=5000` |
| Retry | `max-attempts=2`, `wait-duration=200ms` |
| Circuit Breaker | `minimum-number-of-calls=20`, `failure-rate-threshold=50`, `open-wait=10s` |

### 5.2 `VU20` shortlist 결과

| Prefetch | TPS | p95 | p99 | p99.9 | WORK | DB Write TPS | Hikari Active | k6 Exit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `1` | 8.553 | 7558.7 ms | 14291.1 ms | 14533.8 ms | 20,280 | 452.6 | 17.62 | 99 |
| `5` | 13.366 | 2503.7 ms | 3819.6 ms | 4370.0 ms | 30,640 | 732.8 | 18.69 | 99 |
| `100` | 11.181 | 4980.4 ms | 6034.5 ms | 6692.8 ms | 28,080 | 671.8 | 16.23 | 99 |

### 5.3 해석

1. `VU20` 스트레스 구간에서는 `prefetch=5`가 세 후보 중 가장 낫다.
2. `prefetch=1`은 `VU15` screening winner였지만 `VU20`에서는 처리량이 크게 무너졌다.
3. `prefetch=100`은 `prefetch=1`보다 낫지만 `prefetch=5`보다 TPS와 tail latency가 모두 불리하다.
4. 세 케이스 모두 `k6Exit=99`라 절대값 기준으로는 아직 빡빡한 구간이다. 다만 **상대 비교 기준으로는 `prefetch=5`가 winner**다.

## 6. 현재 판단

현재 구현 기준으로는 아래처럼 정리하는 게 맞다.

1. **batch listener는 ON 유지가 맞다**
2. **concurrency는 `2` 유지가 맞다**
3. **prefetch는 현재 기준 `5`가 1순위다**

근거는 아래와 같다.

- `VU15` full matrix 기준
  - ON winner: `c=2, p=1`
  - ON runner-up: `c=2, p=5`
- `VU20` shortlist 기준
  - `c=2, p=5`가 `p=1`, `p=100`보다 명확히 우세

즉 **안정 구간(`VU15`)과 스트레스 구간(`VU20`)을 같이 보면 `c=2, p=5`가 가장 균형적인 운영 후보**다.

## 7. 운영 기본값

현재 문서 기준 운영 기본값은 아래처럼 정리하는 게 맞다.

```yaml
notification.rabbitmq:
  batch-listener-enabled: true
  concurrency: 2
  max-concurrency: 2
  prefetch: 5
```

해석:

1. `batch ON`은 현재 구현 기준 winner다.
2. `concurrency=2`는 `VU15`와 `VU20` 모두에서 가장 무난하다.
3. `prefetch=5`는 저중부하와 스트레스 구간을 같이 봤을 때 가장 균형적인 값이다.
