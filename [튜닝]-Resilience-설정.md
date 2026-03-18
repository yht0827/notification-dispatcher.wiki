
## 1. 목적
 
RateLimiter, Retry, Circuit Breaker, Feign Timeout의 운영 기본값을 결정한다. 각 항목을 독립적으로 비교하되, 앞 단계에서 채택한 값을 다음 단계에 고정하는 순차 방식으로 진행한다.
 
## 2. 결론

| 항목 | 채택값 |
|---|---|
| RateLimiter | 60 req/s |
| Retry | max-attempts=1, wait=0ms |
| Circuit Breaker | failure-rate=50%, sliding-window=20, open=10s |
| Feign Timeout | connect=1,000ms, read=5,000ms |

최종 채택 기준:

- `RateLimiter`
  - `RL-60`, `RL-120` 모두 단독 재실행은 성공했지만,
  - 뒤 단계(`Retry`, `Circuit Breaker`, `Feign Timeout`) 검증은 `RL=60` 기준으로 이어서 완료했다.
  - 따라서 현재 문서/설정의 최종 채택값은 보수적으로 `60 req/s`로 둔다.
- `Retry`
  - HTTP `201` 수락률이 아니라 최종 `SENT`, `wait`, `sending` 잔량 기준으로 판단한다.
- `Circuit Breaker`
  - HTTP 수치보다 최종 `SENT`와 `wait/sending` 잔량을 더 우선해서 본다.
- `Feign Timeout`
  - HTTP 응답시간만이 아니라 최종 완료 수와 후단 적체를 함께 본다.
 
기준 프로파일: single consumer, concurrency=6, prefetch=10, HikariCP=30
 
---
 
## 3. 테스트 환경
 
### 3.1 인프라
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, single consumer |
 
### 3.2 공통 테스트 조건
 
| 항목 | 값 |
|---|---|
| VU | 15 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 queue purge + DB truncate |
 
개별 단계의 Mock 조건과 워크로드는 각 섹션에 명시한다.
 
### 3.3 후보 명명 규칙
 
| 접두사 | 의미 | 예시 |
|---|---|---|
| `RL-{n}` | RateLimiter limit-for-period | RL-60 = 60 req/s |
| `R-{n}` | Retry max-attempts | R-1 = 1회, R-3L = 3회+backoff |
| `CB-{n}` | Circuit Breaker failure-rate-threshold | CB-30 = 30% |
| `F-{c}/{r}` | Feign connect/read timeout (초) | F-1/5 = connect 1s, read 5s |
 
### 3.4 비동기 구조에서의 측정 유의점
 
현재 async 구조에서는 API 요청 수락과 외부 발송이 분리되어 있어, HTTP 실패율만으로는 후보 간 차이가 드러나지 않는다(모두 201 응답). 따라서 HTTP 지표와 함께 최종 SENT 수와 queue 잔량(work / wait / sending)을 핵심 비교 지표로 사용한다.
 
---
 
## 4. 측정 결과
 
### 4.1 RateLimiter
 
**조건:** 10k fixed workload, receivers=1, VU=50
 
**Mock:** fixed 100ms, 실패 off, rate limit off
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | 결론 |
|---|---:|---:|---:|---:|---:|---|
| RL-60 | 0.00% | 529.70ms | 932.53ms | 94.06/s | 10,000 | 후보 유지 |
| RL-120 | 0.00% | 518.72ms | 941.07ms | 96.15/s | 10,000 | 후보 유지 |
 
Single-consumer 기준에서는 RL-60과 RL-120 모두 전량 발송에 성공했다. 이 단계에서는 탈락 없이 다음 단계(Retry) 결과까지 포함해서 최종값을 확정한다.
 
### 4.2 Retry
 
**조건:** 2,000 notifications, RL=60
 
