
## 1. 개요

외부 채널 API의 일시 장애(`5xx`, timeout, external `429`)가 들어왔을 때 애플리케이션이 재시도와 서킷 브레이커로 얼마나 안정적으로 흡수하는지 검증한다. 목표는 최대 TPS가 아니라, WAIT 적체와 tail latency를 통제하면서 최종 성공률을 유지하는 설정을 고르는 것이다.

## 2. 왜 쓰는가

### 2.1 Retry

외부 채널 API 장애가 항상 영구 장애는 아니다. 순간 네트워크 timeout, provider의 짧은 `5xx`, 일시적인 연결 재시도 가능 상태 등 짧은 일시 실패가 많다. 이때 즉시 실패 처리하면 성공할 수 있는 요청도 WAIT나 DLQ로 밀리게 된다.

Retry는 같은 소비 시도 안에서 한 번 더 복구하는 역할이다. 예를 들어 이메일 1건의 첫 호출이 timeout 났을 때, 200ms 뒤 재시도하여 성공하면 queue 재적체 없이 같은 흐름에서 바로 처리된다.

### 2.2 Circuit Breaker

외부 API가 연속으로 실패할 때 계속 호출하면 consumer thread가 묶이고, retry와 WAIT가 동시에 불어나며, p99가 빠르게 악화된다.

Circuit Breaker는 이런 구간에서 회로를 열어 직접 호출을 차단하고 시스템을 보호한다. Provider가 회복되면 HALF_OPEN 상태에서 정상 여부를 확인한 뒤 회로를 닫는다.

### 2.3 왜 둘 다 필요한가

Retry만 있으면 provider가 오래 죽었을 때 계속 재시도하면서 tail latency와 적체가 커진다. Circuit만 있으면 짧은 흔들림도 너무 빨리 포기해서 성공률이 떨어진다. 따라서 **짧은 실패는 Retry로 복구, 연속 실패는 Circuit Breaker로 차단**하는 조합으로 가져간다.

## 3. 결론

Retry `max-attempts=2 / wait=200ms`, Circuit Breaker `min-calls=20 / failure-rate=50% / open-wait=10s` 조합이 TPS·p99·WAIT backlog·복구 속도 전 영역에서 가장 균형적이다.

| 파라미터 | 값 | 선정 근거 |
|---|---|---|
| Retry max-attempts | 2 | 3과 TPS 동등하면서 조합 시 WAIT backlog·mockCalls가 적음 (7절 참조) |
| Retry wait-duration | 200 ms | 100 ms과 대등한 성능이면서 재시도 간격에 여유를 확보 |
| Circuit min-calls | 20 | DLQ 0건 유지 · p99 43ms로 안정 (6.3절 참조) |
| Circuit failure-rate-threshold | 50 % | 30%는 서킷이 너무 일찍 열려 p99 143ms, 70%는 upstream 재호출 과다. 50%가 균형점 (9절 참조) |
| Circuit wait-in-open-state | 10 s | 30s 대비 TPS·p99·recovery 속도 모두 우세 (10절 참조) |

## 4. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 (k6 + app + mock + MySQL + Redis + RabbitMQ + Prometheus + Grafana) |

> **용어:** VU = Virtual User (k6 부하 생성 단위). VU15 = 동시 사용자 15명 시뮬레이션.

## 5. 테스트 조건

### 5.1 공통 조건

| 파라미터 | 값 |
|---|---|
| VU | 15 |
| Warm-up / Measurement | 10 s / 30 s |
| 초기화 | 매 run 전 queue purge + DB truncate |

### 5.2 판단 기준

| 지표 | 기준 | 비고 |
|---|---|---|
| p99 latency | < 100 ms | 이 이상을 "tail 불안정"으로 판단 |
| WAIT ready | 낮을수록 좋음 | 재처리 대기 적체량 |
| DLQ ready | 0건 목표 | 최종 실패로 빠진 메시지 |
| mockCalls | 과다하지 않을 것 | upstream 부하 전파 여부 |

