## 1. 개요

현재 batch 구현 기준으로 RabbitMQ consumer 파라미터를 재평가한다.

- `concurrency / prefetch / batchListener` 조합 평가
- 운영 기본값 확정


## 2. 결론

```yaml
notification.rabbitmq:
  batch-listener-enabled: true
  concurrency: 2
  max-concurrency: 2
  prefetch: 5
```

| 파라미터 | 운영 기본값 | 선정 근거 |
|---|---|---|
| batch-listener-enabled | `true` | batch OFF 대비 안정적 |
| concurrency / max-concurrency | `2` | VU15 full matrix에서 batch ON 최적 |
| prefetch | `5` | VU15 2순위이나 VU20 스트레스에서 1순위 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro · 16 GB |
| 실행 모델 | 로컬 단일 머신 |
| thread model | platform threads (`virtual.enabled=false`) |
| mock | `ALWAYS_DELAY`, 300–2500 ms, failure 없음 |


## 4. Full Matrix Screening (VU15)

### 4.1 조건

| 항목 | 값 |
|---|---|
| batchListener | `OFF`, `ON` |
| concurrency | 1, 2, 5, 10, 20 |
| prefetch | 1, 5, 20, 100, 250 |
| 부하 | VU15 |
| warm-up / measurement | 10 s / 30 s |
| 초기화 | 매 run 전 queue purge + DB truncate |

### 4.2 Batch OFF Matrix

셀: `TPS / p99(ms)`

| c \ p | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | 28.36 / 483 | 28.47 / 506 | 28.56 / 522 | 28.59 / 510 | 28.60 / 508 |
| 2 | 28.77 / 479 | 29.51 / 514 | 27.68 / 1317 | 27.22 / 1352 | 27.48 / 1342 |
| 5 | 28.36 / 546 | 28.45 / 533 | 29.55 / 477 | 28.30 / 573 | 28.75 / 774 |
| 10 | 28.41 / 549 | 29.21 / 497 | 27.78 / 785 | 28.44 / 506 | 29.82 / 473 |
| 20 | 29.72 / 503 | 29.08 / 726 | 27.93 / 1324 | 27.45 / 1287 | 27.76 / 1357 |

### 4.3 Batch ON Matrix

셀: `TPS / p99(ms)`

| c \ p | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | 25.33 / 731 | 27.66 / 604 | 22.68 / 948 | 19.54 / 2773 | 28.75 / 489 |
| 2 | **29.41 / 469** | **28.98 / 486** | 25.98 / 1911 | 27.99 / 580 | 28.72 / 524 |
| 5 | 27.72 / 1605 | 26.18 / 1935 | 26.16 / 1025 | 21.48 / 1829 | 28.48 / 593 |
| 10 | 26.91 / 584 | 23.50 / 1713 | 23.37 / 717 | 23.17 / 2335 | 22.75 / 894 |
| 20 | 21.36 / 1575 | 22.76 / 920 | 24.90 / 787 | 25.31 / 706 | 21.13 / 1524 |

### 4.4 Concurrency 축 해석

**Batch OFF**

- `c=1`: 안정적이지만 상한이 낮다.
- `c=2`: `p=5`에서 TPS 최고이나 `p≥20`에서 p99 급등.
- `c=5`: `p=20`에서 TPS·p99 모두 양호.
- `c=10`: `p=250`에서 raw TPS 최고치이나 DB active 높음.
- `c=20`: TPS는 나오지만 DB pressure가 크고 tail 불안정.

**Batch ON**

- `c=2`가 가장 안정적이다.
- `c≥5`부터 p99 흔들림이 커진다.
- `c=10, 20`은 일부 prefetch에서 backlog 감소 효과가 있으나 tail latency 악화.

> **결론:** batch ON 기준 `concurrency=2`가 가장 균형적이다.

### 4.5 Prefetch 축 해석

**Batch OFF**

- `p=1, 5`: 전반적으로 안정.
- `p=20`: `c=5`에서 좋으나 `c=2, 20`에서 크게 흔들림.
- `p=100, 250`: 일부 조합에서 TPS 높으나 DB active 상승.

**Batch ON**

- `p=1`: `c=2`에서 최고 결과.
- `p=5`: 근접하지만 약간 뒤짐.
- `p=20, 100`: 일부 조합에서 p99 급등.
- `p=250`: `c=1, 2`에서 괜찮으나 `c≥5`에서 이점 감소.

> **결론:** batch ON 기준 `prefetch=1`이 1순위, `prefetch=5`가 2순위.

### 4.6 Screening 결과 요약

| 모드 | 등급 | 조합 |
|---|---|---|
| Batch OFF | raw max | `c=10, p=250` |
| Batch OFF | balanced | `c=5, p=20` |
| **Batch ON** | **winner** | **`c=2, p=1`** |
| Batch ON | runner-up | `c=2, p=5` |


## 5. Focused Comparison (VU20)

### 5.1 조건

`batch ON / c=2` 고정, prefetch 후보 `1 / 5 / 100`만 VU20 스트레스에서 재검증.

| 항목 | 값 |
|---|---|
| 부하 | VU20 |
| warm-up / measurement | 20 s / 60 s |
| Feign read-timeout | 5000 ms |
| Retry | max-attempts=2, wait-duration=200 ms |
| Circuit Breaker | min-calls=20, failure-rate=50%, open-wait=10 s |

### 5.2 결과

| Prefetch | TPS | p95 | p99 | p99.9 | WORK queue | DB Write TPS | Hikari Active |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 8.55 | 7558.7 ms | 14291.1 ms | 14533.8 ms | 20,280 | 452.6 | 17.62 |
| **5** | **13.37** | **2503.7 ms** | **3819.6 ms** | **4370.0 ms** | **30,640** | **732.8** | **18.69** |
| 100 | 11.18 | 4980.4 ms | 6034.5 ms | 6692.8 ms | 28,080 | 671.8 | 16.23 |

### 5.3 해석

- `p=1`: VU15 winner였으나 VU20에서 처리량이 크게 무너졌다.
- `p=5`: 세 후보 중 TPS·tail latency 모두 최우수.
- `p=100`: `p=1`보다 낫지만 `p=5`보다 TPS·p99 모두 불리.

## 6. 최종 판단

안정 구간(VU15)과 스트레스 구간(VU20)을 종합하면 `c=2, p=5`가 가장 균형적인 운영 후보다.

| 구간 | `c=2, p=1` | `c=2, p=5` | 비고 |
|---|---|---|---|
| VU15 | winner (29.41 TPS / 469 ms) | runner-up (28.98 TPS / 486 ms) | 거의 동등 |
| VU20 | 8.55 TPS / 14291 ms | **13.37 TPS / 3819 ms** | p=5 압도적 우세 |

> `p=1`은 안정 구간에서 미세하게 앞서지만, 스트레스 구간에서 56% TPS 하락 + p99 3.7배 악화.
> `p=5`는 양쪽 구간에서 모두 수용 가능한 성능을 유지한다.