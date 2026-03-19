## 1. 개요
 
같은 `notificationId`에 대한 동시 처리 요청이 발생했을 때, 각 동시성 전략이 DB 정합성과 외부 전송 중복을 어떻게 제어하는지 검증한다. 단순 정합성뿐 아니라 외부 side-effect(중복 발송) 억제까지 함께 평가하는 것이 핵심이다.
 
## 2. 결론
 
| 항목 | 결론 |
|---|---|
| 운영 기준선 | **분산락 + optimistic lock** |
| 채택 이유 | 외부 발송 중복 방지, 분산 환경 적합성, 실제 2대 end-to-end 반복 검증 통과 |
| 미채택 전략 | `optimistic only` |
| 조건부 대안 | `pessimistic lock` |
 
한 줄 요약:
 
- `optimistic only`는 DB 상태는 수렴하지만 외부 발송 중복을 막지 못했다.
- `분산락 + optimistic`은 same-key, redelivery, 2대 end-to-end 반복 검증까지 모두 통과했다.
- `pessimistic`은 대안으로 유효하지만 기본값으로 바꿀 만큼의 운영 이점은 아직 확인하지 않았다.
 
## 3. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |
 
## 4. 용어
 
**Hot-key**: 동시 요청이 특정 키 하나에 과도하게 집중되는 상황.
 
- Ex) "8 attempts / 3 unique notification"이면 총 시도는 8번이지만 고유 알림은 3개뿐이라, 일부 알림에 요청이 쏠려 있는 상태다.
 
Hot-key 시나리오에서는 lock 충돌, optimistic lock 실패, DB wait, 외부 전송 중복이 한꺼번에 튀어나오기 때문에, 동시성 전략이 실제로 어디에서 한계를 보이는지 관찰하기에 좋다.
 
---
 
## 5. 전략 비교
 
| 전략 | DB 정합성 | 외부 발송 중복 방지 | 대표 결과 | 판정 |
|---|---|---|---|---|
| `optimistic only` | 수렴 | 부족 | same-key 동시 처리에서 외부 발송 `2회` | 미채택 |
| `분산락 + optimistic` | 수렴 | 가능 | same-key 동시 처리에서 외부 발송 `1회` | **현재 기준선** |
| `pessimistic` | 수렴 | 가능 | same-key 동시 처리에서 외부 발송 `1회` | 조건부 대안 |
 
### 5.1 Optimistic Only
 
```mermaid
sequenceDiagram
    participant A as Worker A
    participant B as Worker B
    participant API as 외부 API
    participant DB as DB
 
    par 동시 진입
        A->>DB: SELECT notification (version=1)
    and
        B->>DB: SELECT notification (version=1)
    end
 
    A->>API: 외부 발송 호출
    API-->>A: 성공
    B->>API: 외부 발송 호출
    API-->>B: 성공
 
    Note over A,B: 외부 발송이 이미 2회 발생
 
    A->>DB: UPDATE status=SENT (version=1→2)
    DB-->>A: 성공
    B->>DB: UPDATE status=SENT (version=1→2)
    DB-->>B: OptimisticLockException
 
    Note over DB: DB는 SENT 1건으로 수렴하지만<br/>외부 발송은 되돌릴 수 없다
```
 
| 항목 | 결과 |
|---|---|
| 동시 `dispatch` 결과 | `성공 1`, `ObjectOptimisticLockingFailureException 1` |
| 최종 DB 상태 | `SENT 1건` |
| 외부 발송 호출 수 | **2회** |
 
해석: 충돌이 트랜잭션 커밋 시점에서 늦게 드러나기 때문에, 그 전에 이미 외부 API 호출이 2회 발생한다. DB 정합성 보호에는 의미가 있지만 side-effect 중복 방지에는 부족하다.
 
### 5.2 분산락 + Optimistic
 
```mermaid
sequenceDiagram
    participant A as Worker A
    participant B as Worker B
    participant R as Redis Lock
    participant API as 외부 API
    participant DB as DB
 
    par 동시 진입
        A->>R: LOCK(notificationId)
        R-->>A: 획득 성공
    and
        B->>R: LOCK(notificationId)
        R-->>B: 획득 실패 → skip
    end
 
    A->>DB: SELECT notification
    A->>API: 외부 발송 호출
    API-->>A: 성공
    A->>DB: UPDATE status=SENT
    DB-->>A: 성공
    A->>R: UNLOCK
 
    Note over A,B: 외부 발송 1회만 발생<br/>B는 락 획득 실패로 진입조차 못함
```
 
| 항목 | 결과 |
|---|---|
| 동시 `process` 결과 | 두 호출 모두 예외 없이 종료 |
| 최종 DB 상태 | `SENT 1건` |
| 외부 발송 호출 수 | **1회** |
 
