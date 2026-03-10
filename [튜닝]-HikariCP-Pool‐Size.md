## 1. 개요

HikariCP `maximum-pool-size`를 10 → 20 → 30 → 50 → 80으로 변경하며 처리량·지연·DB 부하를 측정하고, 최적 운영값(knee point)을 결정한다.

## 2. 결론

| 항목 | 값 |
|---|---|
| Knee Point | `max-pool-size = 30` |
| 운영 기본값 | 30 |

저부하(VU 10)만 놓고 보면 20도 충분하지만, VU 15 – 20까지 포함하면 30이 TPS · tail latency · DB CPU 모두에서 더 안정적이다.

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3|
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 테스트 조건

### 4.1 Full Matrix (VU 20 고정)

| 파라미터 | 값 |
|---|---|
| VU | 20 |
| Retry | 최대 3회 |
| Circuit Breaker | min-calls = 10, failure-rate = 50 % |
| Warm-up / Measurement | 20 s / 60 s |
| k6 sleep | 0.2 s |
| 초기화 | 매 run 전 queue purge + DB truncate |
| pool-size 후보 | 10 · 20 · 30 · 50 · 80 |

### 4.2 후보 비교 (VU × pool-size)

| 파라미터 | 값 |
|---|---|
| VU | 10 · 15 · 20 |
| pool-size 후보 | 20 vs 30 |
| 추가 측정 | DB Container CPU |

## 5. Full Matrix 결과

VU 20, run 3회 중앙값 기준.

| pool | TPS | Avg | p95 | p99 | Pending (avg / max) | DB Active (avg / max) | DB Threads (avg / max) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 19.96 | 783.7 ms | 1 247.9 ms | 1 877.2 ms | 11.54 / 15 | 10.0 / 10 | 7.3 / 10 |
| 20 | 22.87 | 667.1 ms | 1 031.2 ms | 1 219.7 ms | 4.15 / 9 | 19.8 / 20 | 11.3 / 16 |
| **30** | **22.84** | **670.1 ms** | **988.3 ms** | **1 084.5 ms** | **0.00 / 0** | 21.8 / 27 | 12.8 / 19 |
| 50 | 21.77 | 711.9 ms | 1 172.5 ms | 1 844.6 ms | 0.00 / 0 | 24.3 / 29 | 14.9 / 20 |
| 80 | 20.52 | 764.3 ms | 1 235.0 ms | 1 772.9 ms | 0.00 / 0 | 24.0 / 28 | 13.7 / 21 |

**해석:**

<img width="683" height="290" alt="스크린샷 2026-03-07 16 34 11" src="https://github.com/user-attachments/assets/ebe77f69-3d5e-4757-8604-f2d05f9743cd" />

<img width="788" height="300" alt="스크린샷 2026-03-07 16 31 30" src="https://github.com/user-attachments/assets/fa9f43b4-b904-4758-9170-8204474743fa" />

**Pool: 20 → 30:** TPS는 거의 동일하지만 pending이 0으로 수렴하고, p95가 1,000 ms 아래로 내려오며 p99도 추가 개선된다. 풀 병목이 완전히 해소되는 지점이다.


<img width="789" height="307" alt="스크린샷 2026-03-07 16 58 23" src="https://github.com/user-attachments/assets/e5e0ff90-6470-4055-92bb-5a8e270b2949" />
<img width="782" height="297" alt="스크린샷 2026-03-07 16 59 28" src="https://github.com/user-attachments/assets/46fe8a4c-f079-4aa5-b493-55b3d889d85a" />


**Pool: 30 → 50:** CPU·I/O를 더 쓰지만 TPS / p95 / p99가 개선되지 않아 과도 확장(over-sizing) 구간이다.

## 6. Knee Point 판정

판정 기준 세 가지를 모두 만족하는 지점을 knee point로 본다.

| # | 기준 | pool = 30 충족 여부 |
|---|---|---|
| 1 | TPS 증가율이 5 % 미만으로 꺾임 | 20 → 30 증가율 ≈ 0 % |
| 2 | HikariCP pending이 사실상 0 | avg 0.00 / max 0 |
| 3 | 그 이상 확장 시 DB 경합·tail latency 악화 | 50 · 80에서 p99 재상승 |

**판정: knee point = 30**

## 7. 후보 비교 — VU별 pool 20 vs 30

DB Container CPU까지 포함한 비교. 값은 run 중앙값 기준.

| VU | pool | TPS | p95 | p99 | DB CPU (avg / max) | 판단 |
|---:|---:|---:|---:|---:|---|---|
| 10 | 20 | 20.23 | 474.4 ms | 913.4 ms | 395.6 % / 464.8 % | 충분 |
| 10 | 30 | 20.52 | 408.5 ms | 872.6 ms | 428.6 % / 502.8 % | 소폭 개선, 차이 작음 |
| 15 | 20 | 18.92 | 1 065.9 ms | 1 861.8 ms | 647.4 % / 709.6 % | **불리** |
| 15 | **30** | **22.36** | **686.8 ms** | **969.1 ms** | 594.0 % / 749.0 % | **우세** |
| 20 | 20 | 18.77 | 1 532.8 ms | 1 817.1 ms | 787.0 % / 897.2 % | **불리** |
| 20 | **30** | **20.49** | **1 171.5 ms** | **1 605.2 ms** | 754.5 % / 840.4 % | **우세** |

**해석:**

**VU 10:** pool 20도 충분하다. 30으로 올려도 TPS · p99 차이가 크지 않다.

**VU 15:** pool 30이 TPS +18 %, p99 −48 %로 명확히 우세하다. DB CPU도 pool 30 쪽이 오히려 낮아, 더 적은 자원으로 더 좋은 지연을 달성했다.

**VU 20:** pool 30이 TPS · p95 · p99 · DB CPU 네 지표 모두에서 우세하다.

## 8. 참고 — DB CPU 읽는 법

현재 호스트는 8 vCPU다. 값 100 % = 1 vCPU이므로 800 %가 이론적 최대치다.

| 범위 | 상태 |
|---|---|
| 0 – 500 % | 여유 |
| 500 – 650 % | 주의 |
| 650 – 750 % | 높은 부하 |
| 750 – 800 % | 포화에 가까움 |

## 9. 운영 기본값

| 부하 수준 | 권장 pool-size |
|---|---|
| 저부하 위주 (VU 10 이하) | 20도 가능 |
| 중부하 포함 (VU 15 – 20) | **30** |

현재 운영 설정: `spring.datasource.hikari.maximum-pool-size = 30`