# RabbitMQ Consumer 파라미터 튜닝
 
> **결론: `concurrency=4` + `prefetch=10`**
>
> ```yaml
> notification.rabbitmq:
>   concurrency: 4
>   max-concurrency: 4
>   prefetch: 10
> ```
 
---
 
## 1. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 기준 프로파일 | HikariCP=30, outbox=200/500ms |
| Resilience | Retry=1회/0ms, CB=50%/20/10s, RateLimiter=60req/s |
| Feign Timeout | connect=1000ms, read=5000ms |
| Mock | ALWAYS_SUCCESS, fixed 100ms |
| VU / Duration | 50 / Warm-up 20s + Measurement 60s |
| 초기화 | 매 실행 전 queue purge + DB truncate |
 
---
 
## 2. 파라미터
 
<img width="760" height="298" alt="image" src="https://github.com/user-attachments/assets/2baa1f3c-cf16-408e-9197-640eaa2d1df9" />
 
`concurrency` — 동시에 메시지를 소비하는 consumer thread 수. 높을수록 병렬 처리량이 늘지만 HikariCP pool 경쟁도 커진다.
 
`prefetch` — broker가 consumer 하나에 미리 밀어주는 미확인 메시지 최대 수. 높을수록 round-trip이 줄지만 consumer당 DB connection 점유 시간이 늘어난다.
 
> **제약 조건:** Consumer와 Outbox Poller가 HikariCP pool을 공유한다. concurrency를 올리면 Outbox polling과 DB 커넥션을 두고 경쟁한다.
 
---
 
## 3. Concurrency 비교
 
`prefetch=10` 고정. `Com_select delta`와 `Hikari Pending`으로 DB 압력을 같이 관찰.
 
| CC | RPS | avg | p95 | p99 | Queue max | Hikari Pending | App CPU | DB CPU | 해석 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 2 | 78.03 | 136ms | 363ms | 1,289ms | 5,286 | **0** | 52% | 24% | 큐 적체가 큼 |
| **4** | **77.29** | **142ms** | **349ms** | **1,082ms** | **5,064** | **0** | **58%** | **30%** | p95/p99 개선, Pending 0 |
| 6 | 75.99 | 154ms | 361ms | 1,048ms | 5,154 | **27** | 53% | 30% | Hikari 포화 시작 |
 
→ **concurrency=4 채택.** 2→4에서 큐 적체 줄고 p99 -200ms 개선. 6은 Pending 27 발생 — pool 경쟁 신호.
 
---
 
## 4. Prefetch 비교
 
`concurrency=6` 고정. prefetch를 올려도 처리량은 거의 그대로, Hikari Pending과 CPU만 증가.
 
| PF | RPS | avg | p95 | p99 | Queue max | Hikari Pending | App CPU | 해석 |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 5 | 75.74 | 156ms | 380ms | 1,144ms | 5,339 | **0** | 52% | DB 압력 낮지만 큐 적체 큼 |
| **10** | **74.82** | **164ms** | **388ms** | **1,164ms** | **5,333** | **12** | **55%** | 처리량과 자원의 균형 |
| 20 | 74.59 | 167ms | 366ms | 1,156ms | 5,148 | **33** | 58% | Pending +21, CPU +6%, 이득 없음 |
 
→ **prefetch=10 채택.** 10→20에서 RPS 차이 0.23/s로 무의미. Pending만 +21 증가.