## 1. 목적
 
모든 후속 실험의 기준선(Baseline)을 확보하기 위한 테스트다.
Mock은 성공 시나리오(고정 100ms 지연, 실패 없음)로 고정하고, VU만 단계적으로 올려 시스템의 포화 지점을 식별한다.
 
---

## 2. 결론
VU=50을 실전 워크로드, VU=10을 비교 기준으로 사용한다.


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
| 실패 | off |
| Rate Limit | off |
 
### 3.4 워크로드
 
| 항목 | 값 |
|---|---|
| Receivers | 1 |
| VU | 50 (기본) |
| Duration | 60s |
| Sleep | 0.5s |
 
---
 
## 4. 측정 원칙
 
1. 한 번에 하나의 변수만 변경한다.
2. 각 실행 전 `WORK / WAIT / DLQ` 큐 purge와 DB 정리를 수행한다.
3. 공통 지표: RPS, p95 / p99 / p99.9, 실패율, Work Queue Max, Hikari Pending Max
4. High-VU(stress) 결과는 Baseline과 분리하여 해석한다.
 
---
 
## 5. Baseline 결과
 
![baseline_p95_by_vu](https://github.com/user-attachments/assets/db6e6fc1-8a67-48fa-8d1f-a9df1f9a86b0)

| VU | RPS | 평균 | p95 | p99.9 | Work Queue Max | Hikari Pending Max | 해석 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | 18.05/s | 50.27ms | 120.33ms | 527.77ms | 1,706 | 0 | Tuning baseline |
| 30 | 49.05/s | 108.45ms | 313.23ms | 1,008.56ms | 5,339 | 0 | 안정 운영 범위 |
| 50 | 77.45/s | 140.37ms | 368.27ms | 1,281.31ms | 8,269 | 6 | 피크 허용 범위 |
| 60 | 84.36/s | 203.83ms | 503.67ms | 1,293.92ms | 9,152 | 24 | p95 기준 초과 |
 

### 해석
 
- **VU=10** — 시스템에 거의 부하가 없는 상태. 후속 설정 비교용 baseline으로 가장 적절하다.
- **VU=30** — Steady-state 운영 구간. 모든 지표가 안정적이며 Hikari Pending이 0으로 DB 커넥션 여유가 충분하다.
- **VU=50** — 피크 허용 범위로 사용할 수 있으나, Hikari Pending이 발생하기 시작하며 후단 pressure가 뚜렷해진다.
- **VU=60** — p95가 500ms를 초과하여 운영 기준 상한을 넘긴다. Baseline보다는 상한 확인용 구간이다.
 
---
 
## 6. High-VU Stress 참고값
 
| VU | p95 | 실패율 | Work Queue Max | Hikari Pending Max | 해석 |
|---:|---:|---:|---:|---:|---|
| 80 | 414.03ms | 0.75% | 7,065 | 8 | High-load |
| 120 | 712.29ms | 0.99% | 8,277 | 42 | 첫 변곡점 |
| 180 | 1,535.80ms | 1.35% | 8,722 | 98 | Degradation |
| 240 | 2,783.04ms | 3.17% | 5,233 | 131 | Collapse 성격 |
| 300 | 2,270.77ms | 4.40% | 6,611 | 120 | 운영 불가 |
 
### 해석
 
- **VU=120** 부근에서 p95와 실패율이 함께 상승하는 첫 변곡점이 나타난다.
- **VU=180** 이후 p95가 1초를 넘기며 본격적인 성능 저하(degradation) 구간에 진입한다.
- **VU=240~300** 에서는 실패율 3% 이상, Hikari Pending 100+로 시스템이 사실상 과부하 상태다.
 
---
 
## 7. 최종 기준
 
이후 튜닝 문서에서 사용할 VU 기준은 다음과 같다.
 
| 용도 | VU | 비고 |
|---|---:|---|
| Baseline 비교값 | 10 | 최소 부하, 설정 변경 효과 측정용 |
| Tuning 워크로드 | 50 | 피크 수준의 실전 부하 |
| Upper Bound 확인 | 60 | p95 기준 초과 여부 판별 |
| High-VU Stress | 80+ | 포화·붕괴 지점 식별용 |
 