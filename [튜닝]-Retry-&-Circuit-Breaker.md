## 1. 개요

- Retry와 Circuit Breaker 파라미터를 개별 screening → 조합 비교 → 재검증 순서로 좁혀가며 최적 운영값을 결정한다. 
- 이 실험의 목적은 최대 처리량 측정이 아니라 resilience 정책 차이를 분리해서 관찰하는 것이므로, 부하를 의도적으로 낮춰(VU 3) DB · HikariCP ·queue backlog 병목이 결과를 흐리지 않도록 했다.


## 목적

- 외부 채널 API의 일시 장애(`5xx`, timeout, external `429`)가 들어왔을 때 애플리케이션이 재시도와 서킷 브레이커로 얼마나 안정적으로 흡수하는지 본다.
- 목표는 최대 TPS가 아니라, `WAIT` 적체와 tail latency를 통제하면서 최종 성공률을 유지하는 설정을 고르는 것이다.


## 2. 결론

| 파라미터 | 값 | 선정 근거 |
|---|---|---|
| Retry max-attempts | 2 | 3과 TPS 동등, 조합 시 backlog 적음 |
| Retry wait-duration | 200ms | 100 ms과 대등, 재시도 간격 여유 확보 |
| Circuit min-calls | 20 | DLQ 0 · p99 안정 |
| Circuit failure-rate-threshold | 50 % | 보호 수준과 처리량 균형 |
| Circuit wait-in-open-state | 10s | TPS · p99 · recovery 모두 우세 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 테스트 조건

| 파라미터 | 값 |
|---|---|
| VU | 3 (resilience 정책 비교용 기준 부하) |
| Warm-up / Measurement | 10s / 30s |
| 초기화 | 매 run 전 queue purge + DB truncate |

**VU 3을 쓴 이유:** 부하를 높이면 DB · HikariCP · queue backlog가 먼저 병목이 되어 retry · circuit 파라미터 차이가 묻힌다. VU 3이면 장애 주입(503)이 충분히 발생하면서도 회로 전이(CLOSED → OPEN → HALF_OPEN)와 backlog 변화를 깨끗하게 비교할 수 있다.

## 5. 시나리오 용어

| 시나리오 | 설명 | 관찰 목적 |
|---|---|---|
| RANDOM 503 | 요청 일부가 랜덤으로 503 실패 | Retry · Circuit의 실 운영형 반응 |
| ALWAYS_FAIL 503 | 모든 요청이 503 실패 | Circuit이 언제 열리는지, upstream 보호 효과 |
| ALWAYS_DELAY | 항상 지연 후 성공 | timeout · 대기 구간 영향만 분리 |

## 6. 1차 Screening — 단독 파라미터

### 6.1 Retry: max-attempts

RANDOM 503, circuit 사실상 비활성화.

| max-attempts | TPS | p95 | p99 | mockCalls | WAIT ready | SENT delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 5.61 | 41.9 ms | 330.0 ms | 1 165 | 188 | 819 | backlog → **제외** |
| **2** | **5.71** | **32.7 ms** | **39.6 ms** | 1 370 | 15 | 960 | **2순위** |
| **3** | **5.73** | **31.0 ms** | **43.6 ms** | 1 397 | 2 | 987 | **1순위** |
| 5 | 5.52 | 54.9 ms | 918.9 ms | 1 336 | 0 | 931 | tail 급악화 → **제외** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c,#f1c40f,#2ecc71,#e74c3c'}}}}%%
xychart-beta
    title "max-attempts — p99 latency"
    x-axis ["1", "2", "3", "5"]
    y-axis "p99 (ms)" 0 --> 1000
    bar [330.0, 39.6, 43.6, 918.9]
