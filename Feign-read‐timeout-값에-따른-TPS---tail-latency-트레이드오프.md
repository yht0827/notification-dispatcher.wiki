## 결론

**운영 기본값: `read-timeout=5000ms`**

실제 운영 환경은 random delay에 가깝기 때문에 random 결과를 메인 판단 기준으로 삼았다.
Random delay 환경에서 `5000ms`가 TPS·p95·p99·p99.9 전반에서 가장 균형적이었다.

## 테스트 환경

| 항목 | 값 |
|------|----|
| 머신 | MacBookPro18,3 (Apple M1 Pro) |
| CPU | 8 Physical / 8 Logical |
| 메모리 | 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 / Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 기준 조건

- 스크립트: `scripts/run-feign-timeout-matrix.sh`
- 앱: `spring.threads.virtual.enabled=true`
- retry / circuit: `max-attempts=3`, `minimum-number-of-calls=10`, `failure-rate-threshold=50`
- 부하: VUS=15, warm-up 20s, measure 60s
- 매 run 전 queue purge + DB truncate

---

## 1차 Screening — Random delay (RANDOM 300~2500ms)

대상 범위: `read-timeout = 800, 1000, 1500, 2000, 3000, 5000ms`

| timeout | TPS | p95 | p99 | p99.9 | WAIT ready | 비고 |
|--------:|----:|----:|----:|------:|-----------:|------|
| 800 | 21.291 | 711.5ms | 791.2ms | 836.5ms | 693 | backlog → 제외 |
| 1000 | 22.027 | 674.2ms | 748.4ms | 834.4ms | 2 | borderline → 제외 |
| 1500 | 24.539 | 637.0ms | 1024.4ms | 1561.3ms | 0 | TPS 최고, tail 불안정 |
| 2000 | 21.488 | 699.1ms | 1582.2ms | 2115.0ms | 0 | tail 불리 |
| 3000 | 21.506 | 690.9ms | 883.8ms | 1223.2ms | 0 | 중간 |
| **5000** | **22.332** | **674.0ms** | **727.8ms** | **771.9ms** | 0 | **tail 안정적 → winner** |

**1차 판정:**
- `800`, `1000`: WAIT backlog 발생 → 제외
- `1500`: TPS는 높지만 p99/p99.9가 불안정 → 보류
- `5000`: TPS·tail latency 모두 균형 → shortlist

## 2차 검증 — shortlist `1500` vs `5000` (r1/r2/r3 중앙값)

| timeout | TPS | p95 | p99 | p99.9 |
|--------:|----:|----:|----:|------:|
| 1500 | 22.145 | 709.3ms | 784.0ms | 896.4ms |
| **5000** | **23.997** | **687.6ms** | **753.3ms** | **824.4ms** |

`5000ms`가 모든 지표에서 우세:
- TPS +8.4%, p95 -3.1%, p99 -3.9%, p99.9 -8.0%

---

## 참고 — Fixed delay (ALWAYS_DELAY 1200ms)

다운스트림이 항상 일정하게 느린 극단적 시나리오. 운영 판단 기준에서 제외했으나 참고용으로 남긴다.

| timeout | TPS | p95 | p99 | p99.9 | WAIT ready |
|--------:|----:|----:|----:|------:|-----------:|
| 800 | 21.361 | 697.4ms | 766.3ms | 898.0ms | 481 |
| 1000 | 21.552 | 691.4ms | 750.0ms | 839.9ms | 515 |
| 1500 | 22.164 | 683.3ms | 754.1ms | 893.5ms | 0 |
| 2000 | 21.275 | 719.5ms | 1420.3ms | 1790.3ms | 0 |
| 3000 | 21.427 | 727.0ms | 1534.0ms | 1833.9ms | 0 |
| 5000 | 21.122 | 682.7ms | 3691.0ms | 4052.9ms | 0 |

이 환경에서는 `1500ms`가 tail latency 기준으로 더 낫다. tail latency를 최우선으로 해야 하는 특수 상황에서만 대안으로 고려한다.
