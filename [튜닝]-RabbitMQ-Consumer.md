## 1. 목적
 
비동기 발송 구조에서 RabbitMQ Consumer의 운영 기본값을 결정한다. Consumer 모드(single vs batch), concurrency, prefetch를 단계적으로 비교하고 최적 조합을 선정
 
## 2. 결론
 
**Batch Consumer + concurrency=6 + prefetch=10**
 
```yaml
notification.rabbitmq:
  batch-listener-enabled: true
  concurrency: 6
  max-concurrency: 6
  prefetch: 10
```
 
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
| Outbox | 100건 / 1,000ms |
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
| VU | 15 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 WORK·WAIT·DLQ purge + outbox·notification·notification_group truncate |
| 사전 검증 | queue-before=0, db-before=0 확인 |
 
---
 
## 4. 측정 결과
 
### 4.1 Consumer 모드 선택 — Single vs Batch
 
| 모드 | RPS | 평균 | p95 | p99 | Work Queue Max | Hikari Pending Max | App CPU Max | Com_select Delta |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Batch | 75.88/s | 152.33ms | 394.52ms | 772.16ms | 8,149 | 12 | 68.73% | 9,563 |
| Single | 77.19/s | 144.54ms | 419.29ms | 934.73ms | 8,359 | 37 | 72.95% | 10,053 |
 
Single Consumer는 평균 지연이 약간 낮았지만 tail latency(p99)가 더 나빴다. Batch Consumer는 Hikari Pending, DB read pressure(Com_select), App CPU 모두 더 안정적이었다. **Batch Consumer를 운영 기본값으로 채택**
 
### 4.2 Concurrency 비교
 
Batch Consumer 고정, prefetch=10 고정.
 
| Concurrency | p95 | Work Queue Max | 해석 |
|---:|---:|---:|---|
| 2 | 380ms | 8,175 | Baseline |
| 4 | 423ms | 7,925 | Backlog 소폭 감소 |
| 6 | 420ms | 6,662 | Backlog 감소 효과가 가장 뚜렷 |
 
p95는 거의 차이가 없었지만, concurrency를 올릴수록 backlog 감소 효과가 뚜렷했다. 2 → 6 증가는 의미 있었으나, 이 이상은 HTTP 응답 이득 없이 스레드 자원만 더 점유하므로 **concurrency=6을 채택**
 
### 4.3 Prefetch 비교
 
Batch Consumer 고정, concurrency=6 고정.
 
| Prefetch | 비교 결과 |
|---:|---|
| 5 | Consumer 유휴 시간 증가, backlog 처리 느림 |
| 10 | 처리량과 자원 사용의 균형점 |
| 20 | 이득 미미, 메시지 편중 위험 증가 |
 
**prefetch=10을 채택**
 
---
 
## 5. 최종 결정
 
| 항목 | 값 | 사유 |
|---|---|---|
| Consumer 모드 | Batch | Tail latency·DB pressure·CPU 안정성 우위 |
| Concurrency | 6 | Backlog 감소 효과가 가장 뚜렷한 지점 |
| Prefetch | 10 | 처리량과 자원 사용의 균형점 |
| Parallel Send | off | 기본 채택 불가, 별도 검증 필요 |
| Virtual Threads | off | 이점 불분명, 별도 검증 필요 |