# HikariCP Connection Pool Size 튜닝
 
> **결론: `maximum-pool-size=30` (Knee Point)**
>
> 10 → 20 → 30 구간에서 지연과 Pending이 뚜렷하게 개선된다. 30 이후는 RPS/지연 모두 횡보하며, 풀 자체가 더 이상 병목이 아니다.
 
---
 
## 1. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 기준 프로파일 | concurrency=4, prefetch=10, outbox=200/500ms |
| Mock | ALWAYS_SUCCESS, fixed 100ms |
| VU / Duration | 50 / 60s (Sleep 0.5s) |
 
`maximum-pool-size` — HikariCP가 동시에 맺을 수 있는 DB connection 최대 수. 초과 시 connection을 얻을 때까지 대기(Pending). 너무 작으면 대기가 쌓이고, 너무 크면 DB thread 자원을 과도하게 점유한다.
 
---
 
## 2. 측정 결과
 
<img width="700" height="550" alt="image" src="https://github.com/user-attachments/assets/41cf8a4e-2564-4fe1-a3a2-e5e6862a44b6" />
 
| Pool | RPS | avg | p95 | p99 | Pending max | Threads Connected | 구간 해석 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | 82.52 | 101ms | 271ms | 724ms | ⚠️ **16** | 11 | 커넥션 부족, 대기 빈번 |
| 20 | 89.46 | 55ms | 152ms | 259ms | 3 | 22 | 가장 큰 개선 구간 |
| **30** | **93.22** | **33ms** | **84ms** | **155ms** | **3** | **22** | **Knee Point — 지연 안정화** |
| 50 | 92.88 | 33ms | 89ms | 171ms | 1 | 21 | 횡보, 이득 없음 |
| 80 | 93.58 | 31ms | 75ms | 140ms | 0 | 22 | 과도 확장, DB 자원만 점유 |
 
---
 
## 3. 구간별 해석
 
**10 → 20 (가장 큰 개선):**
 
<img width="600" height="300" alt="스크린샷 2026-03-17 11 53 29" src="https://github.com/user-attachments/assets/90e00111-3208-4766-b610-6face7cb0d3a" />
<img width="600" height="300" alt="스크린샷 2026-03-17 11 54 13" src="https://github.com/user-attachments/assets/ae932d00-3a9c-4cc6-bd50-f2d4df708d74" />
 
RPS 82→89, Pending 16→3. Pool=10에서는 커넥션 부족으로 대기가 빈번했다.
 
**20 → 30 (지연 안정화):**
 
<img width="600" height="150" alt="스크린샷 2026-03-17 12 07 17" src="https://github.com/user-attachments/assets/477845ea-5f49-43ca-85b3-630f15eac114" />
<img width="600" height="150" alt="스크린샷 2026-03-17 12 07 26" src="https://github.com/user-attachments/assets/2c466f40-30b6-4cd3-8f48-82362565cdef" />
 
p95 152→84ms, p99 259→155ms로 절반 수준. Pending은 3으로 유지.
 
**30 → 50 (횡보):** RPS/avg/p95 모두 유의미한 차이 없음. Pending 3→1로 미미.
 
**50 → 80 (과도 확장):** 수치상 가장 좋지만 이득이 극히 작다. `threads_connected`가 22에서 멈춰 있어, 이 워크로드는 실제로 ~22개만 사용한다. 나머지는 유휴 커넥션으로 DB 메모리만 점유.
 
→ **Knee Point = 30.** 이후 구간은 추가 이득 없이 DB 커넥션 자원만 낭비한다.