
## 1. 개요

외부 채널 API에 너무 많은 호출을 한 번에 보내지 않도록 애플리케이션이 먼저 속도를 제어하는지 확인한다. 목표는 처리량을 무조건 올리는 것이 아니라, external 429를 줄이고 WAIT 적체와 tail latency를 함께 안정화하는 것이다.

## 2. 결론

최종 winner: `email-api limit-for-period = 30/s`. provider cap(50/s) 대비 60% 수준으로 보수적으로 잡아 external 429를 0건으로 억제하면서, TPS·p99 모두 안정적이다.

| 채널 | limit-for-period | limit-refresh-period | timeout-duration |
|---|---|---|---|
| email-api | 30/s | 1 s | 0 s |
| sms-api | 50/s | 1 s | 0 s |
| kakao-api | 30/s | 1 s | 0 s |

**선정 근거 (email-api 기준):**

| 항목 | 30/s | 50/s |
|---|---|---|
| TPS | 20.206 | 19.938 |
| p99 | 932 ms | 1,618 ms |
| external 429 | 0건 | 7건 |
| local blocked | 19,529 | 17,091 |
| WAIT after | 7,195 | 6,470 |

30/s는 local blocked가 더 많지만, external 429 = 0·p99 안정이라는 provider 보호 목적에 부합한다. 50/s는 local blocked·WAIT가 소폭 낮으나 external 429가 재발하고 p99 산포가 커진다.

## 3. 왜 필요한가

이 시스템은 요청 1건이 외부 호출 1건으로 끝나지 않는다. 예를 들어 알림 요청 1건에 수신자 100명이 들어오면 `notification_group` 1건, `notification` 100건, `outbox` 100건, 외부 채널 호출 최대 100회가 발생한다. API 요청 수가 적어도 실제 외부 호출량은 짧은 시간에 크게 몰릴 수 있다.

따라서 rate limit은 inbound 요청 제한이 아니라 `email / sms / kakao` 같은 **outbound 채널 호출량 제한**으로 보는 것이 맞다.

## 4. 현재 구조

호출 정책은 채널별 인스턴스로 분리된다 (`email-api`, `sms-api`, `kakao-api`). Mock 서버 엔드포인트는 하나로 합칠 수 있지만, resilience/rate-limit 정책은 채널별로 유지한다. 본 문서는 `email-api`를 대표 예시로 설명하며, 채널별 차이는 주로 rate-limit 값과 vendor cap에 있다.

## 5. 동작 흐름

1. Consumer가 외부 채널 호출을 시도한다.
2. channelType에 따라 `email-api`, `sms-api`, `kakao-api` rate limiter를 고른다.
3. Local limit를 넘으면 `RequestNotPermitted`로 차단한다 → **local blocked** 카운트.
4. Local limit는 통과했지만 provider cap을 넘기면 외부 `429`가 발생한다 → **external 429** 카운트.
5. 외부 `429`는 `MockApiRateLimitException`으로 분리된다.
6. `Retry-After` 헤더가 있으면 그 값을 우선 사용해 WAIT 재처리 delay를 정한다.
7. 재시도 한도 초과 시 DLQ로 보낸다.

## 6. 테스트 환경 및 조건

### 6.1 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 15.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 (k6 + app + mock + MySQL + Redis + RabbitMQ + Prometheus + Grafana) |

> **용어:** VU = Virtual User (k6 부하 생성 단위). VU15 = 동시 사용자 15명 시뮬레이션.

### 6.2 Baseline 조건

| 파라미터 | 값 |
|---|---|
| VU | 15 |
| read-timeout | 5,000 ms |
| Retry | max-attempts=2, wait=200 ms |
| Circuit Breaker | failure-threshold=30 |
| RabbitMQ | batch=true, c=2, p=5 |
| Mock 시나리오 | ALWAYS_SUCCESS + provider-side rate limit만 활성화 |
| Provider cap | email 50 req/s |
| Retry-After | 1 s |

### 6.3 판단 기준

