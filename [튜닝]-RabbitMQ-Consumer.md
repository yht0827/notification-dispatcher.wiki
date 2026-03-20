# RabbitMQ Consumer

## 결론

**`concurrency=4` + `prefetch=10`**

```yaml
notification.rabbitmq:
  concurrency: 4
  max-concurrency: 4
  prefetch: 10
```

---

## 테스트 환경

| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| Outbox | 200건 / 500ms |
| Retry | 1회, 0ms |
| Mock | ALWAYS_SUCCESS, fixed 100ms |
| VU | 50 / Warm-up 20s / Measurement 60s |

---

## 파라미터

| 파라미터 | 의미 |
|---|---|
| `concurrency` | 동시에 메시지를 소비하는 consumer thread 수. 높을수록 병렬 처리량이 늘지만 HikariCP pool 경쟁도 커진다. |
| `prefetch` | broker가 consumer 하나에 미리 밀어주는 미확인 메시지 최대 수. 높을수록 round-trip이 줄지만 consumer당 DB connection 점유 시간이 늘어난다. |

---

## 측정

Consumer와 Outbox Poller가 HikariCP pool을 공유한다. concurrency를 올리면 Outbox polling과 DB 커넥션을 두고 경쟁한다.

### Concurrency

`prefetch=10` 고정. `Com_select delta`와 `Hikari Pending`으로 DB 압력을 같이 봤다.

| concurrency | RPS | avg | p95 | p99 | work queue max | Hikari Pending max | App CPU max | DB CPU max | Com_select delta | DB 해석 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2` | `78.03/s` | `136.36ms` | `362.50ms` | `1288.93ms` | `5286` | `0` | `52.19%` | `24.28%` | `14912` | DB 대기 압력은 가장 낮지만 backlog가 큼 |
| `4` | `77.29/s` | `141.81ms` | `349.13ms` | `1082.17ms` | `5064` | `0` | `57.62%` | `30.44%` | `15649` | backlog를 줄이면서도 `6`보다 지연과 DB pressure가 더 안정적 |
| `6` | `75.99/s` | `153.79ms` | `360.65ms` | `1047.85ms` | `5154` | `27` | `53.22%` | `29.81%` | `15451` | backlog 이득이 크지 않은데 Hikari saturation 신호가 나타남 |

- `2 → 4`에서 backlog는 줄고 p95, p99도 개선됐다.
- `6`은 backlog가 조금 더 줄었지만 Hikari Pending 27이 떴다. pool 경쟁 시작 신호이다.
- `4`가 p95와 평균 응답시간이 낮아서 선택 하였다.

### Prefetch

`concurrency=6` 조건에서 측정. prefetch를 올려도 처리량은 거의 그대로인데 Hikari Pending과 CPU만 따라온다.

| prefetch | RPS | avg | p95 | p99 | work queue max | Hikari Pending max | App CPU max | DB 해석 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `5` | `75.74/s` | `155.51ms` | `380.44ms` | `1144.40ms` | `5339` | `0` | `51.83%` | DB 대기 압력은 가장 낮지만 queue backlog가 가장 큼 |
| `10` | `74.82/s` | `163.61ms` | `388.36ms` | `1164.26ms` | `5333` | `12` | `54.98%` | 처리량 차이는 작고 Hikari 대기가 발생하기 시작 |
| `20` | `74.59/s` | `166.52ms` | `366.43ms` | `1155.86ms` | `5148` | `33` | `58.02%` | backlog는 조금 줄지만 Hikari Pending과 CPU pressure가 크게 증가 |

- `20`에서 얻는 게 Pending +21, CPU +6%뿐이라서 `10` 선택하였다.
- prefetch를 올리면 consumer 하나가 메시지를 더 많이 붙잡아 DB connection 점유 시간이 늘어난다.

---

## 최종 결정

| 항목 | 값 | 사유 |
|---|---|---|
| Concurrency | 4 | Hikari Pending 없이 backlog 유지. `6`은 saturation 신호 |
| Prefetch | 10 | `20`은 Pending만 늘고 처리량은 거의 안 바뀜 |