```

**해석:** attempts = 1이면 첫 실패가 곧바로 WAIT로 빠져 backlog가 쌓인다. 2 · 3은 TPS · p99 모두 안정적이다. 5부터는 재시도 누적이 tail latency를 끌어올린다.

### 6.2 Retry: wait-duration

RANDOM 503, max-attempts = 3.

| wait-duration | TPS | p95 | p99 | mockCalls | WORK ready | WAIT ready | SENT delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **100ms** | **5.69** | **35.6ms** | **41.1ms** | 1 242 | 0 | 1 | 856 | **1순위** |
| **200ms** | **5.70** | **36.8ms** | **70.7ms** | 1 344 | 0 | 4 | 946 | **2순위** |
| 500ms | 5.50 | 41.2ms | 1 014.0ms | 694 | 1 110 | 6 | 487 | backlog → **제외** |
| 1 000ms | 5.67 | 37.2ms | 60.9ms | 328 | 1 687 | 1 | 231 | 처리 지연 과다 → **제외** |

**해석:** 500ms 이상은 대기 시간이 길어져 WORK backlog가 쌓이고 mockCalls 자체가 급감한다. 100 · 200ms가 안정적이다.

### 6.3 Circuit: minimum-number-of-calls

ALWAYS_FAIL 503, retry = 1, failure-rate = 50%, open wait = 10s.

| min-calls | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 5 | 5.66 | 45.8 ms | 86.6 ms | 22 | 1 278 | 74 | 너무 공격적 → **제외** |
| 10 | 5.59 | 50.4 ms | 452.1 ms | 30 | 1 905 | 0 | p99 불리 → **제외** |
| **20** | **5.70** | **35.7 ms** | **43.0 ms** | 30 | 1 830 | 0 | **1순위** |
| 50 | 5.60 | 57.8 ms | 64.6 ms | 30 | 1 800 | 0 | **2순위** |

**해석:** min-calls = 5는 정상 요청까지 차단할 만큼 민감하고, 10은 p99가 불안정하다. 20이 DLQ 0 · p99 안정으로 가장 균형적이다.

### 6.4 Circuit: wait-duration-in-open-state

ALWAYS_FAIL 503, retry = 1, min-calls = 10, failure-rate = 50 %.

| open wait | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 5 s | 5.51 | 65.0 ms | 593.0 ms | 60 | 1 800 | 0 | 재진입 과다 → **제외** |
| **10 s** | **5.61** | **61.4 ms** | **70.2 ms** | 40 | 1 413 | 105 | **2순위** |
| **30 s** | **5.70** | **39.0 ms** | **55.2 ms** | 10 | 1 893 | 0 | **보호 최우선 후보** |

**해석:** 5 s는 HALF_OPEN 재진입이 잦아 p99가 치솟는다. 10 s · 30 s를 유지한다.

## 7. 2차 Screening — Retry + Circuit 조합

고정: min-calls = 20, failure-rate = 50 %, mock RANDOM 503 (실패 확률 60 %).

조합 표기: `rX` = retry max-attempts, `wY` = wait-duration(ms), `oZ` = open wait(ms).

| 조합 | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---|---:|---:|---:|---:|---:|---:|---|
| r3-w100-o30000 | 5.71 | 33.9 ms | 59.5 ms | 158 | 2 003 | 0 | WAIT backlog 최대 → **제외** |
| r3-w100-o10000 | 5.56 | 44.3 ms | 664.2 ms | 614 | 1 623 | 0 | 재호출 과다 → **제외** |
| r2-w200-o30000 | 5.67 | 40.2 ms | 75.2 ms | 167 | 936 | 123 | 보호 · 정리 후보 |
| **r2-w200-o10000** | **5.69** | **36.2 ms** | **65.2 ms** | 90 | 1 208 | 18 | **upstream 보호 후보** |

**해석:** r3 조합은 retry 횟수가 많아 mockCalls가 폭증하거나 WAIT backlog가 과도하다. r2-w200 조합이 TPS · p99 · backlog 모두 안정적이다.

## 8. Winner 재검증 (run 3회 중앙값)

| 조합 | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | SENT delta | FAILED delta | 판정 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **r2-w200-o10000** | **5.69** | **38.9 ms** | **60.9 ms** | 182 | 1 248 | 18 | 72 | 25 | **winner** |
| r2-w200-o30000 | 5.67 | 40.9 ms | 75.2 ms | 50 | 1 848 | 6 | 21 | 36 | runner-up |

**해석:** o10000이 TPS · p95 · p99 · SENT delta · WAIT ready 다섯 지표 모두에서 우세하다. Open wait가 짧을수록 HALF_OPEN 재진입이 빨라 성공 요청을 더 많이 처리한다.

## 9. failure-rate-threshold 비교

Winner 고정(retry = 2, wait = 200 ms, min-calls = 20, open wait = 10 s).

| threshold | TPS | p95 | p99 | mockCalls | WAIT ready | 판정 |
|---:|---:|---:|---:|---:|---:|---|
| 30 % | 5.63 | 38.1 ms | 143.1 ms | 50 | 1 191 | 너무 민감 → **제외** |
| **50 %** | **5.69** | **38.5 ms** | **47.3 ms** | 253 | 478 | **균형 최우수** |
| 70 % | 5.72 | 32.9 ms | 39.6 ms | 1 091 | 1 217 | upstream 재호출 과다 → **제외** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e67e22,#2ecc71,#e74c3c'}}}}%%
xychart-beta
    title "failure-rate-threshold — p99 latency"
    x-axis ["30", "50", "70"]
    y-axis "p99 (ms)" 0 --> 160
    bar [143.1, 47.3, 39.6]
```

