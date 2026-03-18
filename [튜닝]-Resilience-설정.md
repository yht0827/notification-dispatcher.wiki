
## 1. 목적
 
RateLimiter, Retry, Circuit Breaker, Feign Timeout의 운영 기본값을 결정한다. 각 항목을 독립적으로 비교하되, 앞 단계에서 채택한 값을 다음 단계에 고정하는 순차 방식으로 진행한다.
 
## 2. 결론
 
| 항목 | 채택값 |
|---|---|
| RateLimiter | 60 req/s |
| Retry | max-attempts=1, wait=0ms |
| Circuit Breaker | failure-rate=30%, sliding-window=20, open=10s |
| Feign Timeout | connect=1,000ms, read=5,000ms |
 
기준 프로파일: batch consumer, concurrency=6, prefetch=10, HikariCP=30
 
---
 
## 3. 테스트 환경
 
### 3.1 인프라
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, batch consumer |
 
### 3.2 공통 테스트 조건
 
| 항목 | 값 |
|---|---|
| VU | 15 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 queue purge + DB truncate |
 
개별 단계의 Mock 조건과 워크로드는 각 섹션에 명시한다.
 
---
 
## 4. 측정 결과
 
### 4.1 RateLimiter
 
조건:

- `10k fixed workload`
- `receivers=1`
- `fixed 100ms`
- `VUS=50`

Mock:

- `mode=ALWAYS_DELAY`
- `latency.min-ms=100`, `latency.max-ms=100`
- `failure.enabled=false`
- `rate-limit.enabled=false`
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | 결론 |
|---|---:|---:|---:|---:|---:|---|
| RL-60 | 0.00% | 841.02ms | 1,372.52ms | 59.25/s | 10,000 | **채택** |
| RL-120 | 81.39% | 62.62ms | 401.17ms | 608.50/s | 1,861 | 탈락 |
| RL-240 | 96.19% | 53.20ms | 0ms | 298.06/s | 381 | 탈락 |
 
RL-60만 전량 발송에 성공했다. RL-120 이상은 Mock이 아닌 시스템 내부에서 rate limit에 걸려 대량 실패가 발생했다. **RL-60을 채택**
 
### 4.2 Retry
 
조건:

- `2,000 notifications`
- `fixed 100ms`
- `5xx 10%`
- `RateLimiter=60`

Mock:

- `mode=ALWAYS_DELAY`
- `latency.min-ms=100`, `latency.max-ms=100`
- `failure.enabled=true`
- `failure.mode=5xx`
- `failure.rate=10%`
- `rate-limit.enabled=false`
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | 결론 |
|---|---:|---:|---:|---:|---:|---|
| R-1 (1회, 0ms) | 0.00% | 1,012.70ms | 1,584.85ms | 48.91/s | 2,000 | **채택** |
| R-2 (2회) | 66.80% | 259.54ms | 1,058.96ms | 170.20/s | 664 | 탈락 |
| R-3 (3회) | 79.50% | 281.30ms | 1,791.10ms | 157.53/s | 410 | 탈락 |
| R-3L (3회+backoff) | 81.00% | 270.47ms | 1,764.01ms | 161.66/s | 380 | 탈락 |
 
재시도 횟수를 늘릴수록 실패율이 급등했다. 재시도가 RateLimiter 예산을 소진하면서 신규 요청까지 밀어내는 구조다. **R-1(1회, 즉시)을 채택**
 
### 4.3 Circuit Breaker
 
조건:

- `2,000 notifications`
- `fixed 100ms`
- `5xx 50%`
- `RateLimiter=60`
- `Retry=1`

Mock:

- `mode=ALWAYS_DELAY`
- `latency.min-ms=100`, `latency.max-ms=100`
- `failure.enabled=true`
- `failure.mode=5xx`
- `failure.rate=50%`
- `rate-limit.enabled=false`
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 수락 건수 | 결론 |
|---|---:|---:|---:|---:|---:|---|
| CB-30 (30%/20/10s) | 0.00% | 962.65ms | 1,505.50ms | 51.49/s | 2,000 | **채택** |
| CB-50 (50%/20/10s) | 61.85% | 277.34ms | 944.95ms | 158.86/s | 763 | 탈락 |
| CB-50W (50%/wider) | 75.95% | 273.70ms | 1,309.13ms | 49.21/s | 481 | 탈락 |
| CB-50L (50%/longer) | 76.25% | 299.92ms | 1,472.11ms | 151.46/s | 475 | 탈락 |
 
failure-rate=50% 이상은 50%의 5xx 환경에서 서킷이 열리지 않아 실패가 전파되었다. failure-rate=30%는 빠르게 서킷을 열어 전량 수락에 성공했다. **CB-30을 채택**
 
### 4.4 Feign Timeout

조건:

- `500 notifications`
- `fixed 3500ms success-only`
- `RateLimiter=60`
- `Retry=1`
- `CB-30`

Mock:

- `mode=ALWAYS_DELAY`
- `latency.min-ms=3500`, `latency.max-ms=3500`
- `failure.enabled=false`
- `rate-limit.enabled=false`
 
| 후보 | 실패율 | 평균 | p95 | RPS | 결론 |
|---|---:|---:|---:|---:|---|
| F-1/3 (connect 1s, read 3s) | 0.00% | 760.76ms | 1,196.85ms | 64.01/s | read timeout이 mock 지연보다 짧아 불안정 |
| F-1/5 (connect 1s, read 5s) | 0.00% | 800.63ms | 1,155.89ms | 60.40/s | **채택** |
| F-1/8 (connect 1s, read 8s) | 0.00% | 1,141.83ms | 1,837.91ms | 42.76/s | read timeout이 너무 길어 지연 전파 |
 
F-1/5가 지연과 처리량의 균형점이다. F-1/3은 정상 응답도 끊을 위험이 있고, F-1/8은 느린 응답을 너무 오래 기다려 전체 처리량을 떨어뜨린다. **F-1/5를 채택**
 
---
 
## 5. 최종 설정
 
```yaml
# RateLimiter
resilience4j.ratelimiter.instances.default.limit-for-period: 60
 
# Retry
resilience4j.retry.instances.default.max-attempts: 1
resilience4j.retry.instances.default.wait-duration: 0ms
 
# Circuit Breaker
resilience4j.circuitbreaker.instances.default.failure-rate-threshold: 30
resilience4j.circuitbreaker.instances.default.sliding-window-size: 20
resilience4j.circuitbreaker.instances.default.wait-duration-in-open-state: 10s
 
# Feign Timeout
feign.client.config.default.connect-timeout: 1000
feign.client.config.default.read-timeout: 5000
```