> 아래 해석에서 "안정적", "과다", "균형적" 등의 표현은 위 기준에 근거한다.

### 5.3 시나리오 정의

| 시나리오 | 설명 | 관찰 목적 |
|---|---|---|
| RANDOM 503 | 요청 일부가 랜덤으로 503 실패 | Retry·Circuit의 실 운영형 반응 |
| ALWAYS_FAIL 503 | 모든 요청이 503 실패 | Circuit이 언제 열리는지, upstream 보호 효과 |
| ALWAYS_DELAY | 항상 지연 후 성공 | timeout·대기 구간 영향만 분리 |

## 6. 1차 Screening — 단독 파라미터

### 6.1 Retry: max-attempts

시나리오: RANDOM 503, circuit 사실상 비활성화.

| max-attempts | TPS | p95 | p99 | mockCalls | WAIT ready | SENT delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 5.61 | 41.9 ms | 330.0 ms | 1,165 | 188 | 819 | 첫 실패가 곧 WAIT → backlog 과다. **제외** |
| **2** | **5.71** | **32.7 ms** | **39.6 ms** | **1,370** | **15** | **960** | **2순위** |
| **3** | **5.73** | **31.0 ms** | **43.6 ms** | **1,397** | **2** | **987** | **1순위** |
| 5 | 5.52 | 54.9 ms | 918.9 ms | 1,336 | 0 | 931 | 재시도 누적 → tail 급악화. **제외** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c,#f1c40f,#2ecc71,#e74c3c'}}}}%%
xychart-beta
    title "max-attempts — p99 latency"
    x-axis ["1", "2", "3", "5"]
    y-axis "p99 (ms)" 0 --> 1000
    bar [330.0, 39.6, 43.6, 918.9]
