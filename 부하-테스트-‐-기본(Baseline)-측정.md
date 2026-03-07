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
| Rabbit Listener Virtual Thread | `listener-virtual-threads = true` |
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
### 메인 성능 요약
| VU | k6 Exit | TPS | p95 | p99 | p99.9 | Error Rate | Hikari Active | Hikari Pending | Threads Running | CPU (app / sys) | Queue Ready (WORK / WAIT / DLQ) |
|---:|--------:|----:|----:|----:|------:|-----------:|--------------:|---------------:|----------------:|----------------:|---------------------------------|
| 5 | 0 | 13.633 | 225.3ms | 242.3ms | 256.1ms | 0.0000 | 4.000 | 0.000 | 4.077 | 0.052 / 0.533 | 29352 / 0 / 0 |
| 10 | 0 | 20.047 | 508.8ms | 845.0ms | 1213.9ms | 0.0000 | 8.692 | 0.000 | 6.846 | 0.076 / 0.864 | 42340 / 0 / 0 |
| 15 | 0 | 20.534 | 762.6ms | 1592.3ms | 2215.6ms | 0.0000 | 13.692 | 0.000 | 9.615 | 0.077 / 0.977 | 45841 / 0 / 0 |
| 20 | 99 | 20.278 | 1159.1ms | 1302.7ms | 1639.3ms | 0.0000 | 19.000 | 0.000 | 14.154 | 0.076 / 0.990 | 47156 / 0 / 0 |

### 보조 DB 진단 표

| VU | Threads Connected | Slow Queries / s | Row Lock Waits / s | Deadlocks / 1m max | Table Locks Waited / 1m max | MySQL CPU | Disk Read B/s | Disk Write B/s |
|---:|------------------:|-----------------:|-------------------:|-------------------:|----------------------------:|----------:|--------------:|---------------:|
| 5 | 18.000 | 0.000 | 0.0149 | 0.0 | 0.0 | 0.718 | 663561 | 6174514 |
| 10 | 23.846 | 0.000 | 0.0000 | 0.0 | 0.0 | 2.438 | 478518 | 11825699 |
| 15 | 27.077 | 0.000 | 0.0000 | 0.0 | 0.0 | 3.974 | 461576 | 8523912 |
| 20 | 31.000 | 0.000 | 0.0126 | 0.0 | 0.0 | 5.029 | 467400 | 7116538 |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#3498db'}}}}%%
xychart-beta
    title "Current Winner Baseline: VU vs TPS"
    x-axis ["VU5", "VU10", "VU15", "VU20"]
    y-axis "TPS" 12 --> 22
    line [13.633, 20.047, 20.534, 20.278]
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c'}}}}%%
xychart-beta
    title "Current Winner Baseline: VU vs p95"
    x-axis ["VU5", "VU10", "VU15", "VU20"]
    y-axis "p95 (ms)" 0 --> 1300
    line [225.3, 508.8, 762.6, 1159.1]
```

## 8. 해석
- `VU10 -> VU15` 구간까지는 TPS가 `20 req/s` 전후로 유지되고, Hikari pending도 `0`이라 pool 부족 신호는 없다.
- `VU20`에서는 에러는 `0`이지만 `p95=1159.1ms`로 threshold를 넘겨 `k6_exit=99`로 기록됐다. 즉 현재 winner 설정 기준 baseline의 tail latency 한계 구간은 `VU20`에 가깝다.
- `VU20`에서도 `Slow Queries`, `Deadlocks`, `Table Locks Waited`는 `0`이다. 성능 저하는 쿼리 실패보다는 동시 처리량 증가에 따른 응답 지연 축에 가깝다.
- `MySQL CPU`는 `VU5 -> VU20`에서 `0.718 -> 5.029`로 증가하지만 `8 vCPU` 기준 아직 포화는 아니다. 현재 baseline은 DB CPU 포화보다 응답 latency가 먼저 한계에 닿는 형태다.
