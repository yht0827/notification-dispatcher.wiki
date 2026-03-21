# Resilience 설정

## 1. 목적

RateLimiter, Retry, Circuit Breaker, Feign Timeout의 운영 기본값을 결정한다. 앞 단계 채택값을 고정하며 순차적으로 진행했다.

## 2. 결론

| 항목 | 채택값 |
|---|---|
| RateLimiter | 120 req/s |
| Retry | max-attempts=1, wait=0ms |
| Circuit Breaker | failure-rate=50%, sliding-window=20, open=10s |
| Feign Timeout | connect=1,000ms, read=5,000ms |

async 구조에서는 API 수락과 외부 발송이 분리되어 있어 HTTP 실패율만으로는 후보 간 차이가 드러나지 않는다(모두 201). 최종 SENT 수와 큐 잔량(`work / wait / sending`)으로 후보를 평가했다.

기준 프로파일: single consumer, concurrency=4, prefetch=10, HikariCP=30

---

## 3. 테스트 환경

### 3.1 인프라

| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
| 아키텍처 | async, single consumer |

### 3.2 공통 조건

| 항목 | 값 |
|---|---|
| VU | 50 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 queue purge + DB truncate |

### 3.3 후보 명명 규칙

| 접두사 | 의미 | 예시 |
|---|---|---|
| `RL-{n}` | RateLimiter limit-for-period | RL-60 = 60 req/s |
| `R-{n}` | Retry max-attempts | R-1 = 1회, R-3L = 3회+backoff |
| `CB-{n}` | Circuit Breaker failure-rate-threshold | CB-30 = 30% |
| `F-{c}/{r}` | Feign connect/read timeout (초) | F-1/5 = connect 1s, read 5s |

---

## 4. 파라미터

### RateLimiter

| 파라미터 | 의미 |
|---|---|
| `limit-for-period` | 1초 주기에 허용하는 최대 요청 수. 초과 시 `RequestNotPermitted` 예외를 던진다. |

### Retry

| 파라미터 | 의미 |
|---|---|
| `max-attempts` | 최초 시도 포함 총 시도 횟수. `1`은 재시도 없음(최초 1회만 시도)을 의미한다. |
| `wait-duration` | 재시도 간 대기 시간. `0ms`는 즉시 재시도한다. |

### Circuit Breaker

| 파라미터 | 의미 |
|---|---|
| `failure-rate-threshold` | 실패율(%)이 이 값을 초과하면 CLOSED → OPEN으로 전환해 요청을 차단한다. |
| `sliding-window-size` | 실패율을 계산할 최근 호출 수. |
| `wait-duration-in-open-state` | OPEN 상태 유지 시간. 이후 HALF-OPEN으로 전환해 일부 요청으로 회복 여부를 확인한다. |

### Feign Timeout

| 파라미터 | 의미 |
|---|---|
| `connect-timeout` | TCP 연결 수립 타임아웃(ms). 이 시간 안에 연결이 안 되면 예외를 던진다. |
| `read-timeout` | 연결 후 응답 대기 타임아웃(ms). 이 시간 안에 응답이 없으면 예외를 던진다. 길수록 스레드와 커넥션을 오래 점유한다. |

---

## 5. 측정 결과

### 5.1 RateLimiter

`VU=50`, `60s`, `mock 5xx 10%, fixed 100ms`. 나머지는 고정(Retry=1, CB=50, Feign 1s/5s, outbox=200/500).

| 후보 | 평균 | p95 | RPS | DB 상태 (`SENT / SENDING / Outbox 잔량`) | 큐 잔량 (`work / wait / dlq`) |
|---|---:|---:|---:|---|---|
| RL-60 | `85.45ms` | `190.56ms` | `52.25/s` | `2362 / 34 / 0` | `4939 / 95 / 0` |
| RL-120 | `76.65ms` | `166.57ms` | `53.94/s` | `2435 / 35 / 0` | `1662 / 85 / 0` |

RL-120이 HTTP 수치와 후단 잔량 모두 나았다. `120 req/s` 채택.

### 5.2 Retry

`2,000 notifications`, `RL=60`, `mock 5xx 10%, fixed 100ms`.

| 후보 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---|---|
| R-1 (1회, 0ms) | 197.05ms | 303.97ms | 75.92/s | 1,393 | 415 / 585 / 607 | **채택** |
| R-2 (2회, 200ms) | 209.24ms | 322.29ms | 71.38/s | 1,252 | 1,713 / 3 / 748 | 탈락 |
| R-3 (3회, 200ms) | 203.84ms | 324.80ms | 73.29/s | 1,095 | 2,214 / 0 / 905 | 탈락 |
| R-3L (3회, 500ms) | 193.39ms | 308.83ms | 77.27/s | 839 | 1,085 / 838 / 1,161 | 탈락 |

retry를 늘릴수록 완료(SENT) 수가 줄었다. 재처리 메시지가 consumer 슬롯을 잠식하기 때문이다. `R-1` 채택. 사실상 retry=0이라 외부 API 특성에 따라 채널별 override를 검토할 수 있다.

### 5.3 Circuit Breaker

`2,000 notifications`, `RL=60`, `Retry=1`, `mock 5xx 50%, fixed 100ms`. CB 임계값 차이를 드러내기 위해 5xx 비율을 50%로 상향했다.

| 후보 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---|---|
| CB-30 (30%/20/10s) | 202.50ms | 322.90ms | 73.84/s | 73 | 0 / 3,860 / 1,927 | 탈락 |
| CB-50 (50%/20/10s) | 207.20ms | 336.92ms | 72.22/s | 128 | 0 / 3,747 / 1,872 | **채택** |
| CB-50W (50%/50/10s) | 199.46ms | 322.47ms | 74.93/s | 114 | 0 / 3,790 / 1,886 | 보류 |
| CB-50L (50%/20/30s) | 211.03ms | 335.35ms | 70.85/s | 69 | 0 / 3,863 / 1,931 | 탈락 |

CB-30은 너무 일찍 OPEN으로 전환됐다. 처리 기회를 과도하게 잘랐다. CB-50W는 HTTP 지표가 약간 좋았지만 완료 수가 더 적고 window를 늘린 만큼 차단 반응이 느려진다. `CB-50` 채택.

### 5.4 Feign Timeout

`500 notifications`, `RL=60`, `Retry=1`, `CB-50`, `mock fixed 3,500ms success-only`.

| 후보 | 평균 | p95 | RPS | 최종 SENT | work / wait / sending | 결론 |
|---|---:|---:|---:|---:|---|---|
| F-1/3 (connect 1s, read 3s) | 235.26ms | 344.79ms | 63.08/s | 0 | 3 / 999 / 500 | 탈락 |
| F-1/5 (connect 1s, read 5s) | 239.46ms | 372.75ms | 62.10/s | 54 | 943 / 0 / 2 | **채택** |
| F-1/8 (connect 1s, read 8s) | 217.16ms | 308.95ms | 68.38/s | 54 | 935 / 0 / 2 | 보류 |

F-1/3은 read timeout(3s)이 mock 지연(3.5s)보다 짧아 전건 타임아웃됐다. F-1/5와 F-1/8은 완료 수가 같았다. timeout이 길수록 thread/connection 점유가 늘어 짧은 쪽이 낫다. `F-1/5` 채택.

---

## 6. 최종 설정

```yaml
# RateLimiter
resilience4j.ratelimiter.instances.default.limit-for-period: 120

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
