## 1. 개요

- 모든 후속 실험의 기준선(baseline)을 확보하기 위한 테스트다. 
- Mock은 성공 시나리오(300 – 2,500ms 지연, 실패 없음)로 고정하고, VU만 단계적으로 올려 시스템의 포화 지점을 식별한다.

## 2. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 (k6 · app · mock · MySQL · Redis · RabbitMQ · Prometheus · Grafana) |

## 3. 공통 원칙

1. **OFAT** — 한 번에 하나의 변수만 변경한다.
2. VU와 duration을 고정한 상태에서 비교한다.
3. 매 run 시작 전 `WORK / WAIT / DLQ purge` + DB truncate를 수행하고, queue·DB 모두 0건임을 확인한 뒤 측정을 시작한다.
4. 실패한 run은 성공 집계에 섞지 않고 `FAILED` + 원인 1줄로 별도 기록한다.
5. 설정 스냅샷, 시작·종료 epoch, queue depth, DB 상태를 함께 저장한다.
6. Screening은 warm-up 20s + measure 60s, 최종 확인은 더 길게 잡는다.

## 4. 공통 기록 항목

| 항목 | 기준 |
|---|---|
| TPS | `http_reqs.rate` |
| 지연 | p95 · p99 · p99.9 |
| 에러율 | `http_req_failed.value` |
| DB | HikariCP active / pending, `Threads_running`, slow queries |
| CPU | App process / system CPU, MySQL container CPU |
| Queue | WORK / WAIT / DLQ — ready / unacked |
| Run 상태 | `PASS` / `FAILED` + 실패 원인 |
| 메타데이터 | start / end epoch, 설정 스냅샷, mock 모드 |

## 5. 권장 시작값

| 영역 | 설정 |
|---|---|
| App Virtual Thread | `spring.threads.virtual.enabled = true` |
| Rabbit Listener VT | `listener-virtual-threads = true` |
| Feign Read Timeout | 5 000ms |
| Retry | max-attempts = 2, wait-duration = 200ms, exponential-backoff = false |
| Circuit Breaker | min-calls = 20, failure-rate = 50%, wait-in-open = 10s |
| HikariCP | max-pool-size = 30 |
| Outbox Poll | batch-size = 100 |
| Rabbit Consumer | concurrency = 2, max-concurrency = 2, prefetch = 100, batch-listener = false |
| Mock | `ALWAYS_DELAY 300 – 2,500ms`, failure disabled |

## 6. 측정 조건

| 파라미터 | 값 |
|---|---|
| Queue / DB 초기화 | WORK · WAIT · DLQ purge + outbox · notification · notification_group truncate |
| 사전 검증 | queue-before = 0, db-before = 0 확인 |
| Warm-up | 20s |
| Measurement | 60s |
| k6 sleep | 0.2s |

## 7. 결과

| VU | TPS | p95 | p99 | p99.9 | Error Rate | DB Active | DB Threads | CPU (app / sys) | Queue (W / Wt / D) |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 5 | 14.59 | 175.9 ms | 259.9 ms | 1 221.9 ms | 0.00 % | 10.9 | 3.3 | 0.053 / 0.487 | 38 489 / 0 / 0 |
| 10 | 21.45 | 359.3 ms | 395.7 ms | 427.0 ms | 0.00 % | 14.8 | 6.1 | 0.083 / 0.849 | 52 416 / 0 / 0 |
| 15 | 21.69 | 693.8 ms | 792.2 ms | 945.1 ms | 0.00 % | 19.8 | 9.7 | 0.094 / 0.980 | 53 702 / 0 / 0 |
| 20 | 20.42 | 1 088.6 ms | 1 811.3 ms | 2 141.5 ms | 0.00 % | 25.1 | 14.5 | 0.097 / 0.992 | 53 316 / 0 / 0 |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#3498db'}}}}%%
xychart-beta
    title "VU vs TPS"
    x-axis ["VU5", "VU10", "VU15", "VU20"]
    y-axis "TPS" 12 --> 24
    line [14.589, 21.453, 21.694, 20.418]
```
## 8. 해석

**처리량(TPS):** VU 5 → 10 구간에서 TPS가 47 % 상승하지만, VU 10 → 15에서는 거의 정체(+1 %)되고 VU 20에서는 오히려 소폭 하락한다. 시스템은 VU 10 부근에서 이미 포화에 가까워지며, 이후 VU를 늘려도 처리량 이득이 없다.

**지연(Latency):** VU 10까지는 p95 < 400 ms, p99 < 400 ms로 안정적이다. VU 15에서 p95가 694 ms로 올라가지만 아직 1 000 ms 미만을 유지한다. VU 20에서는 p95가 1 089 ms로 threshold(1 000 ms)를 초과하며 p99는 1 811 ms까지 치솟는다.

**자원 사용:** DB Active 커넥션이 VU에 거의 비례해 증가하고, VU 20에서 25.1로 max-pool-size(30)의 84 %에 도달한다. System CPU도 0.99에 육박해 CPU가 두 번째 병목으로 작용하기 시작한다.

**결론:** VU 10이 처리량·지연 모두 가장 효율적인 운영 지점이며, VU 15는 지연 허용 범위 내에서의 상한, VU 20은 SLA를 만족하지 못하는 과부하 구간이다. 후속 실험에서는 목적에 따라 VU 10(안정 기준선) · VU 15(한계 부근) · VU 20(과부하 검증)을 구분해 해석한다.