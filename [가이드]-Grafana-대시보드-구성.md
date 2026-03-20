# Grafana 대시보드 구성

## 1. 개요

부하 테스트 결과를 해석할 때 어떤 패널을 어떤 순서로 보고, 어떤 조합으로 판단해야 하는지 정리한 문서다.
현재 구조에서는 단일 지표만으로 결론을 내리면 해석이 틀어지기 쉽다. 기본 원칙은 아래와 같다.

- HTTP 결과만 보고 채택하지 않는다
- DB 연결, 락, CPU, Queue backlog를 같이 본다.

## 2. 대시보드 구성

| # | 대시보드 | 주요 관심사 |
|---|---|---|
| 1 | Application - CPU / Memory | 앱 CPU, 시스템 CPU, Heap 압박 |
| 2 | Application - GC | GC 빈도, pause time |
| 3 | Application - HTTP 응답시간 | TPS, p95, p99, 에러율 |
| 4 | DB - MySQL | DB 연결, lock wait, deadlock, CPU, Disk I/O |
| 5 | Messaging - RabbitMQ & Redis | WORK/WAIT/DLQ depth, ACK 상태, Redis 메모리 |

## 3. 부하 테스트 시 확인 순서

현재 구조에서 가장 빠른 판정 순서는 아래다.

```text
① TPS / p95 / p99
② Hikari Pending
③ DB Connections / Threads Running
④ Row Lock Wait / Deadlocks
⑤ MySQL CPU / Disk I/O
⑥ WORK / WAIT / DLQ
⑦ process CPU / system CPU
⑧ GC
```


해석 원칙:
- `p99`가 먼저 튀면 DB lock, backlog, connection 대기를 먼저 의심한다
- `TPS`가 비슷해도 `pending`, `deadlock`, `lag`가 나빠지면 채택하지 않는다
- CPU만 높다고 병목으로 단정하지 말고, lock wait나 queue 적체를 같이 본다

## 4. 현재 DB - MySQL 핵심 6개 패널

현재 DB row는 아래 6개 패널 기준으로 본다.

| 패널 | 주요 지표 | 무엇을 보는가 |
|---|---|---|
| MySQL Connections & Active Threads | `threads_connected`, `threads_running`, `max_connections` | DB 전체 연결 수와 현재 실행 중 쿼리 수 |
| MySQL Slow Queries & Query Rate | `queries/s`, `slow_queries/s` | 전체 쿼리량과 슬로우 쿼리 발생 여부 |
| HikariCP Connection Pool | `active`, `idle`, `pending`, `max` | 앱 기준 DB 커넥션 풀 포화 여부 |
| MySQL Row Lock Wait Time | `innodb_row_lock_time_avg`, `max` | 행 잠금 대기 시간 |
| MySQL Deadlocks / Table Locks Waited | `deadlocks/1m`, `table_locks_waited/1m` | deadlock과 락 경합 증가 여부 |
| MySQL CPU & Disk I/O | `container cpu`, `read bytes/s`, `write bytes/s` | CPU pressure와 디스크 throughput |

## 5. 최소 채택 규칙

같은 조건을 비교할 때 아래를 같이 만족해야 채택한다.

| # | 조건 |
|---|---|
| 1 | TPS가 동일하거나 개선 |
| 2 | p95, p99 악화 없음 |
| 3 | Hikari `pending` 악화 없음 |
| 4 | DB connections / threads / lock wait가 과도하게 나빠지지 않음 |
| 5 | MySQL CPU 또는 Disk I/O만 일방적으로 치솟지 않음 |
| 6 | WORK / WAIT / DLQ backlog 악화 없음 |

한 줄 요약:
- HTTP 결과 + DB + Queue를 같이 보고 채택한다

## 6. 패널별 읽는 법

### 6.1 Application - CPU / Memory
<img width="1578" height="301" alt="스크린샷 2026-03-07 11 12 25" src="https://github.com/user-attachments/assets/2e4388f4-e711-4678-a498-0806ca6e4750" />

