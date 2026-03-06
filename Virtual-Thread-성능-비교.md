## 1. 개요

RabbitMQ 리스너의 executor를 **platform thread**(기존 OS 스레드)에서 **virtual thread**(JVM 경량 스레드)로 전환했을 때 처리량과 지연 시간에 어떤 차이가 있는지 측정한다.

```yaml
rabbitmq:
  listener-virtual-threads: true   # on / off 전환
```

## 2. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 (k6 · app · mock · MySQL · Redis · RabbitMQ · Prometheus · Grafana) |

## 3. 테스트 조건

| 파라미터 | 값 |
|---|---|
| Mock 지연 | 300 – 2 500 ms (균등 분포) |
| Retry | 최대 3회 |
| Circuit Breaker | min-calls = 10, failure-rate = 50 % |
| Warm-up | 20 s |
| Measurement | 60 s |

## 4. 용어 정리

| 용어 | 설명 |
|---|---|
| Platform Thread | OS 스레드와 1:1 매핑되는 기존 자바 스레드 |
| Virtual Thread | JVM이 스케줄링하는 경량 스레드. Blocking I/O 구간이 많을수록 이점이 커진다. |

## 5. 결과

### 5.1 VU 15

| 지표 | Platform Thread | Virtual Thread | 변화 |
|---|---:|---:|---|
| **TPS** | 21.30 | 22.41 | **+5.2 %** |
| **p95** | 715.8 ms | 679.6 ms | −5.1 % |
| **p99** | 1 695.3 ms | 779.2 ms | **−54.0 %** |
| **p99.9** | 2 045.6 ms | 911.2 ms | **−55.5 %** |

### 5.2 VU 20

| 지표 | Platform Thread | Virtual Thread | 변화 |
|---|---:|---:|---|
| **TPS** | 18.94 | 21.01 | **+10.9 %** |
| **p95** | 1 373.4 ms | 1 089.9 ms | −20.6 % |
| **p99** | 1 630.8 ms | 1 532.4 ms | −6.0 % |
| **p99.9** | 1 968.0 ms | 1 700.1 ms | −13.6 % |

## 6. 해석

**TPS(처리량):** 두 시나리오 모두 virtual thread 쪽이 높다. VU가 늘어날수록 격차가 벌어지는데(5 % → 11 %), 동시 요청이 많아질수록 platform thread 풀의 포화가 먼저 발생하기 때문으로 보인다.

**Tail Latency(p99 · p99.9):** VU 15 기준 p99가 절반 이하로 떨어진 점이 가장 두드러진다. Mock 지연이 300 – 2 500 ms로 넓기 때문에, platform thread에서는 긴 지연 요청이 스레드를 점유하는 동안 뒤따르는 요청이 대기열에 쌓이며 꼬리 지연을 키운다. Virtual thread는 blocking 시 carrier thread를 즉시 반납하므로 이 대기열 효과가 줄어든다.

**VU 20에서 격차가 줄어드는 이유:** VU를 높이면 mock 자체의 지연(최대 2.5 s)이 병목의 대부분을 차지해, 스레드 모델 차이보다 외부 I/O 대기 시간이 지표를 지배하게 된다.

**결론:** Blocking I/O가 지배적인 RabbitMQ 리스너 구간에서 virtual thread 전환은 처리량 향상과 tail latency 개선 모두에 효과적이다. 특히 p99 이상 지표의 개선 폭이 크므로, SLA가 tail latency에 민감한 서비스일수록 도입 효과가 크다.