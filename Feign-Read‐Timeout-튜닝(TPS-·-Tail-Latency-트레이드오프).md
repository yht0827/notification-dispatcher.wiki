## 1. 개요

Feign `read-timeout` 값을 800 ms – 5 000 ms 범위에서 변경하며, 처리량(TPS)과 tail latency(p99 · p99.9) 사이의 트레이드오프를 측정한다. 실제 운영 환경은 다운스트림 응답 시간이 일정하지 않으므로, **random delay 시나리오를 메인 판단 기준**으로 삼았다.

## 2. 결론

| 항목 | 값 |
|---|---|
| 운영 기본값 | `read-timeout = 5000 ms` |
| 선정 근거 | Random delay 환경에서 TPS · p95 · p99 · p99.9 전반이 가장 균형적 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 테스트 조건

| 파라미터 | 값 |
|---|---|
| Retry | max-attempts = 3 |
| Circuit Breaker | min-calls = 10, failure-rate = 50 % |
| VU | 15 |
| Warm-up / Measurement | 20 s / 60 s |
| 초기화 | 매 run 전 queue purge + DB truncate |
| timeout 후보 | 800 · 1000 · 1500 · 2000 · 3000 · 5000 ms |

## 5. 1차 Screening — Random Delay (300 – 2 500 ms)

| timeout | TPS | p95 | p99 | p99.9 | WAIT ready | 판정 |
|---:|---:|---:|---:|---:|---:|---|
| 800 | 21.29 | 711.5 ms | 791.2 ms | 836.5 ms | 693 | backlog → **제외** |
| 1000 | 22.03 | 674.2 ms | 748.4 ms | 834.4 ms | 2 | borderline → **제외** |
| 1500 | 24.54 | 637.0 ms | 1024.4 ms | 1561.3 ms | 0 | TPS 최고, tail 불안정 → **보류** |
| 2000 | 21.49 | 699.1 ms | 1582.2 ms | 2115.0 ms | 0 | tail 불리 → **제외** |
| 3000 | 21.51 | 690.9 ms | 883.8 ms | 1223.2 ms | 0 | 중간 → **제외** |
| **5000** | **22.33** | **674.0 ms** | **727.8 ms** | **771.9 ms** | **0** |  **tail 안정 → shortlist** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c,#e67e22,#f1c40f,#95a5a6,#95a5a6,#2ecc71'}}}}%%
xychart-beta
    title "Random delay — TPS by read-timeout"
    x-axis ["800ms", "1000ms", "1500ms", "2000ms", "3000ms", "5000ms"]
    y-axis "TPS" 19 --> 26
    bar [21.291, 22.027, 24.539, 21.488, 21.506, 22.332]
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#95a5a6,#95a5a6,#f39c12,#e74c3c,#f1c40f,#2ecc71'}}}}%%
xychart-beta
    title "Random delay — p99 latency by read-timeout"
    x-axis ["800ms", "1000ms", "1500ms", "2000ms", "3000ms", "5000ms"]
    y-axis "p99 (ms)" 0 --> 1700
    bar [791.2, 748.4, 1024.4, 1582.2, 883.8, 727.8]
```

**해석:**

**800 · 1000 ms:** timeout이 다운스트림 지연 범위(최대 2500 ms)보다 짧아 정상 응답도 잘리며, retry가 발생해 WAIT backlog가 쌓인다.

**1500 ms:** TPS가 가장 높지만, timeout 경계에 걸리는 요청이 간헐적으로 retry를 유발해 p99 · p99.9가 불안정하다.

**2000 · 3000 ms:** backlog는 없으나 tail latency가 5000 ms보다 나쁘다.

**5000 ms:** TPS와 tail latency 모두 안정적이다.

## 6. 2차 검증 — 1500 vs 5000 (run 3회 중앙값)

| timeout | TPS | p95 | p99 | p99.9 |
|---:|---:|---:|---:|---:|
| 1500 | 22.15 | 709.3 ms | 784.0 ms | 896.4 ms |
| **5000** | **24.00** | **687.6 ms** | **753.3 ms** | **824.4 ms** |

5000 ms가 네 지표 모두에서 우세하다.

| 지표 | 변화 (5000 vs 1500) |
|---|---|
| TPS | **+8.4 %** |
| p95 | −3.1 % |
| p99 | −3.9 % |
| p99.9 | **−8.0 %** |

3회 반복에서도 5000 ms 쪽이 일관되게 안정적이므로, 운영 기본값으로 확정한다.

## 7. 참고 — Fixed Delay (ALWAYS_DELAY 1200 ms)

다운스트림이 항상 1200 ms로 일정하게 느린 극단적 시나리오다. 운영 판단 기준에서는 제외하되, 참고용으로 남긴다.

| timeout | TPS | p95 | p99 | p99.9 | WAIT ready |
|---:|---:|---:|---:|---:|---:|
| 800 | 21.36 | 697.4 ms | 766.3 ms | 898.0 ms | 481 |
| 1000 | 21.55 | 691.4 ms | 750.0 ms | 839.9 ms | 515 |
| **1500** | **22.16** | **683.3 ms** | **754.1 ms** | **893.5 ms** | **0** |
| 2000 | 21.28 | 719.5 ms | 1420.3 ms | 1790.3 ms | 0 |
| 3000 | 21.43 | 727.0 ms | 1534.0 ms | 1833.9 ms | 0 |
| 5000 | 21.12 | 682.7 ms | 3691.0 ms | 4052.9 ms | 0 |

이 환경에서는 1500 ms가 tail latency 기준으로 가장 낫다. 다운스트림 응답 시간이 고정적이고 tail latency를 최우선해야 하는 특수 상황에서만 대안으로 고려한다. 다만 이런 고정 지연 패턴은 실 운영에서 드물기 때문에, random delay 기반 결론(5000 ms)을 기본값으로 유지한다.