| 패널 | 지표 | 의미 |
|---|---|---|
| CPU Usage | `process_cpu_usage` | 앱 프로세스 CPU 사용률 (0~1) |
| CPU Usage | `system_cpu_usage` | 호스트 전체 CPU 사용률 (0~1) |
| JVM Memory (Heap) | `used`, `committed`, `max` | Heap 압박 여부 |

읽는 법:
- `0.053 / 0.526` = process CPU `5.3%`, system CPU `52.6%`

판정:
- process CPU만 높다 → 앱 CPU-bound 가능성
- system CPU만 높다 → DB, exporter, 다른 컨테이너 영향 포함 확인

### 6.2 Application - GC
<img width="1575" height="460" alt="스크린샷 2026-03-07 11 12 45" src="https://github.com/user-attachments/assets/003994ac-a59e-4663-95ba-260593e3a364" />

| 패널 | 지표 | 의미 |
|---|---|---|
| Full GC Count | major GC count | 부하 중 증가 시 메모리 압박 신호 |
| Minor GC Count | minor GC count | 객체 생성량 반영 |
| GC Max Pause Time | max pause | 응답시간 spike와 직접 연결 |
| GC Count Rate | GC/min | 부하 중 GC 빈도 변화 |

판정:
- `GC Max Pause > 0.5s`면 tail latency 영향 가능
- 현재 실험에서는 GC보다 DB/Queue가 먼저 병목으로 잡히는 편이다

### 6.3 Application - HTTP 응답시간
<img width="1578" height="759" alt="스크린샷 2026-03-07 11 13 14" src="https://github.com/user-attachments/assets/71b5e6ff-da4a-4003-a753-d69f8191b48d" />

| 패널 | 지표 | 의미 |
|---|---|---|
| TPS | request rate | 처리량 |
| Peak TPS | 최근 30분 최대 TPS | 순간 최대 처리량 |
| p95 | 95th percentile | 운영 기준선 1차 판단 |
| p99 | 99th percentile | tail latency 판단 |
| 에러율 | 5xx 비율 | 실패 여부 |

판정:
- `p95 < 1000ms`를 기본 통과선으로 사용
- `p99`가 먼저 튀면 DB wait, lock wait, backlog를 먼저 본다
- TPS가 같아도 `p99`가 나쁘면 채택 보류

### 6.4 DB Connection 수
<img width="785" height="607" alt="스크린샷 2026-03-07 11 13 55" src="https://github.com/user-attachments/assets/fbca8193-c198-4b66-8826-bffc7f3d2512" />

주요 지표:
- `threads_connected` = DB 전체 연결 수
- `max_connections` = DB 허용 최대 연결 수
- `hikaricp_connections_active` = 앱이 실제 사용 중인 커넥션 수
- `hikaricp_connections_pending` = 커넥션 기다리는 요청 수
- `hikaricp_connections_max` = 앱 풀 최대 크기

판정:
- `Active ~= Max` 이고 `Pending > 0` → 앱 커넥션 풀 병목
- `threads_connected`가 높고 `threads_running`도 높다 → DB 연결/실행 부하 동시 증가
- `threads_connected`는 높은데 `pending`은 낮다 → 연결 수는 많지만 즉시 병목은 아닐 수 있음

### 6.5 Slow Query 발생 여부
<img width="784" height="298" alt="스크린샷 2026-03-07 11 14 11" src="https://github.com/user-attachments/assets/b62bb481-ec4b-4ac5-bf8e-939ec4474e67" />

주요 지표:
- `Slow Queries / s`
- `Queries / s`

판정:
- `Slow Queries / s = 0`이면 일단 정상
- 부하 중 지속적으로 올라가면 쿼리, 락, I/O 병목 후보
- `Queries / s`는 유지되는데 `Slow Queries / s`만 올라가면 tail latency와 함께 해석

### 6.6 Lock wait / Deadlock
<img width="785" height="294" alt="스크린샷 2026-03-07 11 14 47" src="https://github.com/user-attachments/assets/ccd9351f-f092-4882-a8db-643041637189" />
<img width="784" height="296" alt="스크린샷 2026-03-07 11 14 32" src="https://github.com/user-attachments/assets/5b851f71-8659-48fb-91be-47a1629a15fe" />