```

**해석:** attempts=1이면 첫 실패가 곧바로 WAIT로 빠져 backlog 188건이 쌓인다. 2·3은 TPS·p99 모두 안정적이다. 5부터는 재시도 누적이 tail latency를 끌어올린다 (p99 918ms). 2와 3은 TPS 차이 0.02로 사실상 동등하므로, 조합 테스트에서 backlog 영향을 추가로 비교한다.

### 6.2 Retry: wait-duration

시나리오: RANDOM 503, max-attempts=3.

| wait-duration | TPS | p95 | p99 | mockCalls | WORK ready | WAIT ready | SENT delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **100 ms** | **5.69** | **35.6 ms** | **41.1 ms** | **1,242** | **0** | **1** | **856** | **1순위** |
| **200 ms** | **5.70** | **36.8 ms** | **70.7 ms** | **1,344** | **0** | **4** | **946** | **2순위** |
| 500 ms | 5.50 | 41.2 ms | 1,014.0 ms | 694 | 1,110 | 6 | 487 | 대기 과다 → WORK backlog 1,110. **제외** |
| 1,000 ms | 5.67 | 37.2 ms | 60.9 ms | 328 | 1,687 | 1 | 231 | mockCalls 328로 급감, WORK 적체. **제외** |

**해석:** 500ms 이상은 대기 시간이 길어져 WORK backlog가 쌓이고 mockCalls 자체가 급감한다. 100·200ms가 안정적이며, 200ms는 100ms 대비 SENT delta가 10% 높아 실제 처리 완료량에서 소폭 유리하다.

### 6.3 Circuit: minimum-number-of-calls

시나리오: ALWAYS_FAIL 503, retry=1, failure-rate=50%, open wait=10s.

| min-calls | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 5 | 5.66 | 45.8 ms | 86.6 ms | 22 | 1,278 | 74 | DLQ 74건 발생 → 너무 공격적. **제외** |
| 10 | 5.59 | 50.4 ms | 452.1 ms | 30 | 1,905 | 0 | p99 452ms → 기준 초과. **제외** |
| **20** | **5.70** | **35.7 ms** | **43.0 ms** | **30** | **1,830** | **0** | **DLQ 0 · p99 안정. 1순위** |
| 50 | 5.60 | 57.8 ms | 64.6 ms | 30 | 1,800 | 0 | p99 64ms로 양호하나 20 대비 열세. **2순위** |

**해석:** min-calls=5는 샘플이 너무 적은 상태에서 서킷이 열려 정상 요청까지 차단하며, DLQ 74건이 발생한다. 10은 p99가 452ms로 불안정하다. 20이 DLQ 0·p99 43ms로 가장 균형적이다.

### 6.4 Circuit: wait-duration-in-open-state

시나리오: ALWAYS_FAIL 503, retry=1, min-calls=10, failure-rate=50%.

| open wait | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 5 s | 5.51 | 65.0 ms | 593.0 ms | 60 | 1,800 | 0 | HALF_OPEN 재진입 과다 → p99 급등. **제외** |
| **10 s** | **5.61** | **61.4 ms** | **70.2 ms** | **40** | **1,413** | **105** | **2순위** |
| **30 s** | **5.70** | **39.0 ms** | **55.2 ms** | **10** | **1,893** | **0** | **보호 최우선 후보** |

**해석:** 5s는 HALF_OPEN 재진입이 잦아 장애 중에도 upstream을 계속 호출하며 p99 593ms까지 치솟는다. 10s와 30s는 모두 안정적이나, 10s는 DLQ 105건이 발생하는 반면 30s는 0건이다. 다만 30s는 복구 지연 리스크가 있어 10절에서 recovery 시나리오로 추가 검증한다.

## 7. 2차 Screening — Retry + Circuit 조합

고정: min-calls=20, failure-rate=50%, 시나리오 RANDOM 503 (실패 확률 60%).

> 조합 표기: `rX` = retry max-attempts, `wY` = wait-duration(ms), `oZ` = open wait(ms).

| 조합 | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | 판정 |
|---|---:|---:|---:|---:|---:|---:|---|
| r3-w100-o30000 | 5.71 | 33.9 ms | 59.5 ms | 158 | 2,003 | 0 | WAIT 2,003으로 최대 → **제외** |
| r3-w100-o10000 | 5.56 | 44.3 ms | 664.2 ms | 614 | 1,623 | 0 | mockCalls 614 + p99 664ms → 재호출 과다. **제외** |
| r2-w200-o30000 | 5.67 | 40.2 ms | 75.2 ms | 167 | 936 | 123 | DLQ 123건 발생. 보호·정리 후보 |
| **r2-w200-o10000** | **5.69** | **36.2 ms** | **65.2 ms** | **90** | **1,208** | **18** | **TPS·p99·mockCalls 모두 안정. 최우수** |

**해석:** r3 조합은 retry 횟수가 많아 장애 구간에서 mockCalls가 폭증(614건)하거나 WAIT backlog가 과도(2,003건)하다. r2-w200 조합이 TPS·p99·backlog 모두 안정적이며, open wait=10s가 30s보다 DLQ는 소폭 많지만 WAIT·p99에서 유리하다.

## 8. Winner 재검증 (run 3회 중앙값)

| 조합 | TPS | p95 | p99 | mockCalls | WAIT ready | DLQ ready | SENT delta | FAILED delta | 판정 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **r2-w200-o10000** | **5.69** | **38.9 ms** | **60.9 ms** | **182** | **1,248** | **18** | **72** | **25** | **winner** |
| r2-w200-o30000 | 5.67 | 40.9 ms | 75.2 ms | 50 | 1,848 | 6 | 21 | 36 | runner-up |

**해석:** o10000이 TPS(5.69 vs 5.67)·p95(38.9 vs 40.9)·p99(60.9 vs 75.2)·SENT delta(72 vs 21)·WAIT ready(1,248 vs 1,848) 다섯 지표 모두에서 우세하다. open wait가 짧을수록 HALF_OPEN 재진입이 빨라 성공 요청을 더 많이 처리한다. DLQ는 18 vs 6으로 o30000이 낫지만, SENT delta 3.4배 차이를 감안하면 o10000이 전체적으로 유리하다.

## 9. failure-rate-threshold 비교

Winner 고정 (retry=2, wait=200ms, min-calls=20, open wait=10s).

| threshold | TPS | p95 | p99 | mockCalls | WAIT ready | 판정 |
|---:|---:|---:|---:|---:|---:|---|
| 30 % | 5.63 | 38.1 ms | 143.1 ms | 50 | 1,191 | 서킷이 너무 일찍 열려 p99 143ms. **제외** |
| **50 %** | **5.69** | **38.5 ms** | **47.3 ms** | **253** | **478** | **WAIT 최소 + p99 안정. 최우수** |
| 70 % | 5.72 | 32.9 ms | 39.6 ms | 1,091 | 1,217 | mockCalls 1,091 → upstream 부하 전파 과다. **제외** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e67e22,#2ecc71,#e74c3c'}}}}%%
xychart-beta
    title "failure-rate-threshold — p99 latency"
    x-axis ["30", "50", "70"]
    y-axis "p99 (ms)" 0 --> 160
    bar [143.1, 47.3, 39.6]
```

