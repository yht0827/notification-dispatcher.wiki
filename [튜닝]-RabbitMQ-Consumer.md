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
 
### 1.1 인프라

| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, single consumer |

### 1.2 애플리케이션 설정

| 항목 | 값 |
|---|---|
| Consumer | `concurrency=4`, `prefetch=10` |
| Hikari | `maximum-pool-size=30` |
| Retry | `1회, 0ms` |
| Circuit Breaker | `failure-rate=50%, sliding-window=20, open=10s` |
| Rate Limiter | `60 req/s` |
| Feign Timeout | `connect=1000ms`, `read=5000ms` |

### 1.3 Mock 설정

| 항목 | 값 |
|---|---|
| 응답 모드 | ALWAYS_SUCCESS |
| 지연 | fixed 100ms |
| 실패 / Rate Limit | off / off |

### 1.4 워크로드

| 항목 | 값 |
|---|---|
| VU | 50 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 WORK·WAIT·DLQ purge + outbox·notification·notification_group truncate |

---
 
## 2. 파라미터 정의
<img width="760" height="298" alt="image" src="https://github.com/user-attachments/assets/2baa1f3c-cf16-408e-9197-640eaa2d1df9" />


| 파라미터 | 의미 |
|---|---|
| `concurrency` | 동시에 메시지를 소비하는 consumer thread 수. 높을수록 병렬 처리량이 늘지만 HikariCP pool 경쟁도 커진다. |
| `prefetch` | broker가 consumer 하나에 미리 밀어주는 미확인 메시지 최대 수. 높을수록 round-trip이 줄지만 consumer당 DB connection 점유 시간이 늘어난다. |
 
> **제약 조건:** Consumer와 Outbox Poller가 HikariCP pool을 공유한다. concurrency를 올리면 Outbox polling과 DB 커넥션을 두고 경쟁한다.
 
---
 
## 3. Concurrency 튜닝
 
`prefetch=10` 고정. `Com_select delta`와 `Hikari Pending`으로 DB 압력을 같이 관찰했다.
 
| CC | RPS | avg (ms) | p95 (ms) | p99 (ms) | Queue max | Hikari Pending | App CPU | DB CPU | Com_select delta |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 78.03 | 136.36 | 362.50 | 1,288.93 | 5,286 | **0** | 52.19% | 24.28% | 14,912 |
| **4** | **77.29** | **141.81** | **349.13** | **1,082.17** | **5,064** | **0** | **57.62%** | **30.44%** | **15,649** |
| 6 | 75.99 | 153.79 | 360.65 | 1,047.85 | 5,154 | **27** | 53.22% | 29.81% | 15,451 |
 
### 분석
 
- **2 → 4:** 큐 적체가 줄고(-222) p95(362→349), p99(1289→1082) 모두 개선. Hikari Pending 0 유지.
- **4 → 6:** 큐 적체 이득이 미미(-90). Hikari Pending **27** 발생 — HikariCP pool 경쟁 시작 신호.
- **→ `concurrency=4` 선택.** Hikari 포화 없이 p95/p99가 가장 안정적.
 
---
 
## 4. Prefetch 튜닝
 
`concurrency=6` 고정. prefetch를 올려도 처리량은 거의 그대로인데 Hikari Pending과 CPU만 따라온다.
 
| PF | RPS | avg (ms) | p95 (ms) | p99 (ms) | Queue max | Hikari Pending | App CPU |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | 75.74 | 155.51 | 380.44 | 1,144.40 | 5,339 | **0** | 51.83% |
| **10** | **74.82** | **163.61** | **388.36** | **1,164.26** | **5,333** | **12** | **54.98%** |
| 20 | 74.59 | 166.52 | 366.43 | 1,155.86 | 5,148 | **33** | 58.02% |
 
### 분석
 
- **10 → 20:** Hikari Pending +21, CPU +6% 증가. 처리량(RPS) 차이는 0.23/s로 무의미.
- prefetch를 올리면 consumer 하나가 메시지를 더 많이 붙잡아 DB connection 점유 시간이 늘어난다.
- **→ `prefetch=10` 선택.** 적정 처리량과 자원 사용의 균형점.
 
---
 
## 5. 최종 결정
 
| 항목 | 값 | 사유 |
|---|---|---|
| **Concurrency** | **4** | Hikari Pending 없이 큐 적체 유지. `6`은 포화 신호. |
| **Prefetch** | **10** | `20`은 Pending만 늘고 처리량은 거의 안 바뀜. |
 