| 지표 | 좋은 방향 | 비고 |
|---|---|---|
| external 429 | 0건에 가까울수록 | provider에 실제로 거절당한 횟수 |
| local blocked | 적정 수준 | 너무 적으면 provider cap 초과, 너무 많으면 처리량 저하 |
| TPS | 안정적으로 유지 | 급격한 하락 없이 일정할 것 |
| p99 | < 1,000 ms | 이 이상을 "tail 불안정"으로 판단 |
| WAIT backlog | 낮을수록 좋음 | 재처리 대기 적체량 |

### 6.4 해석 가이드

limit가 너무 낮으면 local blocked만 늘고 처리량이 떨어진다. 반대로 너무 높으면 external 429·WAIT backlog·p99가 악화된다. 좋은 값은 external 429를 거의 없애면서 TPS를 유지하고 p99와 WAIT를 흔들리지 않게 만드는 값이다.

## 7. 핵심 지표 정의

| 지표 | 설명 |
|---|---|
| External 429 Count | 외부 provider가 실제로 반환한 429 |
| Local Blocked Count | 우리 rate limiter가 먼저 차단한 횟수 (`RequestNotPermitted`) |
| TPS Stability | 허용 가능한 처리량이 흔들리지 않는지 |
| p95 / p99 | 제한이 tail latency를 악화시키는지 |
| WAIT backlog / residence time | 차단된 호출이 재처리 큐에 얼마나 쌓이고 얼마나 오래 머무는지 |
| Final Success Rate | 최종적으로 성공으로 수렴하는 비율 |

## 8. 1차 Screening

| limit/s | TPS | p95 | p99 | external 429 | local blocked | WAIT avg | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 30 | 20.802 | 730 ms | 811 ms | 22 | 19,369 | 4,667 | p99 안정 · external 429 소량. **shortlist** |
| 50 | 20.390 | 737 ms | 813 ms | 0 | 17,899 | 5,031 | external 429 = 0 · p99 안정. **shortlist** |
| 100 | 19.782 | 840 ms | 1,766 ms | 34 | 16,732 | 6,414 | p99 1,766ms → 기준 초과. **제외** |
| 150 | 20.002 | 768 ms | 1,504 ms | 44 | 12,128 | 6,168 | p99 1,504ms + external 429 44건. **제외** |

**해석:** 100·150은 provider cap(50/s)에 비해 limit가 너무 높아 external 429와 WAIT 적체가 확실히 커지고 p99가 기준(1,000ms)을 초과한다. 30·50은 TPS 차이가 0.4 수준으로 작고 p99가 안정적이어서 shortlist로 올렸다.

## 9. 2차 Shortlist 재검증 (run 3회)

| limit/s | valid runs | TPS | avg | p95 | p99 | external 429 | local blocked | dispatch wait | WAIT avg | WAIT after |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **30** | **3/3** | **20.206** | **538 ms** | **778 ms** | **932 ms** | **0** | **19,529** | **19,273** | **4,935** | **7,195** |
| 50 | 3/3 | 19.938 | 547 ms | 772 ms | 1,618 ms | 7 | 17,091 | 17,618 | 4,979 | 6,470 |

**해석:**

- **30/s (winner):** external 429가 3회 모두 0건으로 수렴한다. p99 932ms로 기준 이내. local blocked가 19,529로 많지만, 이는 provider 보호 목적에 부합하며 TPS 저하 없이 안정적으로 동작한다.
- **50/s (runner-up):** local blocked·WAIT after가 소폭 낮은 것이 장점이나, external 429가 7건 재발하고 p99가 1,618ms로 기준을 초과한다. Provider cap과 동일한 값이라 실 운영에서 부하 변동 시 429 발생 가능성이 높다.

## 10. 구현 메모

- 우리 시스템은 inbound rate limit이 아닌 outbound 채널 호출량을 제어하는 구조다.
- 외부 429는 `MockApiRateLimitException`으로 분리되고, `Retry-After`가 있으면 그 값을 우선 사용한다.
- Local block은 `RequestNotPermitted`로 카운트한다.
- Mock 엔드포인트는 단일화할 수 있어도, 정책 인스턴스는 채널별로 유지하는 것이 맞다.