**해석:** 30%는 서킷이 너무 일찍 열려 p99가 치솟고, 70%는 늦게 열려 장애 상태에서도 upstream을 계속 호출한다. 50%가 보호 수준과 처리량의 균형이 가장 좋다.

## 10. 실패 후 복구 시나리오

Winner 조합 고정. 측정 시작 후 mock를 ALWAYS_FAIL 503으로 두었다가, 15s 시점에 ALWAYS_SUCCESS로 전환한다.

### 10.1 Recovery 결과 (run 3회 중앙값)

| TPS | p95 | p99 | mockCalls | WAIT at switch | WAIT after | SENT delta | FAILED delta |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 5.55 | 99.5 ms | 128.2 ms | 195 | 1,121 | 1,430 | 277 | 0 |

복구 자체는 정상 동작한다. 다만 30s measurement 창 안에서 WAIT backlog가 완전히 소진되지는 않으며, 실 운영에서는 후속 폴링 주기에 걸쳐 점진적으로 처리된다.

### 10.2 Recovery 시 open wait 10s vs 30s

| open wait | TPS | p95 | p99 | mockCalls | WAIT at switch | WAIT after | SENT delta | FAILED delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **10 s** | **5.65** | **54.4 ms** | **66.6 ms** | 168 | 1,154 | 1,630 | 225 | 0 | **winner** |
| 30s | 5.54 | 55.8 ms | 426.3 ms | 155 | 839 | 1 577 | 226 | 0 | p99 불안정 |

**해석:** Open wait = 30s는 복구 후에도 서킷이 오래 닫혀 있어 HALF_OPEN 전이가 늦고, 그 사이 쌓인 요청이 한꺼번에 처리되며 p99가 튄다. Recovery 기준으로도 open wait = 10s가 적합하다.

## 11. 최종 운영값

| 파라미터 | 값 | 선정 근거 |
|---|---|---|
| Retry max-attempts | 2 | 3과 TPS 동등, 조합 시 backlog 적음 |
| Retry wait-duration | 200ms | 100 ms과 대등, 재시도 간격 여유 확보 |
| Circuit min-calls | 20 | DLQ 0 · p99 안정 |
| Circuit failure-rate-threshold | 50 % | 보호 수준과 처리량 균형 |
| Circuit wait-in-open-state | 10s | TPS · p99 · recovery 모두 우세 |