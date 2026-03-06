## 1. 개요

RabbitMQ 리스너의 executor를 **platform thread**(기존 OS 스레드)에서 **virtual thread**(JVM 경량 스레드)로 전환했을 때 처리량과 지연 시간에 어떤 차이가 있는지 측정한다.

```yaml
rabbitmq:
  listener-virtual-threads: true   # on / off 전환
```
## 2. Virtual Thread 전환 배경

알림 발송 파이프라인에서 RabbitMQ 리스너는 메시지를 소비한 뒤 외부 API를 호출한다. 이 구간은 CPU 연산보다 네트워크 호출 대기 시간이 압도적으로 큰, 전형적인 I/O-bound 워크로드다. Virtual thread를 도입한 이유는 세 가지다.

**1. 순서 보장이 불필요하다.** 알림 메시지는 서로 독립적이며, 처리 순서가 결과에 영향을 주지 않는다. 리스너 스레드를 늘리거나 비동기 방식으로 전환하더라도 정합성 문제가 발생하지 않는다.

**2. Blocking I/O가 지배적인 워크로드다.** 외부 API 호출 지연이 300 – 2 500 ms 수준으로, 한 메시지당 CPU가 실제로 일하는 시간보다 I/O 대기 시간이 훨씬 길다. Platform thread는 이 대기 동안 OS 스레드를 계속 점유하지만, virtual thread는 blocking 시점에 carrier thread를 반납하므로 같은 수의 OS 스레드로 더 많은 동시 요청을 소화할 수 있다.

**3. 스레드 풀 포화를 늦출 수 있다.** Platform thread 모델에서는 동시 소비자 수가 OS 스레드 풀 크기에 제한되어, 부하가 증가하면 대기열이 빠르게 쌓인다. Virtual thread는 매우 저렴한 비용으로 대량 생성이 가능하므로 동시 처리 한계를 높이고, 대기열이 유발하는 tail latency를 완화할 수 있다.

요약하면, 순서 보장이 필요 없는 알림 처리 구간을 virtual thread 기반으로 전환해 blocking I/O 대기 중의 OS 스레드 점유를 줄이고, 처리량과 tail latency를 함께 개선하고자 한다.


## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 (k6 · app · mock · MySQL · Redis · RabbitMQ · Prometheus · Grafana) |

## 4. 테스트 조건

| 파라미터 | 값 |
|---|---|
| Mock 지연 | 300 – 2 500ms (균등 분포) |
| Retry | 최대 3회 |
| Circuit Breaker | min-calls = 10, failure-rate = 50% |
| Warm-up | 20s |
| Measurement | 60s |

## 5. 용어 정리

| 용어 | 설명 |
|---|---|
| Platform Thread | OS 스레드와 1:1 매핑되는 기존 자바 스레드 |
| Virtual Thread | JVM이 스케줄링하는 경량 스레드. Blocking I/O 구간이 많을수록 이점이 커진다. |

## 6. 결과

### 6.1 VU 15

| 지표 | Platform Thread | Virtual Thread | 변화 |
|---|---:|---:|---|
| **TPS** | 21.30 | 22.41 | **+5.2 %** |
| **p95** | 715.8 ms | 679.6 ms | −5.1 % |
| **p99** | 1,695.3 ms | 779.2 ms | **−54.0 %** |
| **p99.9** | 2,045.6 ms | 911.2 ms | **−55.5 %** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c,#2ecc71'}}}}%%
xychart-beta
    title "VU15 — latency: Platform vs Virtual Thread"
    x-axis ["p95", "p99", "p99.9"]
    y-axis "ms" 0 --> 2200
    line [715.8, 1695.3, 2045.6]
    line [679.6, 779.2, 911.2]
```

> 빨강: Platform Thread / 초록: Virtual Thread
### 6.2 VU 20

| 지표 | Platform Thread | Virtual Thread | 변화 |
|---|---:|---:|---|
| **TPS** | 18.94 | 21.01 | **+10.9 %** |
| **p95** | 1,373.4 ms | 1,089.9 ms | −20.6 % |
| **p99** | 1,630.8 ms | 1,532.4 ms | −6.0 % |
| **p99.9** | 1,968.0 ms | 1,700.1 ms | −13.6 % |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e74c3c,#2ecc71'}}}}%%
xychart-beta
    title "VU20 — latency: Platform vs Virtual Thread"
    x-axis ["p95", "p99", "p99.9"]
    y-axis "ms" 0 --> 2200
    line [1373.4, 1630.8, 1968.0]
    line [1089.9, 1532.4, 1700.1]
```

> 빨강: Platform Thread / 초록: Virtual Thread

## 7. 해석

**TPS(처리량):** 두 시나리오 모두 virtual thread 쪽이 높다. VU가 늘어날수록 격차가 벌어지는데(5 % → 11 %), 동시 요청이 많아질수록 platform thread 풀의 포화가 먼저 발생하기 때문으로 보인다.

**Tail Latency(p99 · p99.9):** VU 15 기준 p99가 절반 이하로 떨어진 점이 가장 두드러진다. Mock 지연이 300 – 2 500 ms로 넓기 때문에, platform thread에서는 긴 지연 요청이 스레드를 점유하는 동안 뒤따르는 요청이 대기열에 쌓이며 꼬리 지연을 키운다. Virtual thread는 blocking 시 carrier thread를 즉시 반납하므로 이 대기열 효과가 줄어든다.

**VU 20에서 격차가 줄어드는 이유:** VU를 높이면 mock 자체의 지연(최대 2.5 s)이 병목의 대부분을 차지해, 스레드 모델 차이보다 외부 I/O 대기 시간이 지표를 지배하게 된다.

**결론:** Blocking I/O가 지배적인 RabbitMQ 리스너 구간에서 virtual thread 전환은 처리량 향상과 tail latency 개선 모두에 효과적이다. 특히 p99 이상 지표의 개선 폭이 크므로, SLA가 tail latency에 민감한 서비스일수록 도입 효과가 크다.