## 1. 목적
 
비동기 발송 구조에서 RabbitMQ Consumer의 운영 기본값을 결정한다. concurrency, prefetch를 단계적으로 비교하고 최적 조합을 선정
 
## 2. 결론
 
**concurrency=6 + prefetch=10**
 
```yaml
notification.rabbitmq:
  concurrency: 6
  max-concurrency: 6
  prefetch: 10
```
 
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
| 실패 / Rate Limit | off / off |
 
### 3.4 워크로드
 
| 항목 | 값 |
|---|---|
| VU | 50 |
| Warm-up / Measurement | 20s / 60s |
| 초기화 | 매 실행 전 WORK·WAIT·DLQ purge + outbox·notification·notification_group truncate |
| 사전 검증 | queue-before=0, db-before=0 확인 |
 
---
 
## 4. 측정 결과

| 항목 | 의미 | 값을 올리면 | 값을 낮추면 |
| --- | --- | --- | --- |
| `concurrency` | 동시에 실행되는 consumer 수 | queue backlog를 더 빨리 줄일 수 있음 | DB/CPU pressure는 낮아지지만 queue가 더 빨리 쌓일 수 있음 |
| `prefetch` | consumer 하나가 한 번에 미리 가져오는 메시지 수 | throughput과 queue drain이 좋아질 수 있음 | DB pressure는 낮아지지만 브로커 round-trip이 많아져 효율이 떨어질 수 있음 |

### 4.1 Concurrency 비교
 
Batch Consumer 고정, prefetch=10 고정.
 
| Concurrency | p95 | Work Queue Max | 해석 |
|---:|---:|---:|---|
| 2 | 380ms | 8,175 | Baseline |
| 4 | 423ms | 7,925 | Backlog 소폭 감소 |
| 6 | 420ms | 6,662 | Backlog 감소 효과가 가장 뚜렷 |
 
p95는 거의 차이가 없었지만, concurrency를 올릴수록 backlog 감소 효과가 뚜렷했다. 2 → 6 증가는 의미 있었으나, 이 이상은 HTTP 응답 이득 없이 스레드 자원만 더 점유하므로 **concurrency=6을 채택**
 
### 4.2 Prefetch 비교
 
Batch Consumer 고정, concurrency=6 고정.
 
| prefetch | RPS | avg | p95 | p99 | 실패율 | `work queue max` | `Hikari Pending max` | `App CPU max` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `5` | `71.60/s` | `191.37ms` | `478.56ms` | `1567.56ms` | `0.00%` | `3684` | `2` | `0.60%` |
| `10` | `73.27/s` | `177.33ms` | `410.30ms` | `1654.92ms` | `0.00%` | `4396` | `8` | `0.58%` |
| `20` | `73.11/s` | `178.76ms` | `412.54ms` | `1731.23ms` | `0.00%` | `4387` | `15` | `0.57%` |

정리:

- 너무 낮으면 브로커 round-trip이 많아져 효율이 떨어진다.
- 너무 높으면 한 consumer가 더 많은 메시지를 쥐어 DB pressure와 CPU 사용량이 커질 수 있다.
- `5 -> 10`에서 처리량과 `p95`가 좋아졌다.
- `10 -> 20`은 처리량 차이가 거의 없고 `Hikari Pending`만 더 커졌다.
- 현재 구조에선 `10`이 처리량과 DB pressure의 균형점이었다.
 
---
 
## 5. 최종 결정
 
| 항목 | 값 | 사유 |
|---|---|---|
| Consumer 모드 | Batch | Tail latency·DB pressure·CPU 안정성 우위 |
| Concurrency | 6 | Backlog 감소 효과가 가장 뚜렷한 지점 |
| Prefetch | 10 | 처리량과 자원 사용의 균형점 |