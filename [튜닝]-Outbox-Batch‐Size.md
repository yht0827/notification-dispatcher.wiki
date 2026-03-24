# Outbox Batch Size 튜닝
 
> **결론: `batch-size=200`, `poll-interval=500ms`**
>
> ```yaml
> outbox:
>   batch-size: 200
>   poll-interval-millis: 500
> ```
>
> 단건/다중 수신 모두에서 baseline(100/1000)보다 나았다. 안정성 우선이면 100/1000도 가능.
 
---
 
## 1. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 기준 프로파일 | concurrency=4, prefetch=10, HikariCP=30 |
| Resilience | Retry=1회/0ms, CB=50%/20/10s, RateLimiter=60req/s |
| Feign Timeout | connect=1000ms, read=5000ms |
| Mock | ALWAYS_SUCCESS, fixed 100ms |
| VU / Duration | 50 / Warm-up 20s + Measurement 60s |
| 초기화 | 매 실행 전 queue purge + DB truncate |
 
---
 
## 2. 파라미터
 
<img width="747" height="273" alt="image" src="https://github.com/user-attachments/assets/9743cad8-a16a-474d-b300-57482f863f0a" />
 
`batch-size` — 한 번 폴링에서 읽는 PENDING row 수. 크면 처리량이 늘지만 DB connection을 오래 점유한다.
 
`poll-interval` — 폴링 주기(ms). 짧으면 큐 적체를 빨리 줄이지만 API 트랜잭션과 DB connection을 두고 자주 경쟁한다.
 
---
 
## 3. Batch size 비교
 
`poll-interval=1000ms` 고정, `receivers=1`, `VU=50`.
 
| Batch | RPS | avg | p95 | p99 | 해석 |
|---:|---:|---:|---:|---:|---|
| 100 | 77.05 | 145ms | 342ms | 1,149ms | baseline |
| **200** | **77.43** | **141ms** | **311ms** | 1,624ms | avg/p95 최적 |
| 500 | 77.36 | 142ms | 356ms | 1,167ms | 과다 읽기, p95 다시 상승 |
 
→ **batch=200 채택.** 500은 한 트랜잭션에서 너무 많이 읽어 DB conn 점유 시간이 늘고 p95가 되돌아감.
 
---
 
## 4. Poll interval 비교
 
`batch-size=200` 고정, `receivers=1`, `VU=50`.
 
| Interval | RPS | avg | p95 | p99 | 해석 |
|---:|---:|---:|---:|---:|---|
| 1000ms | 76.85 | 146ms | 349ms | 1,185ms | 보수적, 큐 적체 느림 |
| **500ms** | **78.74** | **131ms** | **327ms** | 1,270ms | RPS/avg 최적 |
| 200ms | 77.65 | 140ms | 310ms | 1,187ms | p95 약간 낫지만 RPS/avg 밀림 |
 
→ **interval=500ms 채택.** 200ms는 초당 5회 DB를 치면서 API와 커넥션 경쟁이 심해져 오히려 RPS가 낮음.
 
---
 
## 5. 다중 수신 검증
 
`receivers=5`, `VU=50`. baseline `100/1000` vs winner `200/500`.
 
| 케이스 | RPS | avg | p95 | p99 |
|---|---:|---:|---:|---:|
| Baseline (100/1000) | 71.75 | 192ms | 450ms | 1,316ms |
| **Winner (200/500)** | **72.84** | **180ms** | **402ms** | 1,317ms |
 
→ 수신자가 늘어도 200/500이 avg -12ms, p95 -48ms로 우위. API path 잠식 없이 처리량 유지 확인.