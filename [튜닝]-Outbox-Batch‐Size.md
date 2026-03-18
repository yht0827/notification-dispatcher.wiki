## 1. 목적
 
Outbox 폴링의 `batch-size`와 `poll-interval`을 단계적으로 변경하며 API TPS·Tail Latency·WORK Queue Lag를 측정하고, 최적 운영값을 결정한다.
 
## 2. 결론
 
**기본값 `outbox.batch-size=100`, `outbox.poll-interval-millis=1000` 유지가 적절하다.**
 
- 예약 발송 단독 backlog 처리만 보면 `batch-size=200`, `poll-interval=200ms`가 가장 빨랐다.
- 그러나 이 값을 API 앱의 전역 기본값으로 올리면, fan-out 워크로드에서 API Latency와 후단 backlog가 동시에 악화되었다.
- 더 공격적인 값은 `OutboxPoller`를 별도 워커로 분리했을 때 다시 검토한다.
 
---
 
## 3. 테스트 환경
 
### 3.1 인프라
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, batch consumer |
 
### 3.2 애플리케이션 설정
 
| 항목 | 값 |
|---|---|
| Consumer | concurrency=6, prefetch=10 |
| Outbox | 100건 / 1,000ms (baseline) |
| Retry | 1회, 0ms |
| Circuit Breaker | failure-rate=30%, sliding-window=20, open=10s |
| Rate Limiter | 100,000 req |
 
### 3.3 Mock 설정
 
| 항목 | 값 |
|---|---|
| 응답 모드 | ALWAYS_SUCCESS |
| 지연 | fixed 100ms |
| 실패 / Rate Limit | off / off |
 
### 3.4 워크로드
 
| 항목 | 값 |
|---|---|
| VU | 50 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 WORK·WAIT·DLQ purge + outbox·notification·notification_group truncate |
| 사전 검증 | queue-before=0, db-before=0 확인 |
 
---
 
## 4. 측정 결과
 
### 4.1 1단계 — Batch Size 비교
 
`poll-interval=1000ms` 고정, `batch-size`만 변경.
 
| Batch Size | RPS | 평균 | p95 | Work Queue Max | Drain |
|---:|---:|---:|---:|---:|---:|
| 100 (baseline) | 80.13/s | 120.21ms | 346.22ms | 4,352 | 147.85s |
| 200 | 80.64/s | 115.30ms | 258.52ms | 4,504 | 23.92s |
| 500 | 79.85/s | 122.92ms | 346.52ms | 4,473 | 49.31s |
 
`batch-size=200`이 drain 시간과 p95 모두에서 가장 좋았다. 500은 오히려 baseline과 비슷하게 후퇴했다.
 
### 4.2 2단계 — Poll Interval 비교
 
`batch-size=200` 고정, `poll-interval`만 변경.
 
| Poll Interval | RPS | 평균 | p95 | Work Queue Max | Drain |
|---:|---:|---:|---:|---:|---:|
| 1,000ms | 82.19/s | 104.14ms | 287.37ms | 4,557 | 18.38s |
| 500ms | 82.50/s | 102.57ms | 260.34ms | 4,654 | 95.18s |
| 200ms | 80.67/s | 116.48ms | 351.68ms | 4,167 | 12.52s |
 
Poller 처리율만 보면 `200ms`가 drain 12.52s로 가장 빨랐다.
 
### 4.3 3단계 — Fan-out 검증
 
1·2단계의 승자(`200/200`)를 실전에 가까운 fan-out 워크로드(receivers=5, VU=50)에서 검증.
 
![outbox_fanout_rps_comparison](https://github.com/user-attachments/assets/7bd5b4b6-f60f-4da1-a894-c8b46fcc4432)

| 케이스 | RPS | 평균 | p95 | 실패율 | Work Queue Max | Work After Test |
|---|---:|---:|---:|---:|---:|---:|
| Baseline (100/1000) | 67.30/s | 238.61ms | 493.80ms | 0.00% | 18,468 | 2,544 |
| Winner (200/200) | 27.85/s | 1,272.94ms | 2,117.61ms | 0.00% | 18,864 | 9,023 |
 
---
 
## 5. 해석
 
### Batch Size
 
200이 단독 backlog 처리에서 가장 효과적이었다. 500은 한 번에 너무 많은 레코드를 읽으면서 트랜잭션 시간이 늘어난 것으로 보인다.
 
### Poll Interval
 
200ms가 drain은 가장 빨랐지만, 폴링 빈도가 높아지면 DB 커넥션 점유 시간이 늘어 다른 트랜잭션과 경합할 여지가 생긴다.
 
### Fan-out 검증 결과
 
`200/200` 설정은 fan-out 요청이 섞이자 RPS가 67 → 27로 급락하고, 평균 지연이 5배 이상 악화되었다. Aggressive poller가 DB 커넥션과 CPU를 과도하게 점유하면서 API 요청 처리 능력을 잠식한 결과다.
 
---
 
## 6. 최종 결정
 
| 항목 | 값 | 사유 |
|---|---|---|
| `outbox.batch-size` | 100 | fan-out 혼합 부하에서 안정적 |
| `outbox.poll-interval-millis` | 1,000 | API 앱 전역 기본값으로 안전 |
 
Aggressive 설정(200/200)은 OutboxPoller를 별도 워커 프로세스로 분리한 뒤 재검토한다.
 