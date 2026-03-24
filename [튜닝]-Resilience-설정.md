# Resilience 설정 튜닝
 
> **채택값**
>
> ```yaml
> resilience4j.ratelimiter.instances.default.limit-for-period: 120
> resilience4j.retry.instances.default.max-attempts: 1
> resilience4j.retry.instances.default.wait-duration: 0ms
> resilience4j.circuitbreaker.instances.default.failure-rate-threshold: 50
> resilience4j.circuitbreaker.instances.default.sliding-window-size: 20
> resilience4j.circuitbreaker.instances.default.wait-duration-in-open-state: 10s
> feign.client.config.default.connect-timeout: 1000
> feign.client.config.default.read-timeout: 5000
> ```
 
async 구조에서는 API 수락(201)과 외부 발송이 분리되어 있어, HTTP 실패율이 아닌 **최종 SENT 수와 큐 잔량**으로 후보를 평가했다.
 
---
 
## 1. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 기준 프로파일 | concurrency=4, prefetch=10, HikariCP=30 |
| VU / Duration | 50 / Warm-up 20s + Measurement 60s |
| Mock | ALWAYS_SUCCESS 또는 5xx 비율 지정, fixed 100ms |
 
---
 
## 2. RateLimiter
 
`limit-for-period` — 1초에 허용하는 최대 요청 수. 초과 시 `RequestNotPermitted`.
 
| 후보 | RPS | avg | p95 | 큐 잔량 (work) | 결론 |
|---:|---:|---:|---:|---:|---|
| **RL-60** | 52.25 | 85ms | 191ms | 4,939 | 큐 적체 큼 |
| **RL-120 ★** | 53.94 | 77ms | 167ms | 1,662 | HTTP + 큐 잔량 모두 개선 |
 
→ **120 req/s 채택.** 큐 잔량이 1/3로 줄면서 지연도 개선.
 
---
 
## 3. Retry
 
`max-attempts` — 최초 포함 총 시도 횟수. mock 5xx 10%.
 
| 후보 | RPS | avg | SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---|---|
| **R-1 (1회, 0ms)** | 75.92 | 197ms | **1,393** | 415 / 585 / 607 | 완료 수 최다 |
| R-2 (2회, 200ms) | 71.38 | 209ms | 1,252 | 1,713 / 3 / 748 | 재시도가 슬롯 잠식 |
| R-3 (3회, 200ms) | 73.29 | 204ms | 1,095 | 2,214 / 0 / 905 | SENT 더 감소 |
| R-3L (3회, 500ms) | 77.27 | 193ms | 839 | 1,085 / 838 / 1,161 | 완료 수 최저 |
 
→ **retry=1(재시도 없음) 채택.** retry를 늘릴수록 재처리 메시지가 consumer 슬롯을 잠식해 SENT가 오히려 줄어든다.
 
---
 
## 4. Circuit Breaker
 
`failure-rate-threshold` — 실패율이 이 값을 넘으면 OPEN 전환. mock 5xx 50%.
 
| 후보 | RPS | avg | SENT | 결론 |
|---|---:|---:|---:|---|
| CB-30 (30%/20/10s) | 73.84 | 203ms | 73 | 너무 일찍 OPEN, 처리 기회 차단 |
| **CB-50 (50%/20/10s)** | 72.22 | 207ms | **128** | 적절한 차단 시점, SENT 최다 |
| CB-50W (50%/50/10s) | 74.93 | 199ms | 114 | 차단 반응 느림 |
| CB-50L (50%/20/30s) | 70.85 | 211ms | 69 | OPEN 유지가 너무 길어 회복 지연 |
 
→ **failure-rate=50%, window=20, open=10s 채택.** CB-30은 과차단, CB-50L은 회복이 느림.
 
---
 
## 5. Feign Timeout
 
`read-timeout` — 응답 대기 시간. 길수록 thread/connection 점유 증가. mock fixed 3,500ms.
 
| 후보 | RPS | avg | SENT | 결론 |
|---|---:|---:|---:|---|
| F-1/3 (read 3s) | 63.08 | 235ms | **0** | mock 3.5s > timeout 3s → 전건 타임아웃 |
| **F-1/5 (read 5s)** | 62.10 | 239ms | **54** | 처리 가능, 점유 시간 적절 |
| F-1/8 (read 8s) | 68.38 | 217ms | 54 | SENT 동일, 점유 시간만 3s 더 김 |
 
→ **connect=1s, read=5s 채택.** F-1/8과 SENT가 같으므로 점유 시간이 짧은 쪽 선택.