**해석:** 30%는 failure window가 좁아 정상 구간에서도 서킷이 열리며 p99가 기준을 초과한다. 70%는 p99는 좋으나 mockCalls 1,091로 장애 중에도 upstream을 과다 호출한다. 50%가 WAIT 478(최소)·p99 47ms·mockCalls 253으로 보호 수준과 처리량의 균형이 가장 좋다.

## 10. 실패 후 복구 시나리오

Winner 조합 고정. 측정 시작 후 mock를 ALWAYS_FAIL 503으로 두었다가, 15s 시점에 ALWAYS_SUCCESS로 전환한다.

### 10.1 Recovery 결과 (run 3회 중앙값)

| TPS | p95 | p99 | mockCalls | WAIT at switch | WAIT after | SENT delta | FAILED delta |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 5.55 | 99.5 ms | 128.2 ms | 195 | 1,121 | 1,430 | 277 | 0 |

복구 자체는 정상 동작한다 (FAILED delta 0). 다만 30s measurement 창 안에서 WAIT backlog가 완전히 소진되지는 않으며(1,121 → 1,430), 실 운영에서는 후속 폴링 주기에 걸쳐 점진적으로 처리된다.

> WAIT after가 WAIT at switch보다 높은 이유: 복구 직후에도 이미 queue에 적재된 메시지들이 계속 소비·실패·WAIT 이동되는 구간이 있기 때문이다. 서킷이 HALF_OPEN → CLOSED로 전이된 후 점진적으로 감소한다.

### 10.2 Recovery 시 open wait 10s vs 30s

| open wait | TPS | p95 | p99 | mockCalls | WAIT at switch | WAIT after | SENT delta | FAILED delta | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **10 s** | **5.65** | **54.4 ms** | **66.6 ms** | **168** | **1,154** | **1,630** | **225** | **0** | **winner** |
| 30 s | 5.54 | 55.8 ms | 426.3 ms | 155 | 839 | 1,577 | 226 | 0 | p99 426ms → 복구 후 burst 불안정 |

**해석:** open wait=30s는 복구 후에도 서킷이 오래 열려 있어 HALF_OPEN 전이가 늦고, 그 사이 쌓인 요청이 한꺼번에 처리되며 p99가 426ms로 튄다. Recovery 기준으로도 open wait=10s가 적합하다.

## 11. 최종 운영값

| 파라미터 | 값 | 선정 근거 |
|---|---|---|
| Retry max-attempts | 2 | 3과 TPS 동등(5.71 vs 5.73), 조합 시 mockCalls·WAIT backlog가 적음 (7절) |
| Retry wait-duration | 200 ms | 100ms과 대등한 성능, SENT delta 10% 우위로 실 처리 완료량 유리 (6.2절) |
| Circuit min-calls | 20 | DLQ 0건 · p99 43ms 안정 (6.3절) |
| Circuit failure-rate-threshold | 50 % | 30%는 p99 143ms 초과, 70%는 mockCalls 과다. 50%가 균형점 (9절) |
| Circuit wait-in-open-state | 10 s | 30s 대비 TPS·p99·recovery 속도 모두 우세 (8절, 10절) |