**Mock:** fixed 100ms, 5xx 10%, rate limit off
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---:|---|---|
| R-1 (1회, 0ms) | 0.00% | 197.05ms | 303.97ms | 75.92/s | 1,393 | 415 / 585 / 607 | **채택** |
| R-2 (2회, 200ms) | 0.00% | 209.24ms | 322.29ms | 71.38/s | 1,252 | 1,713 / 3 / 748 | 탈락 |
| R-3 (3회, 200ms) | 0.00% | 203.84ms | 324.80ms | 73.29/s | 1,095 | 2,214 / 0 / 905 | 탈락 |
| R-3L (3회, 500ms) | 0.00% | 193.39ms | 308.83ms | 77.27/s | 839 | 1,085 / 838 / 1,161 | 탈락 |
 
HTTP 실패율은 모두 0%로 동일하지만, 최종 SENT와 queue 잔량에서 차이가 명확하다. 재시도 횟수를 늘릴수록 완료 비율이 오히려 낮아졌다. R-1이 가장 높은 최종 성공 수를 보였고, wait/sending 잔량도 가장 안정적이었다. R-1(1회, 즉시)을 채택한다.
 
### 4.3 Circuit Breaker
 
**조건:** 2,000 notifications, RL=60, Retry=1
 
**Mock:** fixed 100ms, 5xx 50%, rate limit off
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---:|---|---|
| CB-30 (30%/20/10s) | 0.00% | 202.50ms | 322.90ms | 73.84/s | 73 | 0 / 3,860 / 1,927 | 탈락 |
| CB-50 (50%/20/10s) | 0.00% | 207.20ms | 336.92ms | 72.22/s | 128 | 0 / 3,747 / 1,872 | **채택** |
| CB-50W (50%/50/10s) | 0.00% | 199.46ms | 322.47ms | 74.93/s | 114 | 0 / 3,790 / 1,886 | 보류 |
| CB-50L (50%/20/30s) | 0.00% | 211.03ms | 335.35ms | 70.85/s | 69 | 0 / 3,863 / 1,931 | 탈락 |
 
CB-30은 서킷이 너무 빨리 열려 재시도 기회 자체를 차단하면서 최종 SENT가 73건으로 가장 낮았다. CB-50이 128건으로 가장 많은 완료 수를 기록했다. CB-50W는 HTTP 지표가 약간 좋았지만 완료 수가 더 적고 설정이 덜 보수적이다. CB-50(50%/20/10s)을 채택한다.
 
### 4.4 Feign Timeout
 
**조건:** 500 notifications, RL=60, Retry=1, CB-50
 
**Mock:** fixed 3,500ms success-only, 실패 off, rate limit off
 
| 후보 | 실패율 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---:|---|---|
| F-1/3 (connect 1s, read 3s) | 0.00% | 235.26ms | 344.79ms | 63.08/s | 0 | 3 / 999 / 500 | 탈락 |
| F-1/5 (connect 1s, read 5s) | 0.00% | 239.46ms | 372.75ms | 62.10/s | 54 | 943 / 0 / 2 | **채택** |
| F-1/8 (connect 1s, read 8s) | 0.00% | 217.16ms | 308.95ms | 68.38/s | 54 | 935 / 0 / 2 | 보류 |
 
F-1/3은 read timeout(3s)이 mock 지연(3.5s)보다 짧아 전건 타임아웃, 최종 SENT 0건이다. F-1/5와 F-1/8은 동일한 완료 수를 보였으나, F-1/8은 느린 외부 호출을 더 오래 붙잡아 지연 전파 위험이 있다. F-1/5를 채택한다.
 
---
 
## 5. 최종 설정
 
```yaml
# RateLimiter
resilience4j.ratelimiter.instances.default.limit-for-period: 60
 
# Retry
resilience4j.retry.instances.default.max-attempts: 1
resilience4j.retry.instances.default.wait-duration: 0ms
 
# Circuit Breaker
resilience4j.circuitbreaker.instances.default.failure-rate-threshold: 50
resilience4j.circuitbreaker.instances.default.sliding-window-size: 20
resilience4j.circuitbreaker.instances.default.wait-duration-in-open-state: 10s
 
# Feign Timeout
feign.client.config.default.connect-timeout: 1000
feign.client.config.default.read-timeout: 5000
```
