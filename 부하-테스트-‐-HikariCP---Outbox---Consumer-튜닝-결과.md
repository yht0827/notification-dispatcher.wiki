# 부하 테스트 결과 보고서

## 테스트 환경

| 항목 | 내용 |
|------|------|
| **머신** | MacBook Pro (Apple M1 Pro) |
| **CPU** | 8 Physical / 8 Logical Cores |
| **메모리** | 16 GB |
| **OS** | macOS 26.3 |
| **JVM** | OpenJDK 21 (Virtual Thread 지원) |
| **실행 방식** | 로컬 단일 머신 (k6 + Spring Boot + MySQL + Redis 동시 실행) |
| **컨테이너** | Docker (MySQL, Redis, Mock API 서버) |
| **부하 도구** | k6 |
| **테스트 대상** | `POST /api/v1/notifications` |
| **임계값** | p(95) < 1000ms, p(99) < 2000ms, 에러율 < 5% |

> **주의**: k6, 앱, DB, Redis가 동일 머신에서 실행되므로 자원 경합이 발생합니다. 분리된 서버 환경에서는 더 높은 성능이 기대됩니다.

---


## HikariCP Pool Size 비교 (가상스레드 ON, VU 50, sleep 1s)

| pool size | TPS | avg | median | p(95) | p(99) | 에러율 | 결과 |
|:---------:|:---:|:---:|:------:|:-----:|:-----:|:------:|:----:|
| 10 | 40/s | 230ms | 45ms | 1070ms | 4670ms | 0% | ❌ |
| 20 | 41/s | 189ms | 49ms | 809ms | 3040ms | 0% | ❌ |
| 30 | 42/s | 170ms | 72ms | 405ms | 3390ms | 0% | ❌ |
| **50** | **46/s** | **59ms** | **51ms** | **108ms** | **434ms** | 0% | **✅** |

> VU 50 환경에서 pool 50이 최적값.

### pool size 병목 패턴

```
median 낮음 + p(99) 높음 = 커넥션 풀 고갈로 인한 tail latency
→ 대부분 요청은 빠르지만, 커넥션 대기하는 요청이 극단적으로 느려짐
```

## Outbox batch-size 비교 (VU 50, pool 50, sleep 1s)

| batch-size | TPS | p(95) | p(99) | HTTP 결과 | LAG 수렴 시간 |
|:----------:|:---:|:-----:|:-----:|:---------:|:------------:|
| 50 | 44/s | 440ms | 1060ms | ✅ | 771초 |
| 100 | 39/s | 1110ms | 2990ms | ❌ | **674초** |
| **200** | **44/s** | **404ms** | **707ms** | **✅** | 741초 |

> batch-size 200이 HTTP 성능과 LAG 수렴 균형이 가장 좋음.

### 분석

- LAG 수렴 시간이 모두 700초 내외로 큰 차이 없음
- Outbox batch-size를 늘려도 Consumer 처리 속도가 병목이므로 LAG 수렴 시간 차이 미미
- HTTP 성능 기준으로 batch-size 200이 최적
<img width="785" height="204" alt="image" src="https://github.com/user-attachments/assets/542e8e07-bc51-495c-8d43-bb38f5d327cd" />


## Consumer batch-size 비교 (VU 50, pool 50, sleep 1s)

| batch-size | TPS | p(95) | p(99) | HTTP 결과 | LAG 수렴 시간 |
|:----------:|:---:|:-----:|:-----:|:---------:|:------------:|
| 5 | 41/s | 631ms | 3110ms | ❌ | 735초 |
| **10** | **45/s** | **324ms** | **542ms** | **✅** | 822초 |
| 20 | 45/s | 297ms | 943ms | ✅ | 749초 |

> Consumer batch-size 10이 HTTP 성능과 LAG 수렴 균형이 가장 좋음.

### 분석

- batch-size 5: HTTP 성능 저하 (p(99) 3초대), LAG 수렴은 가장 빠름
- batch-size가 클수록 한 번에 많이 읽어서 처리 시간이 길어져 오히려 LAG 수렴이 느려질 수 있음
- HTTP 성능과 LAG 수렴 균형 기준으로 **batch-size 10이 최적값**
