## 1. 개요
Outbox 폴링의 `batch-size`를 50 → 100 → 200 → 400으로 변경하며 API TPS · tail latency · WORK queue lag를 측정하고, 최적 운영값을 결정한다.

## 2. 결론
| 항목 | 값 |
|---|---|
| 운영 기본값 | `outbox.batch-size = 100` |
| 선정 근거 | TPS · p95 · p99 · WORK lag 전반에서 가장 균형적 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 테스트 조건

| 파라미터 | 값 |
|---|---|
| batch-size 후보 | 50 · 100 · 200 · 400 |
| VU | 15 |
| Warm-up / Measurement | 20 s / 60 s |
| 초기화 | 매 run 전 WORK · WAIT · DLQ purge + outbox · notification · notification_group truncate |
| 사전 검증 | queue-before = 0, db-before = 0 확인 |

## 5. 1차 Screening

| batch | API TPS | Consumer msg/s | Avg | p95 | p99 | Error Rate | Lag (after) | DB write TPS | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 50 | 19.09 | 381.9 | 580.4 ms | 825.8 ms | 930.1 ms | 0.00 % | 42,472 | 1,247.3 | baseline 수준 |
| **100** | **26.24** | **524.8** | **368.2 ms** | **651.4 ms** | **722.2 ms** | **0.00 %** | **39,429** | **1,077.7** | **1차 winner** |
| 200 | 22.25 | 445.0 | 470.7 ms | 685.1 ms | 755.9 ms | 0.00 % | 52,660 | 1,211.6 | lag 불리 |
| 400 | 24.03 | 480.6 | 420.5 ms | 607.2 ms | 1,085.8 ms | 0.00 % | 66,498 | 1,185.2 | p99 · lag 불리 |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#3498db'}}}}%%
xychart-beta
    title "batch-size vs API TPS"
    x-axis ["50", "100", "200", "400"]
    y-axis "TPS" 18 --> 28
    line [19.09, 26.24, 22.25, 24.03]
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#9b59b6'}}}}%%
xychart-beta
    title "batch-size vs WORK lag (after)"
    x-axis ["50", "100", "200", "400"]
    y-axis "lag (건)" 30000 --> 70000
    line [42472, 39429, 52660, 66498]
```

**해석:**

**50 → 100 (폴링 오버헤드 해소):** TPS가 37 % 상승하고 p95 · p99 · lag 모두 개선된다. Batch 50은 poll 1회당 처리량이 적어 폴링 빈도가 높아지고, 그만큼 DB round-trip 오버헤드가 커지는 구간이다.

**100 → 200 (트랜잭션 길이 역전):** TPS가 오히려 하락하고 lag가 33 % 증가한다. Batch가 커질수록 한 번의 poll에서 처리하는 row 수와 write 양이 함께 늘어나 트랜잭션이 길어진다. 트랜잭션이 길어지면 lock 보유 시간도 같이 늘어나고, 그 사이 다른 worker thread가 대기하면서 전체 처리 효율이 떨어진다.

**400 (DB 경합 지배):** p95는 가장 낮지만 p99가 1 086 ms로 치솟고 lag가 66 498건으로 최악이다. 큰 batch가 항상 유리하지 않다는 신호로 봐야 하며, 구체적으로 세 가지가 겹친다.

- batch가 클수록 한 번의 DB write 트랜잭션이 길어져 lock 보유 시간이 증가한다.
- 그 사이 다른 thread가 대기하면서 tail latency가 급등한다.
- poll 1회가 오래 걸리면 다음 poll 시작도 늦어져 WORK queue에 메시지가 더 쌓인다.

즉 400은 polling overhead는 줄이지만, DB 경합과 긴 처리 주기로 인해 시스템 전체 흐름이 오히려 무거워진 것이다.

## 6. Shortlist 재검증 — 100 vs 200 (run 3회 중앙값)

| batch | TPS | p95 | p99 | p99.9 | WORK ready | DB Active | DB Threads | process CPU | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **100** | **19.68** | **788.6 ms** | **1 140.4 ms** | **1 420.9 ms** | **42 568** | 15.08 | 9.46 | 0.086 | **winner** |
| 200 | 19.84 | 844.6 ms | 1,502.7 ms | 1 913.4 ms | 50 861 | 15.38 | 9.69 | 0.088 | runner-up |

200의 TPS 이득은 +0.8 %로 사실상 오차 범위다. 반면 100이 모든 지표에서 우세하다.

| 지표 | 100 vs 200 변화 |
|---|---|
| p95 | −6.6 % |
| p99 | **−24.1 %** |
| p99.9 | **−25.8 %** |
| WORK lag | **−16.3 %** |

처리량이 거의 같다면 tail latency와 lag가 더 안정적인 쪽을 선택하는 것이 맞다.

## 7. 운영 기본값

| 부하 수준 | 권장 batch-size |
|---|---|
| 현재 운영 기준 | **100** |
| 처리량 극대화 목적 | 200도 후보이나 tail latency · lag 악화 감수 필요 |

현재 운영 설정: `outbox.batch-size = 100`