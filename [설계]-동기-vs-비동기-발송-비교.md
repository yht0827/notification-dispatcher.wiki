# 동기 vs 비동기 발송 비교
 
## 1. 목적
 
알림 발송을 동기(API → 외부 채널 직접 호출)로 처리할 때와 비동기(API → DB 저장, RabbitMQ Consumer → 외부 채널 호출)로 처리할 때의 성능 차이를 측정하고, 비동기 전환의 근거를 확보한다.
 
## 2. 결론
 
**비동기 방식으로 전환**
 
동기 방식은 수신자 수가 늘어날수록 외부 API 호출 비용이 HTTP 응답시간에 그대로 반영되어, 수신자 10명 기준 평균 6초 이상이 걸렸다. 비동기 방식은 수신자 수와 무관하게 HTTP 응답이 100ms 이내로 안정적이었다. 다만 비동기는 외부 호출 비용이 WORK Queue backlog로 이동하므로, 후단 소비 속도 관리가 필요하다.
 
 
## 3. 비교 대상
 
| 항목 | 동기 (sync) | 비동기 (async) |
|---|---|---|
| 발송 흐름 | API → 외부 채널 API 직접 호출 → 응답 | API → DB 저장 → 즉시 응답, Consumer가 비동기 발송 |
| 응답시간 결정 요인 | 외부 API 지연 × 수신자 수 | DB 저장 시간 (외부 API와 무관) |
| 실패 처리 | API 레벨에서 즉시 에러 반환 | WAIT/DLQ 큐를 통한 재시도 |
| 확장성 | API 서버 스케일아웃 필요 | Consumer 수만 독립 조정 가능 |
 
 
## 4. 테스트 환경
 
### 4.1 인프라
 
| 항목 | 값 |
|---|---|
| 인스턴스 | AWS `c6i.large` EC2 |
| 실행 구성 | app + MySQL + Redis + RabbitMQ + mock |
 
### 4.2 애플리케이션 설정 (비동기 기준)
 
| 항목 | 값 |
|---|---|
| Consumer | concurrency=6, prefetch=10 |
| Outbox | 100건 / 1,000ms |
| Retry | 1회, 0ms |
| Circuit Breaker | failure-rate=30%, sliding-window=20, open=10s |
| Rate Limiter | 100,000 req |
 
### 4.3 Mock 설정
 
| 항목 | 값 |
|---|---|
| 응답 모드 | ALWAYS_SUCCESS |
| 지연 | fixed 100ms |
| 실패 / Rate Limit | off / off |
 
---
 
## 5. 측정 결과
 
### 5.1 HTTP 지표
 
수신자 수를 1 → 5 → 10으로 변경하며 동기/비동기 각각의 API 응답 성능을 측정했다.
 
| 모드 | 수신자 수 | RPS | 평균 | p95 | p99.9 | Work Queue Max |
|---|---:|---:|---:|---:|---:|---:|
| sync | 1 | 0.80/s | 748.73ms | 2.91s | 3.42s | 0 |
| sync | 5 | 0.21/s | 4.19s | 8.09s | 8.55s | 0 |
| sync | 10 | 0.15/s | 6.10s | 11.34s | 13.35s | 0 |
| async | 1 | 1.78/s | 59.24ms | 118.42ms | 609.52ms | 72 |
| async | 5 | 1.74/s | 73.90ms | 128.27ms | 413.30ms | 553 |
| async | 10 | 1.69/s | 90.42ms | 164.74ms | 594.27ms | 1,515 |
 
### 5.2 시스템 지표
 
| 모드 | 수신자 수 | App CPU Max | GC Pause Max | Heap Used Max | JVM Threads Max | Hikari Pending Max |
|---|---:|---:|---:|---:|---:|---:|
| sync | 1 | 5.12% | 34ms | 62.23 MiB | 85 | 0 |
| sync | 5 | 2.53% | 18ms | 138.00 MiB | 85 | 0 |
| sync | 10 | 11.70% | 22ms | 148.00 MiB | 85 | 0 |
| async | 1 | 14.77% | 31ms | 113.00 MiB | 90 | 0 |
| async | 5 | 13.49% | 34ms | 94.00 MiB | 89 | 0 |
| async | 10 | 41.77% | 26ms | 113.00 MiB | 89 | 0 |
 
---
 
## 6. 해석
 
### 동기 방식의 문제
 
수신자 수가 늘어날수록 외부 API 호출 비용이 응답시간에 직접 반영되었다. 수신자 1명일 때 평균 748ms였던 응답이, 5명에서 4.19s, 10명에서 6.10s로 선형에 가깝게 증가했다. RPS도 0.80 → 0.21 → 0.15로 급감하여, fan-out 시나리오에서는 사실상 운영이 불가능하다.
 
### 비동기 방식의 특성
 
수신자 수가 늘어도 HTTP 응답은 59~90ms로 안정적이었다. API는 DB 저장만 하고 즉시 반환하므로, 외부 API 지연과 응답시간이 완전히 분리된다. 대신 외부 호출 비용은 WORK Queue backlog로 이동하여, 수신자 10명 기준 Queue Max가 1,515까지 쌓였다.
 
---
 
## 7. Grafana 모니터링 비교
 
### HTTP 응답시간 (수신자 10명)
 
| | sync | async |
|---|---:|---:|
|  | <img width="700" height="149" alt="스크린샷 2026-03-18 10 10 53" src="https://github.com/user-attachments/assets/114a5461-3d6b-4bae-8ae9-efe58cbe1181" /> | <img width="700" height="149" alt="스크린샷 2026-03-18 10 11 29" src="https://github.com/user-attachments/assets/113ca004-a6da-4800-9d9c-b248ad1a9956" /> |


 
### WORK Queue Depth (수신자 10명)
 
| | sync | async |
|---|---:|---:|
|  |<img width="780" height="299" alt="스크린샷 2026-03-18 10 17 51" src="https://github.com/user-attachments/assets/9616779b-0dbd-4ea3-887c-48c3059b78ac" /> | <img width="784" height="298" alt="스크린샷 2026-03-18 10 17 59" src="https://github.com/user-attachments/assets/84c05f93-d1ab-48b9-b8af-5a0d26880f73" /> |
 




 
### App CPU 사용률 (수신자 10명)
 
| 지표 | sync | async |
|---|---:|---:|
|  |<img width="524" height="299" alt="스크린샷 2026-03-18 10 22 40" src="https://github.com/user-attachments/assets/9c736cde-c46b-4d75-bedd-b84a87476f9e" /> | <img width="519" height="297" alt="스크린샷 2026-03-18 10 22 48" src="https://github.com/user-attachments/assets/33b11aa3-9a82-4dde-ae60-dad7d0a6fbd9" /> |
 
## 8. 요약
 
### 시스템 리소스
 
두 방식 모두 GC pause와 Hikari Pending은 병목 신호가 아니었다. 비동기 방식에서 CPU가 더 높게 나타난 것은 Consumer가 백그라운드에서 외부 API를 호출하면서 발생한 부하다. 차이의 본질은 리소스 부족이 아니라, 외부 호출 비용이 어디에서 발현되느냐(사용자 응답 vs 후단 큐)의 차이였다.
 
| 관점 | 동기 | 비동기 |
|---|---|---|
| 사용자 응답 | 수신자 수에 비례하여 악화 | 수신자 수와 무관, 안정적 |
| 비용 발현 위치 | HTTP 응답시간 | WORK Queue backlog |
| 운영 과제 | API 서버 스케일아웃 | 후단 소비 속도 관리 (Consumer 튜닝) |