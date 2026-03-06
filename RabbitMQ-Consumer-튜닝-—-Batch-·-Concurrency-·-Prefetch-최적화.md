## 1. 개요

RabbitMQ consumer의 세 가지 파라미터(batchListener ON/OFF · concurrency · prefetch)를 조합 screening → shortlist 재검증 순서로 좁혀가며 최적 운영값을 결정한다.

## 2. 결론

| 파라미터 | 운영 기본값 |
|---|---|
| batch-listener-enabled | false |
| concurrency / max-concurrency | 2 |
| prefetch | 100 |

1차 screening에서 batch OFF · ON 각각의 최고권 조합을 추린 뒤, shortlist 재검증에서 batch OFF / c=2 / p=100이 TPS · p99 · DB write TPS 기준으로 더 안정적이었다.

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 사전 반영 사항

이 실험을 위해 아래 세 가지를 사전 적용했다.

- prefetch를 concurrency와 분리 설정 가능하도록 확장
- batchListener ON/OFF 실험이 가능하도록 단건/배치 컨슈머 분리
- 전용 컨테이너 팩토리 적용

## 5. 테스트 조건

| 파라미터 | 값 |
|---|---|
| 탐색 범위 | concurrency = 1 · 2 · 5 · 10 · 20 × prefetch = 1 · 5 · 20 · 100 · 250 × batchListener = OFF · ON |
| VU | 15 |
| Warm-up / Measurement | 10 s / 30 s |
| 초기화 | 매 run 전 WORK · WAIT · DLQ purge + outbox · notification · notification_group truncate |
| 사전 검증 | queue-before = 0, db-before = 0 확인 |

## 6. 1차 Screening (run 1회)

각 concurrency 수준에서 가장 좋은 prefetch 조합만 추린 결과다.

### 6.1 batchListener = OFF

| concurrency | best prefetch | TPS | p95 | p99 | Lag (after) | DB write TPS | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 100 | 29.21 | 455.9 ms | 604.0 ms | 32 611 | 1 574.1 | 안정적 |
| **2** | **100** | **31.38** | **428.9 ms** | **471.4 ms** | **30 862** | **1 519.6** | **OFF winner** |
| 5 | 100 | 29.18 | 460.5 ms | 573.7 ms | 30 869 | 1 566.0 | 중간 |
| 10 | 100 | 30.38 | 421.0 ms | 510.6 ms | 30 679 | 1 544.8 | 후보 |
| 20 | 20 | 31.06 | 420.0 ms | 464.3 ms | 26 917 | 1 498.4 | TPS 높으나 운영 복잡도 ↑ |

### 6.2 batchListener = ON

| concurrency | best prefetch | TPS | p95 | p99 | Lag (after) | DB write TPS | 판정 |
|---:|---:|---:|---:|---:|---:|---:|---|
| **1** | **5** | **32.31** | **408.9 ms** | **465.6 ms** | **29 837** | **1 441.3** | **ON winner** |
| 2 | 1 | 29.83 | 426.9 ms | 502.3 ms | 31 569 | 1 574.2 | 중간 |
| 5 | 100 | 30.74 | 428.8 ms | 523.3 ms | 32 172 | 1 546.3 | 중간 |
| 10 | 1 | 31.04 | 411.5 ms | 456.5 ms | 31 087 | 1 527.8 | 후보 |
| 20 | 100 | 30.74 | 415.9 ms | 453.8 ms | 28 708 | 1 542.5 | 후보 |

**해석:**

batch ON이 일부 조합(c=1 / p=5)에서 TPS 최고점을 찍긴 했지만, 조합별 편차가 크고 prefetch를 키운다고 항상 유리하지 않았다. Batch OFF 쪽이 concurrency · prefetch 변화에 대한 반응이 더 예측 가능했다.

양쪽 winner를 shortlist로 올려 재검증한다.

## 7. Shortlist 재검증 — OFF vs ON (run 3회 중앙값)

| mode | 조합 | TPS | p95 | p99 | p99.9 | WORK ready | DB write TPS | DB Active | DB Threads | CPU | 판정 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **OFF** | **c=2, p=100** | **29.21** | **433.4 ms** | **516.7 ms** | **698.3 ms** | 32 880 | **1 629.6** | 12.57 | 8.43 | 0.108 | **winner** |
| ON | c=1, p=5 | 28.16 | 453.5 ms | 1 297.3 ms | 1 585.1 ms | 31 221 | 1 541.0 | 10.00 | 7.00 | 0.109 | runner-up |

| 지표 | OFF vs ON 변화 |
|---|---|
| TPS | **+3.7 %** |
| p95 | −4.4 % |
| p99 | **−60.2 %** |
| p99.9 | **−55.9 %** |
| DB write TPS | +5.8 % |

**해석:** ON 후보는 WORK lag가 약간 낮았지만, p99 · p99.9 손해가 압도적이다. 3회 반복에서도 OFF 쪽이 일관되게 안정적이므로, 운영 기본값은 batch OFF / c=2 / p=100으로 확정한다.

## 8. 운영 기본값

```yaml
notification.rabbitmq:
  batch-listener-enabled: false
  concurrency: 2
  max-concurrency: 2
  prefetch: 100
```