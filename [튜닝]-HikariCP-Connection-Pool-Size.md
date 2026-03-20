# HikariCP Connection Pool Size

## 1. 목적
 
HikariCP `maximum-pool-size`를 10 → 20 → 30 → 50 → 80으로 변경하며 처리량·지연·DB 부하를 측정하고, 최적 운영값(Knee Point)을 결정한다.
 
## 2. 결론
 
**`maximum-pool-size=30` 유지가 적절하다.**
 
- 10 → 20 → 30 구간에서 지연과 Pending이 뚜렷하게 개선된다.
- 30 이후는 RPS·지연 모두 횡보하며, 풀 자체가 더 이상 병목이 아니다.
 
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
| Consumer | concurrency=4, prefetch=10 |
| Outbox | 200건 / 500ms |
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
| Receivers | 1 |
| VU | 50 |
| Duration | 60s |
| Sleep | 0.5s |
 
---

## 4. 파라미터

| 파라미터 | 의미 |
|---|---|
| `maximum-pool-size` | HikariCP가 동시에 맺을 수 있는 DB connection 최대 수. 요청이 이 수를 초과하면 connection을 얻을 때까지 대기(Pending)한다. 너무 작으면 대기가 쌓이고, 너무 크면 DB 서버 thread 자원을 과도하게 점유한다. |

---

## 5. 측정 결과
<img width="700" height="550" alt="image" src="https://github.com/user-attachments/assets/41cf8a4e-2564-4fe1-a3a2-e5e6862a44b6" />

| Pool Size | RPS | 평균 | p95 | p99 | p99.9 | 실패율 | Pending Max | Threads Connected Max | Work Queue Max |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 82.52/s | 101.22ms | 271.35ms | 723.71ms | 998.53ms | 0.00% | 16 | 11 | 3,955 |
| 20 | 89.46/s | 55.37ms | 152.22ms | 258.87ms | 362.94ms | 0.00% | 3 | 22 | 4,224 |
| 30 | 93.22/s | 33.11ms | 84.03ms | 155.09ms | 217.79ms | 0.00% | 3 | 22 | 4,416 |
| 50 | 92.88/s | 33.10ms | 89.17ms | 170.70ms | 226.81ms | 0.00% | 1 | 21 | 4,534 |
| 80 | 93.58/s | 31.21ms | 74.59ms | 139.98ms | 183.13ms | 0.00% | 0 | 22 | 4,456 |
 
---
 
## 6. 구간별 해석

### 10 → 20: 가장 큰 개선 구간

<img width="600" height="300" alt="스크린샷 2026-03-17 11 53 29" src="https://github.com/user-attachments/assets/90e00111-3208-4766-b610-6face7cb0d3a" /> 
<img width="600" height="300" alt="스크린샷 2026-03-17 11 54 13" src="https://github.com/user-attachments/assets/ae932d00-3a9c-4cc6-bd50-f2d4df708d74" />

RPS가 82 → 89로 상승하고, Pending이 16 → 3으로 급감했다. Pool=10에서는 커넥션 부족으로 대기가 빈번하게 발생하고 있었다.
 
### 20 → 30: Tail Latency 안정화
 
<img width="600" height="150" alt="스크린샷 2026-03-17 12 07 17" src="https://github.com/user-attachments/assets/477845ea-5f49-43ca-85b3-630f15eac114" />
<img width="600" height="150" alt="스크린샷 2026-03-17 12 07 26" src="https://github.com/user-attachments/assets/2c466f40-30b6-4cd3-8f48-82362565cdef" />

p95가 152ms → 84ms, p99가 258ms → 155ms로 한 단계 더 낮아진다.
 
### 30 → 50: 횡보
 
RPS, 평균, p95 모두 유의미한 차이가 없다. Pending도 3 → 1로 미미한 변화다.
 
### 50 → 80: 과도 확장
수치상 가장 좋지만 이득이 극히 작다. `threads_connected`도 거의 늘지 않아, 이 워크로드에서는 풀 자체가 이미 병목이 아니다.
 
---
 
## 7. 결론
 
Knee Point는 **Pool Size=30**이다. 이 지점까지 지연과 Pending이 뚜렷하게 개선되며, 이후 구간은 추가 이득 없이 DB 커넥션 자원만 더 점유한다. 현재 운영 기본값 `maximum-pool-size=30`을 유지한다.