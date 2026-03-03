## 대시보드 구성
1. Application - CPU / Memory 
2. Application - GC
3. Application - HTTP 응답시간
4. DB - MySQL
5. Redis - Streams & Memory

## 1. Application - CPU / Memory
![Application - CPU / Memory](https://github.com/user-attachments/assets/afe55643-3a62-4cf4-b600-90ce51091052)

| 패널 | 지표 | 설명 | 주목 기준 |
|------|------|------|-----------|
| CPU Usage | `process_cpu_usage` | 애플리케이션 프로세스 CPU 사용률 | 80% 이상 지속 시 CPU 병목 |
| | `system_cpu_usage` | 시스템 전체 CPU 사용률 | Process CPU와 함께 확인 |
| JVM Memory (Heap) | `jvm_memory_used_bytes` | 현재 Heap 사용량 | Max에 근접하면 GC 빈발 |
| | `jvm_memory_committed_bytes` | JVM이 OS에 확보한 Heap 크기 | Used와의 차이가 여유 공간 |
| | `jvm_memory_max_bytes` | Heap 최대 크기 (-Xmx) | 기준선으로 활용 |

## 2. Application - GC
![Application - GC](https://github.com/user-attachments/assets/d205be7b-2a1f-4418-a843-e25f29c80f3d)

| 패널 | 지표 | 설명 | 주목 기준 |
|------|------|------|-----------|
| Full GC Count | `jvm_gc_pause_seconds_count` (major) | 누적 Full GC 횟수 | 부하 중 증가하면 메모리 압박 신호 |
| Minor GC Count | `jvm_gc_pause_seconds_count` (minor) | 누적 Minor GC 횟수 | 빈도가 너무 높으면 객체 생성 과다 |
| GC Max Pause Time | `jvm_gc_pause_seconds_max` | GC로 인한 최대 STW(Stop-The-World) 시간 | 수백ms 이상이면 응답 지연 원인 |
| Live Data Size (Old Gen) | `jvm_gc_live_data_size_bytes` | Old Gen에 살아있는 객체 크기 | 지속 증가하면 메모리 누수 의심 |
| GC Count Rate | `rate(jvm_gc_pause_seconds_count)` | 분당 GC 발생 횟수 | 급증 시 메모리 부족 신호 |
| GC Pause Duration | `jvm_gc_pause_seconds_sum` | GC pause 시간 누적 분포 | p99 pause > 500ms면 응답시간 영향 |
### GC 용어 설명

| 용어 | 설명 |
|------|------|
| Minor GC | Young Gen 정리. 짧고 빈번. 일반적으로 수ms |
| Full GC | Old Gen + Young Gen 전체 정리. STW 발생. 수백ms ~ 수초 |
| STW (Stop-The-World) | GC 실행 중 모든 애플리케이션 스레드 정지 구간 |
| Old Gen | 오래된 객체가 이동하는 영역. Full GC 대상 |

## 3. Application - HTTP 응답시간
![Application - HTTP 응답시간](https://github.com/user-attachments/assets/e3deb831-9474-452b-9780-fafe88b7f916)
### Stat 패널 (현재값 요약)

| 패널 | 설명 | 임계값 |
|------|------|--------|
| TPS | 현재 초당 처리 요청 수 | 부하 증가 시 선형 증가 여부 확인 |
| Peak TPS | 최근 1분 기준 최대 TPS | 시스템 최대 처리 능력 지표 |
| P95 응답시간 | 상위 5%를 제외한 최대 응답시간 | **1000ms 초과 시 임계값 위반** |
| P99 응답시간 | 상위 1%를 제외한 최대 응답시간 | **2000ms 초과 시 임계값 위반** |
| 에러율 | 5xx 응답 비율 | **5% 초과 시 이상** |

### 시계열 패널

| 패널 | 설명 | 활용 방법 |
|------|------|-----------|
| HTTP Response Time (P50/P95/P99) | 응답시간 추이 그래프 | P99가 P95보다 먼저 치솟으면 병목 시작 신호 |
| HTTP Request Rate & Error Rate | 요청량과 에러율 동시 표시 | 에러율 급등 시점과 요청량 연관 분석 |
| HTTP Response Time by URI (P95) | URI별 P95 응답시간 | 느린 엔드포인트 식별 |

### Percentile 이해

```
P50 (median) : 전체 요청의 50%가 이 시간 이내
P95          : 전체 요청의 95%가 이 시간 이내
P99          : 전체 요청의 99%가 이 시간 이내

P50가 낮고 P99가 높은 경우 → 대부분 빠르지만 일부 요청이 극단적으로 느림
                            → 커넥션 풀 고갈, 락 경합 등이 원인인 경우 많음
```


## 4. DB - MySQL
![DB - MySQL](https://github.com/user-attachments/assets/c0567ec3-9bfc-4b1a-9716-338844d5f189)

<table style="width:100%; font-size:14px; border-collapse:collapse;">
  <tr>
    <th style="width:20%; text-align:left;">패널</th>
    <th style="width:35%; text-align:left;">지표</th>
    <th style="width:25%; text-align:left;">설명</th>
    <th style="width:20%; text-align:left;">주목 기준</th>
  </tr>

  <tr>
    <td>MySQL Active Threads</td>
    <td><code>mysql_global_status_threads_running</code></td>
    <td>현재 실행 중인 쿼리 스레드 수</td>
    <td>급증 시 DB 병목 신호</td>
  </tr>

  <tr>
    <td>MySQL Query Rate</td>
    <td><code>mysql_global_status_queries</code></td>
    <td>초당 쿼리 수 (SELECT/INSERT/UPDATE)</td>
    <td>TPS 대비 쿼리 비율 확인</td>
  </tr>

  <tr>
    <td>HikariCP Connection Pool</td>
    <td><code>hikaricp_connections_active</code></td>
    <td>현재 사용 중인 커넥션 수</td>
    <td>max에 근접하면 대기 발생</td>
  </tr>

  <tr>
    <td></td>
    <td><code>hikaricp_connections_idle</code></td>
    <td>유휴 커넥션 수</td>
    <td>0에 가까우면 풀 부족</td>
  </tr>

  <tr>
    <td></td>
    <td><code>hikaricp_connections_pending</code></td>
    <td>커넥션 대기 중인 요청 수</td>
    <td><b>0 초과 시 풀 병목</b></td>
  </tr>

  <tr>
    <td>DB Connection Acquire Time</td>
    <td><code>hikaricp_connections_acquire_seconds</code></td>
    <td>커넥션 획득 대기 시간</td>
    <td>높을수록 pool size 부족</td>
  </tr>

  <tr>
    <td>MySQL InnoDB Row Lock Wait</td>
    <td><code>mysql_info_schema_innodb_metrics_lock_row_lock_waits_total</code></td>
    <td>Row Lock 평균 대기 시간</td>
    <td>높으면 트랜잭션 경합</td>
  </tr>

  <tr>
    <td>MySQL Buffer Pool</td>
    <td><code>mysql_global_status_innodb_buffer_pool_reads</code></td>
    <td>InnoDB 버퍼 풀 히트율</td>
    <td>히트율 낮으면 디스크 I/O 증가</td>
  </tr>

</table>

### HikariCP 상태 해석

```
Active   : 현재 쿼리 실행 중인 커넥션
Idle     : 대기 중인 커넥션 (재사용 가능)
Pending  : 커넥션을 기다리는 요청 (병목 지표)

Pending > 0 → pool size 증가 고려
Active ≈ max-pool-size → 커넥션 포화 상태
```

## 5. Redis - Streams & Memory
![Redis - Streams & Memory](https://github.com/user-attachments/assets/719e7cbb-affb-46b9-85a3-c9ad82b1d8c9)
| 패널 | 지표 | 설명 | 주목 기준 |
|------|------|------|-----------|
| Stream 백로그 (XLEN) | `redis_stream_length` | Stream에 쌓인 전체 메시지 수 | 부하 중 지속 증가 시 Consumer 처리 지연 |
| PEL & Consumer Lag | `redis_stream_group_messages_pending` | 읽었지만 ACK 안 된 메시지 수 (처리 중) | 지속 증가 시 처리 실패 의심 |
| | `redis_stream_group_lag` | 아직 읽지 않은 메시지 수 | 급증 시 Consumer 병목 |
| Redis Memory | `redis_memory_used_bytes` | Redis 메모리 사용량 | maxmemory 근접 시 eviction 위험 |
| Connected Clients | `redis_connected_clients` | Redis 연결 클라이언트 수 | 급증 시 커넥션 누수 의심 |
| Commands/s | `redis_commands_processed_total` | 초당 Redis 명령 처리 수 | TPS 대비 Redis 부하 확인 |

### PEL vs LAG 차이

| 항목 | 의미 | 정상 상태 |
|------|------|-----------|
| LAG | 아직 Consumer가 읽지 않은 메시지 | 부하 종료 후 0으로 수렴 |
| PEL | 읽었지만 ACK 하지 않은 메시지 | 처리 완료 후 0으로 수렴 |


## 부하테스트 시 확인 순서

```
1. TPS / Peak TPS     → 처리량 확인
2. P95 / P99          → 응답시간 안정성 확인
3. 에러율              → 장애 여부 확인
4. HikariCP Pending   → DB 커넥션 병목 여부
5. CPU Usage          → 서버 자원 한계 여부
6. Redis LAG          → Consumer 처리 지연 여부
7. GC Pause           → JVM 메모리 압박 여부
```