해석: 분산락이 입구에서 same-key 경쟁을 차단한다. Worker B는 락 획득에 실패하여 외부 API 호출 자체가 발생하지 않는다. Optimistic lock은 최종 정합성을 보조하는 안전망 역할을 한다.
 
### 5.3 Pessimistic
 
| 항목 | 결과 |
|---|---|
| 동시 `dispatch` 결과 | 두 호출 모두 성공 |
| 최종 DB 상태 | `SENT 1건` |
| 외부 발송 호출 수 | **1회** |
 
해석: DB 레벨 직렬화(`SELECT ... FOR UPDATE`)로 외부 발송 중복을 막는다. 다만 DB lock 비용과 분산 구조 적합성은 별도로 봐야 한다.
 
---
 
## 6. 운영안 확장 검증
 
### 6.1 Hot-Key 분포 비교
 
조건: `8 attempts / 3 unique notification`
 
| 전략 | 성공 / 예외 | 외부 발송 호출 수 | 최종 상태 |
|---|---|---:|---|
| optimistic | 성공 `3`, optimistic lock 실패 `5` | **8회** | `SENT 3건` |
| pessimistic | 성공 `8`, 예외 `0` | **3회** | `SENT 3건` |
 
해석: `optimistic only`는 시도 수만큼 외부 발송이 발생했다. `pessimistic`은 고유 notification 수만큼만 발송했다. 다만 기본값 판단은 DB lock 비용보다 현재 분산 구조 적합성을 우선했다.
 
### 6.2 Same-Key Hot-Key 확대
 
조건: 현재 운영안 `분산락 + optimistic`, 같은 `notificationId`
 
| 동시 시도 수 | 외부 발송 호출 수 | 최종 상태 | 판정 |
|---:|---:|---|---|
| 10 | **1회** | `SENT 1건` | 통과 |
| 20 | **1회** | `SENT 1건` | 통과 |
| 50 | **1회** | `SENT 1건` | 통과 |
 
해석: 경쟁 강도를 N=50까지 올려도 side-effect는 1회로 제한됐다.
 
### 6.3 Multi-Instance 시뮬레이션
 
조건: 서로 다른 `RabbitMQRecordHandler` 2개, 서로 다른 `DispatchLockManagerImpl` 2개, 동일 Redis 락 키, 동일 DB
 
| 항목 | 결과 |
|---|---|
| 동시 `process` 결과 | 두 호출 모두 예외 없이 종료 |
| 외부 발송 호출 수 | **1회** |
| 최종 DB 상태 | `SENT 1건` |
 
해석: 실제 프로세스 2개는 아니지만, 서로 다른 인스턴스가 같은 락 키를 경쟁하는 구조는 재현했다.
 
### 6.4 Redelivery / 중복 메시지 겹침
 
| 시나리오 | 결과 | 외부 발송 호출 수 | 최종 상태 |
|---|---|---:|---|
| 처리 중 redelivery | 두 번째 호출은 lock 획득 실패 후 스킵 | **1회** | `SENT 1건` |
| 성공 후 redelivery | terminal 상태 확인 후 종료 | **1회** | `SENT 1건` |
 
해석: 처리 중에는 분산락이 중복 처리를 막고, 처리 완료 후에는 terminal 상태 체크가 재발송을 막는다.
 
### 6.5 스프링 서버 2대 End-to-End 반복 검증
 
조건: Spring Boot app 2개(8080, 8082), shared MySQL/Redis/RabbitMQ, app당 concurrency=1, prefetch=1, mock ALWAYS_DELAY 3000ms, 동일 notificationId 메시지 10회 추가 publish, 5회 반복
 
| 항목 | 결과 |
|---|---|
| 성공 런 수 | **5 / 5** |
| 최종 상태 | 전 런 `SENT` |
| 외부 발송 횟수 | 전 런 **1회** |
| `app-2` 스킵 로그 중앙값 | **11회** |
| 큐 종료 상태 | 전 런 `WORK/WAIT/DLQ = 0 / 0 / 0` |
| DB 종료 상태 | 전 런 `outbox=0`, `notification=1`, `notification_group=1` |
 
---
 
## 7. 전략 전환 기준
 
### 현재 기준선 유지가 맞는 경우
 
- worker가 여러 인스턴스로 수평 확장되는 분산 환경
- Redis 기반 분산락 인프라를 이미 운영 중
- DB lock 비용보다 입구 제어가 더 유리한 구조
 
### Pessimistic 전환을 검토할 수 있는 경우
 
- 분산락 인프라를 쓰지 않거나 쓰기 어려운 환경
- same-key 충돌 비율이 매우 높고 외부 발송 중복 비용이 큰 환경
- 단일 DB 중심 구조에서 DB lock 비용을 감수할 수 있는 환경
- 사전 부하 테스트에서 DB lock wait, deadlock, 처리량 손해가 허용 범위 안인 경우