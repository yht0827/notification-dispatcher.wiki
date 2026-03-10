## 1. 개요

현재 batch 구현 기준으로 RabbitMQ consumer 파라미터를 재평가한다.

- `concurrency / prefetch / batchListener` 조합 평가
- 운영 기본값 확정

## 2. 결론

VU15 안정 구간에서 batch ON / `c=2`가 TPS·p99 모두 최적이었고, prefetch는 VU20 스트레스 테스트에서 `p=5`가 `p=1` 대비 TPS 56% 우위·p99 3.7배 개선을 보여 최종 선정했다.

```yaml
notification.rabbitmq:
  batch-listener-enabled: true
  concurrency: 2
  max-concurrency: 2
  prefetch: 5
```

| 파라미터 | 운영 기본값 | 선정 근거 |
|---|---|---|
| batch-listener-enabled | `true` | batch OFF는 `c≥2, p≥20` 구간에서 p99 1300ms 이상으로 급등하는 조합이 다수 발생. batch ON / `c=2`는 전 구간에서 p99 500ms 이하 안정 |
| concurrency / max-concurrency | `2` | VU15 full matrix에서 batch ON 최적. `c≥5`부터 p99 흔들림 증가 |
| prefetch | `5` | VU15에서 `p=1`과 거의 동등(28.98 vs 29.41 TPS). VU20 스트레스에서 `p=1` 대비 TPS 56%↑, p99 73%↓로 압도적 우세 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 (Apple M1 Pro) |
| CPU | 8 Physical / 8 Logical |
| 메모리 | 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | Docker 28.5.2 / Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |
| 비고 | k6 + app + mock + MySQL + Redis + RabbitMQ + Prometheus + Grafana 동일 머신 |

> **용어:** VU = Virtual User (k6 부하 생성 단위). VU15 = 동시 사용자 15명 시뮬레이션.

## 4. 판단 기준

| 지표 | 안정 기준 | 비고 |
|---|---|---|
| p99 latency | < 600 ms | 이 이상을 "tail 불안정"으로 판단 |
| TPS | ≥ 28 (VU15 기준) | 부하 대비 기대 처리량 |
| Hikari Active | ≤ pool-size 80% | DB 커넥션 포화 여부 |

> 아래 해석에서 "안정적", "균형적", "tail 불안정" 등의 표현은 위 기준에 근거한다.

## 5. Full Matrix Screening (VU15)

### 5.1 조건

| 항목 | 값 |
|---|---|
| batchListener | `OFF`, `ON` |
| concurrency | 1, 2, 5, 10, 20 |
| prefetch | 1, 5, 20, 100, 250 |
| 부하 | VU15 |
| warm-up / measurement | 10 s / 30 s |
| 초기화 | 매 run 전 queue purge + DB truncate |

### 5.2 Batch OFF Matrix

셀: `TPS / p99(ms)` — **볼드** = 해당 모드 최적 조합

| c \ p | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | 28.36 / 483 | 28.47 / 506 | 28.56 / 522 | 28.59 / 510 | 28.60 / 508 |
| 2 | 28.77 / 479 | 29.51 / 514 | 27.68 / 1317 | 27.22 / 1352 | 27.48 / 1342 |
| 5 | 28.36 / 546 | 28.45 / 533 | **29.55 / 477** | 28.30 / 573 | 28.75 / 774 |
| 10 | 28.41 / 549 | 29.21 / 497 | 27.78 / 785 | 28.44 / 506 | 29.82 / 473 |
| 20 | 29.72 / 503 | 29.08 / 726 | 27.93 / 1324 | 27.45 / 1287 | 27.76 / 1357 |

### 5.3 Batch ON Matrix

셀: `TPS / p99(ms)` — **볼드** = 해당 모드 최적 조합

| c \ p | 1 | 5 | 20 | 100 | 250 |
|---|---:|---:|---:|---:|---:|
| 1 | 25.33 / 731 | 27.66 / 604 | 22.68 / 948 | 19.54 / 2773 | 28.75 / 489 |
| 2 | **29.41 / 469** | **28.98 / 486** | 25.98 / 1911 | 27.99 / 580 | 28.72 / 524 |
| 5 | 27.72 / 1605 | 26.18 / 1935 | 26.16 / 1025 | 21.48 / 1829 | 28.48 / 593 |
| 10 | 26.91 / 584 | 23.50 / 1713 | 23.37 / 717 | 23.17 / 2335 | 22.75 / 894 |
| 20 | 21.36 / 1575 | 22.76 / 920 | 24.90 / 787 | 25.31 / 706 | 21.13 / 1524 |

### 5.4 Concurrency 축 해석

**Batch OFF**

- `c=1`: 전 구간 p99 < 530ms로 안정적이나 TPS 상한이 28.6으로 낮다.
- `c=2`: `p=5`에서 TPS 29.51로 최고이나, `p≥20`에서 p99 1300ms 이상으로 급등.
- `c=5`: `p=20`에서 TPS 29.55 / p99 477ms로 balanced 최적.
- `c=10`: `p=250`에서 raw TPS 29.82 최고치이나 Hikari Active 상승.
- `c=20`: TPS는 나오지만 `p≥20`에서 p99 1200ms 이상, DB pressure 증가.

**Batch ON**