주요 지표:
- `Row Lock Avg Wait (ms)`
- `Row Lock Max Wait (ms)`
- `Deadlocks / 1m`
- `Table Locks Waited / 1m`

판정:
- `Row Lock Avg/Max` 상승 → 같은 row 경쟁 증가
- `Deadlocks / 1m > 0` → 쓰기 경합이 실제 deadlock으로 터진 상태
- `Table Locks Waited / 1m` 증가 → 메타데이터/테이블 수준 락 경합 보조 신호

주의:
- 현재 deadlock 패널은 `info_schema.innodb_metrics` collector 기반이다
- exporter 쪽에서 해당 collector가 꺼져 있으면 deadlock 수는 보이지 않는다
- 현재 로컬 구성은 deadlock metric 수집이 켜진 상태다

### 6.7 DB CPU / Disk I/O 사용률
<img width="778" height="299" alt="스크린샷 2026-03-07 11 15 08" src="https://github.com/user-attachments/assets/a60b9370-2845-4520-9dd8-7697a6776ad1" />

주요 지표:
- `MySQL CPU`
- `Read Bytes / s`
- `Write Bytes / s`

CPU 읽는 법:
- `1.0 = 1 vCPU = 100%`
- 현재 호스트는 `8 vCPU`
- 따라서 `6.0 = 600% = 6 vCPU = 전체의 75%`

권장 해석 범위:

| 범위 | 상태 |
|---|---|
| `0 ~ 5.0` | 여유 |
| `5.0 ~ 6.5` | 주의 |
| `6.5 ~ 7.5` | 높은 부하 |
| `7.5 ~ 8.0` | 포화에 가까움 |

Disk I/O 읽는 법:
- 현재 패널의 `Read/Write Bytes / s`는 **I/O 사용률(%)이 아니라 throughput**이다
- 값이 높다고 무조건 문제는 아니고, 아래와 같이 같이 봐야 한다
  - `p99` 상승
  - `slow queries` 증가
  - `row lock wait` 또는 `threads_running` 증가

즉:
- CPU는 pressure 지표
- Disk I/O는 throughput 지표
- 둘을 합쳐서 해석해야 한다

### 6.8 Messaging - RabbitMQ & Redis
<img width="1568" height="600" alt="스크린샷 2026-03-07 11 15 48" src="https://github.com/user-attachments/assets/c468d753-2008-42f5-8091-47a1bf84670d" />

| 패널 | 지표 | 의미 |
|---|---|---|
| RabbitMQ Queue Depth | 전체 메시지 수 | 큐 적체 |
| WORK Queue | `ready`, `unacked` | 소비 속도와 ACK 상태 |
| WAIT Queue | retry 누적 | 재시도 과다 여부 |
| DLQ | 최종 실패 누적 | 복구 실패 메시지 |
| Redis Memory | 메모리 사용량 | 부가 상태 확인 |

판정:
- `WORK ready` 증가 → 소비 속도 부족
- `Unacked` 증가 → 소비 지연 또는 ACK 문제
- `WAIT` 증가 → retry 정책 과도 가능성
- `DLQ > 0` → 복구 실패 메시지 존재

## 7. 빠른 병목 진단 표

| 증상 | 먼저 볼 것 | 해석 |
|---|---|---|
| TPS 정체 + `pending` 증가 | Hikari Pool | 앱 커넥션 풀 병목 |
| p99 급등 + row lock wait 증가 | Row Lock / Deadlock | DB 락 경합 |
| TPS 정체 + MySQL CPU만 상승 | CPU & Disk I/O | 과도한 동시성 또는 write amplification |
| p99 급등 + slow query 증가 | Slow Queries | 쿼리/I/O 병목 |
| WORK ready 증가 | RabbitMQ Queue | consumer 처리량 부족 |
| WAIT 증가 | WAIT Queue + Retry 설정 | 재시도 정책 과도 |