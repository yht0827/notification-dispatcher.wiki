
## 1. 개요

부하 테스트 결과를 해석할 때 어떤 대시보드 패널을 어떤 순서로, 어떤 기준으로 읽어야 하는지 정리한다. 단일 지표만으로 판단하지 않고, HTTP → DB → Queue → CPU 순서로 병목을 추적하는 것이 핵심 원칙이다.

## 2. 대시보드 구성

| # | 대시보드 | 주요 관심사 |
|---|---|---|
| 1 | Application — CPU / Memory | 앱·호스트 CPU, Heap 압박 |
| 2 | Application — GC | GC 빈도·정지 시간 |
| 3 | Application — HTTP 응답시간 | TPS, 지연, 에러율 |
| 4 | DB — MySQL | 커넥션 풀, 쿼리 스레드, 컨테이너 CPU |
| 5 | Messaging — RabbitMQ & Redis | Queue depth, ACK 상태, Redis 메모리 |

## 3. 부하 테스트 시 확인 순서

현재 구조에서 병목은 VT 자체보다 DB, queue backlog, consumer tuning 쪽에서 먼저 드러난다. 따라서 아래 순서로 확인하는 것이 해석이 가장 빠르다.

```
① TPS · p95 · p99
② HikariCP pending
③ MySQL Container CPU · MySQL Active Threads
④ WORK / WAIT / DLQ
⑤ process CPU / system CPU
⑥ GC
```

## 4. 최소 판정 규칙

같은 조건을 비교할 때 아래 다섯 가지를 **모두** 만족해야 채택한다.

| # | 조건 |
|---|---|
| 1 | TPS가 동일하거나 개선 |
| 2 | p95 · p99 악화 없음 |
| 3 | HikariCP pending 악화 없음 |
| 4 | MySQL CPU · Threads_running이 과도하게 나빠지지 않음 |
| 5 | WORK / WAIT / DLQ backlog 악화 없음 |

한 줄 요약: HTTP 결과만 좋다고 채택하지 않는다. DB · Queue · CPU까지 함께 봐야 현재 구조에서는 해석이 맞다.

## 5. 패널별 해석

### 5.1 Application — CPU / Memory
<img width="1587" height="341" alt="스크린샷 2026-03-06 17 50 10" src="https://github.com/user-attachments/assets/2f46b500-da8f-4c83-8407-36725509ddf2" />

| 패널 | 지표 | 의미 |
|---|---|---|
| CPU Usage | `process_cpu_usage` | 앱 프로세스 CPU 사용률 (0 – 1 비율값) |
| CPU Usage | `system_cpu_usage` | 호스트 전체 CPU 사용률 (0 – 1 비율값) |
| JVM Memory (Heap) | `jvm_memory_used_bytes` · `committed` · `max` | Heap 압박 여부 |

읽는 법: `0.053 / 0.526`은 process CPU 5.3 % / system CPU 52.6 %를 뜻한다.

판정:
- process CPU만 높으면 → 앱이 CPU-bound일 가능성
- system CPU만 높고 process CPU가 낮으면 → DB · 모니터링 등 다른 컨테이너 영향을 함께 확인

### 5.2 Application — GC
<img width="1577" height="489" alt="스크린샷 2026-03-06 17 50 22" src="https://github.com/user-attachments/assets/5fa323f4-7b76-4e1b-b240-0e6924b9ac3b" />

| 패널 | 지표 | 의미 |
|---|---|---|
| Full GC Count | `jvm_gc_pause_seconds_count` (major) | 부하 중 증가 시 메모리 압박 신호 |
| Minor GC Count | `jvm_gc_pause_seconds_count` (minor) | 객체 생성량 반영 |
| GC Max Pause Time | `jvm_gc_pause_seconds_max` | 응답시간에 직접 영향 |
| GC Count Rate | `rate(jvm_gc_pause_seconds_count)` | 부하 중 GC 빈도 변화 |

판정:
- GC Max Pause > 0.5 s이면 tail latency에 영향 가능
- 현재 실험에서는 GC보다 DB · Queue가 먼저 병목으로 잡히는 편이다

### 5.3 Application — HTTP 응답시간
<img width="1582" height="797" alt="스크린샷 2026-03-06 17 50 36" src="https://github.com/user-attachments/assets/55f1eedd-1f25-4bce-a61e-20794d1a88bd" />

| 패널 | 지표 | 의미 |
|---|---|---|
| TPS | request rate | 처리량 |
| Peak TPS | 1분 최대 TPS | 순간 최대 처리량 |
| p95 | 95th percentile | 운영 기준선 1차 판단 |
| p99 | 99th percentile | tail latency 판단 |
| 에러율 | 5xx 비율 | 실패 여부 |

판정:
- p95 < 1 000 ms를 통과선으로 사용
- p99가 먼저 튀면 DB wait · 락 · backlog 가능성을 우선 의심
- TPS가 같아도 p99가 나쁘면 채택 보류

### 5.4 DB — MySQL
<img width="1589" height="940" alt="스크린샷 2026-03-06 17 50 52" src="https://github.com/user-attachments/assets/5e0f6797-3413-467f-bd00-55fdd901e547" />
<img width="1573" height="294" alt="스크린샷 2026-03-06 17 51 05" src="https://github.com/user-attachments/assets/3d99acc8-db9a-4fe4-aaf3-b925dd9e7409" />

| 패널 | 지표 | 의미 |
|---|---|---|
| MySQL Container CPU | `container_cpu_usage_seconds_total` 기반 | MySQL CPU 코어 사용량 |
| MySQL Active Threads | `mysql_global_status_threads_running` | 현재 실행 중인 쿼리 스레드 수 |
| HikariCP Connection Pool | `active` · `idle` · `pending` | DB 커넥션 풀 상태 |
| DB Connection Acquire Time | `hikaricp_connections_acquire_seconds` | 커넥션 대기 여부 |
| MySQL Query Rate | `mysql_global_status_queries` | 전체 쿼리량 |

판정:
- pending > 0이면 커넥션 풀 병목 신호
- Threads_running 급증 + p99 악화이면 DB 경합 가능성이 크다
- TPS는 정체인데 MySQL CPU만 오르면 과도한 동시성 또는 write amplification 의심

**MySQL Container CPU 읽는 법:** 값 1.0 = 1 vCPU = 100 %. 현재 호스트는 8 vCPU이므로 최대 8.0(800 %)이다.

| 범위 | 상태 |
|---|---|
| 0 – 500 % | 여유 |
| 500 – 650 % | 주의 |
| 650 – 750 % | 높은 부하 |
| 750 – 800 % | 포화에 가까움 |

### 5.5 Messaging — RabbitMQ & Redis
<img width="1584" height="646" alt="스크린샷 2026-03-06 17 51 10" src="https://github.com/user-attachments/assets/d03c7223-2906-4e22-a92f-6b89b561a438" />

| 패널 | 지표 | 의미 |
|---|---|---|
| RabbitMQ Queue Depth | `rabbitmq_queue_messages` | 큐 전체 메시지 수 |
| WORK Queue | `ready` · `unacked` | 소비 속도와 ACK 상태 |
| WAIT Queue | `notification.wait` | retry 누적 여부 |
| DLQ | `notification.dlq` | 실패 메시지 최종 누적 |
| Redis Memory | `redis_memory_used_bytes` | 메모리 압박 여부 |

판정:
- WORK ready 증가 → 소비 속도 부족
- Unacked 증가 → 소비 지연 또는 ACK 문제
- WAIT 증가 → retry 정책 과도 가능성
- DLQ > 0 → 복구 실패 메시지 존재