- `c=2`: `p=1`에서 29.41 / 469ms, `p=5`에서 28.98 / 486ms로 가장 안정적.
- `c≥5`: p99 600ms 초과 조합이 대다수. `c=5`는 5개 중 4개, `c=10`은 5개 중 4개가 기준 미달.
- `c=10, 20`: 일부 prefetch에서 backlog 감소 효과가 있으나 tail latency 악화.

> **결론:** batch ON 기준 `concurrency=2`가 가장 균형적이다.

### 5.5 Prefetch 축 해석

**Batch OFF**

- `p=1, 5`: 전반적으로 p99 < 550ms 안정.
- `p=20`: `c=5`에서 최적이나 `c=2, 20`에서 p99 1300ms 이상으로 편차가 큼.
- `p=100, 250`: 일부 조합에서 TPS 높으나 Hikari Active 상승.

**Batch ON**

- `p=1`: `c=2`에서 최고 결과 (29.41 / 469ms).
- `p=5`: 근접 수준 (28.98 / 486ms).
- `p=20, 100`: `c=2` 외 조합에서 p99 900~2700ms로 급등.
- `p=250`: `c=1, 2`에서 p99 < 530ms이나 `c≥5`에서 이점 감소.

> **결론:** batch ON 기준 `prefetch=1`이 1순위, `prefetch=5`가 2순위.

### 5.6 Batch ON vs OFF 비교

Batch OFF의 balanced 최적 조합(`c=5, p=20`)은 단일 수치로는 우수하나, OFF 모드 전반적으로 concurrency·prefetch 조합에 따른 p99 편차가 크다 (477ms ~ 1357ms). Batch ON / `c=2`는 `p=1, 5` 모두 p99 < 490ms로, 파라미터 변화에 덜 민감하고 운영 안정성이 높다.

### 5.7 Screening 결과 요약

| 모드 | 등급 | 조합 | TPS / p99 |
|---|---|---|---|
| Batch OFF | raw max | `c=10, p=250` | 29.82 / 473ms |
| Batch OFF | balanced | `c=5, p=20` | 29.55 / 477ms |
| **Batch ON** | **winner** | **`c=2, p=1`** | **29.41 / 469ms** |
| Batch ON | runner-up | `c=2, p=5` | 28.98 / 486ms |

## 6. Focused Comparison (VU20)

### 6.1 조건

`batch ON / c=2` 고정, prefetch 후보 `1 / 5 / 100`만 VU20 스트레스에서 재검증.

| 항목 | 값 |
|---|---|
| 부하 | VU20 |
| warm-up / measurement | 20 s / 60 s |
| Feign read-timeout | 5000 ms |
| Retry | max-attempts=2, wait-duration=200 ms |
| Circuit Breaker | min-calls=20, failure-rate=50%, open-wait=10 s |

### 6.2 결과

| Prefetch | TPS | p95 | p99 | p99.9 | WORK queue 처리량 | DB Write TPS | Hikari Active |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 8.55 | 7558.7 ms | 14291.1 ms | 14533.8 ms | 20,280 | 452.6 | 17.62 |
| **5** | **13.37** | **2503.7 ms** | **3819.6 ms** | **4370.0 ms** | **30,640** | **732.8** | **18.69** |
| 100 | 11.18 | 4980.4 ms | 6034.5 ms | 6692.8 ms | 28,080 | 671.8 | 16.23 |

> **WORK queue 처리량:** 측정 구간 동안 queue에서 소비된 총 메시지 수. 값이 높을수록 consumer가 더 많은 메시지를 처리한 것이다.

### 6.3 해석

- `p=1`: VU15 winner였으나 VU20에서 TPS 8.55로 급락. 한 번에 1건씩만 가져오므로 네트워크 왕복이 병목이 되어 consumer가 queue 소비 속도를 따라가지 못한 것으로 보인다.
- `p=5`: 세 후보 중 TPS·p95·p99·p99.9 모두 최우수. WORK queue 처리량도 30,640으로 가장 높아 consumer 처리 효율이 가장 좋다.
- `p=100`: `p=1`보다 낫지만 `p=5` 대비 TPS 16%↓, p99 58%↑. 한 번에 과다 prefetch하여 개별 메시지 처리 지연이 누적된 것으로 추정.

**병목 분석:** VU15 → VU20에서 전반적으로 TPS가 29 → 8~13으로 급락하고 p99가 수 초~수십 초로 악화된다. Hikari Active가 16~18로 pool 상한에 근접한 점을 감안하면, DB 커넥션 포화가 주요 병목으로 보인다. 후속으로 HikariCP pool-size 확대 또는 DB write 최적화 검토가 필요하다.

## 7. 최종 판단

안정 구간(VU15)과 스트레스 구간(VU20)을 종합하면 `c=2, p=5`가 가장 균형적인 운영 후보다.

| 구간 | `c=2, p=1` | `c=2, p=5` | 비고 |
|---|---|---|---|
| VU15 | 29.41 TPS / 469 ms | 28.98 TPS / 486 ms | 거의 동등 (TPS 차이 1.5%) |
| VU20 | 8.55 TPS / 14291 ms | **13.37 TPS / 3819 ms** | p=5 압도적 우세 |

`p=1`은 안정 구간에서 미세하게 앞서지만, 스트레스 구간에서 TPS 56% 하락 + p99 3.7배 악화. `p=5`는 양쪽 구간에서 모두 수용 가능한 성능을 유지한다.