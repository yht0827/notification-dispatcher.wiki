# 멱등성 및 Race Condition 검증

## 1. 개요
 
동일 `(clientId, idempotencyKey)` 요청이 동시에 진입했을 때, 중복 그룹 생성을 방지하면서도 race loser가 정상 응답을 받을 수 있는지 검증한다. 단순히 DB 제약으로 중복을 막는 것을 넘어, API 레벨에서 양쪽 호출 모두 동일한 `groupId`를 반환하는 race-friendly idempotency까지 확인한다.
 
## 2. 결론
 
| 항목 | 값 |
|---|---|
| 현재 상태 | DB hard guard + API 레벨 race-friendly idempotency 확보 |
| 핵심 메커니즘 | DB unique 제약으로 중복 생성 차단 + loser가 기존 groupId를 재조회해 정상 반환 |
| 검증 범위 | 2-way race부터 50-way race까지 모두 성공, 예외 0, 그룹 1건 수렴 확인 |
| 전제 조건 | MySQL `REPEATABLE READ` (InnoDB 기본값). loser의 재조회는 winner 커밋 이후 새 트랜잭션에서 실행되므로 가시성 확보됨 |
 
## 3. 테스트 환경
 
| 항목 | 값 |
|---|---|
| 실행 방식 | 통합 테스트 (Testcontainers) |
| 인프라 | MySQL, Redis, RabbitMQ |
| MySQL isolation level | REPEATABLE READ (InnoDB 기본값) |
| 동시 요청 제어 | `CountDownLatch`로 동시 출발 보장 |
| 요청 구성 | 동일 `(clientId, idempotencyKey)`, receiver 2명 |
 
## 4. 검증 시나리오
 
동일 `(clientId, idempotencyKey)` 요청 2개를 동시에 진입시켜, 둘 다 lookup을 통과한 뒤 생성 단계에서 경쟁시킨다.
 
`CountDownLatch`로 두 스레드가 동시에 출발하도록 보장한다. 각 스레드는 독립된 트랜잭션으로 진입하고, lookup을 통과한 시점부터 insert 단계에서 경쟁이 발생한다. "lookup은 둘 다 통과, insert는 하나만 성공"하는 race condition을 재현한다.
 
---
 
## 5. 보정 전 — Race 결과
 
### 5.1 흐름
 
```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as NotificationCommandService
    participant DB as DB
 
    par 동시 진입
        A->>S: request(clientId, idempotencyKey)
    and
        B->>S: request(clientId, idempotencyKey)
    end
 
    par lookup (둘 다 통과)
        S->>DB: lookup group by key
        DB-->>S: 없음 (A)
    and
        S->>DB: lookup group by key
        DB-->>S: 없음 (B)
    end
 
    A->>DB: insert group
    DB-->>A: 성공
    B->>DB: insert group
    DB-->>B: unique constraint error
 
    A-->>A: success(groupId)
    B-->>B: exception
```
 
### 5.2 결과
 
| 항목 | 결과 |
|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 |
| 최종 notification_group | 1 |
| 최종 notification / outbox | 2 / 2 |
 
**해석:** DB 유니크 인덱스 덕분에 중복 그룹 생성 자체는 막혔다. 하지만 race loser는 기존 그룹을 재조회하지 못하고 예외로 종료한다. DB hard guard는 있으나 API 레벨 replay 친화성은 부족한 상태다.
 
---
 
## 6. 보정 내용
 
### 6.1 변경 사항
 
- `NotificationCommandService.request()`를 명시 트랜잭션 경계(`TransactionTemplate`)로 변경
- 생성 경로에서 `DataIntegrityViolationException` 발생 시 동일 `(clientId, idempotencyKey)`를 재조회해 기존 `groupId`를 반환
 
### 6.2 왜 별도 트랜잭션인가
 
Loser의 원래 트랜잭션은 `DataIntegrityViolationException` 발생 시점에 롤백 마킹된 상태다. 같은 트랜잭션 안에서 재조회하면 Spring이 `TransactionSystemException`을 던지면서 실패한다. 새 트랜잭션(`TransactionTemplate`으로 별도 실행)에서 재조회해야 winner가 커밋한 row를 읽을 수 있다. 이것이 생성 경로를 `writeTransactionTemplate.execute()`로 감싼 이유다.
 
### 6.3 핵심 코드
 
```java
// 1. 먼저 기존 그룹 조회 (일반적인 멱등 처리)
Optional existing = findExistingResult(clientId, idempotencyKey);
if (existing.isPresent()) {
    return existing.get();
}
 
// 2. 없으면 생성 시도 — race 발생 가능 구간
try {
    return writeTransactionTemplate.execute(status -> createAndPublish(command, idempotencyKey));
} catch (DataIntegrityViolationException e) {
    // 3. unique constraint 충돌 → winner가 만든 그룹을 재조회해 반환
    return findExistingResult(clientId, idempotencyKey)
        .orElseThrow(() -> e);
}
```
 
### 6.4 설계 의도
 
- Winner가 생성한 그룹을 loser도 공유한다. Loser를 예외로 끝내지 않고 정상 멱등 응답으로 전환한다.
- Loser는 기존 groupId만 반환하고, notification·outbox 등 하위 리소스 생성은 스킵한다. 동일한 `(clientId, idempotencyKey)`이므로 winner가 이미 생성한 하위 리소스를 중복 생성할 이유가 없다.
 
### 6.5 재조회 실패 케이스
 
`orElseThrow(() -> e)`는 재조회에서 기존 그룹을 찾지 못했을 때 원래 예외를 그대로 던진다.
 
- **Winner 트랜잭션 미커밋 상태:** 이론적으로는 가능하나, 현재 구조에서 loser가 `DataIntegrityViolationException`을 받는 시점은 winner의 insert가 커밋된 이후다. InnoDB의 unique constraint 검사는 커밋된 row에 대해 동작하므로, 재조회 시점에 winner의 row는 이미 가시적이다.
- **Winner 트랜잭션 롤백:** Winner가 insert 후 후속 로직에서 실패하여 롤백되면, unique constraint error 자체가 발생하지 않으므로 이 경로에 도달하지 않는다.
- **결론:** 정상적인 운영 조건에서 `orElseThrow` 분기에 도달할 가능성은 사실상 없다. 방어 코드로 유지한다.
 
---
 
## 7. 보정 후 — 재검증 결과
 
### 7.1 흐름
 
```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as NotificationCommandService
    participant DB as DB
 
    par 동시 진입
        A->>S: request(clientId, idempotencyKey)
    and
        B->>S: request(clientId, idempotencyKey)
    end
 
    par lookup (둘 다 통과)
        S->>DB: lookup group by key
        DB-->>S: 없음 (A)
    and
        S->>DB: lookup group by key
        DB-->>S: 없음 (B)
    end
 
    A->>DB: insert group
    DB-->>A: 성공
    B->>DB: insert group
    DB-->>B: unique constraint error
 
    Note over B,DB: 보정: loser가 기존 그룹을 재조회
    B->>DB: re-read group by same key
    DB-->>B: existing groupId
 
    A-->>A: success(groupId)
    B-->>B: success(same groupId)
```
 
### 7.2 결과
 
| 항목 | 결과 |
|---|---|
| 동시 요청 결과 | 성공 2, 예외 0 |
| 반환 groupId | 두 호출 모두 동일 |
| 최종 notification_group | 1 |
| 최종 notification / outbox | 2 / 2 |
 
**해석:** DB unique 제약이 중복 생성을 막고, race loser도 기존 그룹을 재조회해 동일 `groupId`를 정상 반환한다. API 레벨 race-friendly idempotency가 확보된 상태다.
 
---
 
## 8. 대량 경쟁 확대 (N=10 / 20 / 50)
 
| 동시 요청 수 | 성공 / 예외 | 반환 groupId | notification_group | notification / outbox |
|---:|---|---|---:|---:|
| 10 | 10 / 0 | 모두 동일 | 1 | 2 / 2 |
| 20 | 20 / 0 | 모두 동일 | 1 | 2 / 2 |
| 50 | 50 / 0 | 모두 동일 | 1 | 2 / 2 |
 
**해석:** 2-way race뿐 아니라 50-way 고경쟁에서도 결과가 1개의 그룹으로 수렴한다. notification/outbox가 모든 케이스에서 2/2인 이유는 winner만 하위 리소스를 생성하고, loser들은 기존 groupId를 반환만 하기 때문이다 (6.3절 참조).
 
---
 
## 9. 보정 전후 요약
 
| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | 성공 2, 예외 0 |
| Loser 응답 | 예외 종료 | 기존 groupId 정상 반환 |
| 최종 notification_group | 1 | 1 |
| 최종 notification / outbox | 2 / 2 | 2 / 2 |
| 대량 경쟁 (N=50) | 미검증 | 50 / 0, 그룹 1건 수렴 |
| 판정 | DB hard guard만 있음 | DB hard guard + race-friendly recovery |



1. ❗ 가장 중요한 리스크: “double create” 가능성 설명 없음

현재 구조:

lookup → insert → unique constraint → catch → re-read

👉 문제:

lookup → insert 사이에 race 발생 (TOCTOU)

👉 이건 알고 있고 처리도 했는데
명시적으로 위험을 정의 안 했음

반드시 추가해야 할 한 줄
본 구조는 TOCTOU race를 허용하되,
DB unique constraint를 최종 보호 장치로 사용한다.

👉 이거 없으면 설계 의도를 읽는 사람이 직접 추론해야 함

2. ❗ isolation level 설명이 살짝 위험함 (중요)

지금:

REPEATABLE READ에서 loser 재조회는 가시성 확보됨

👉 이거는 “절반만 맞는 설명”

정확히는

같은 트랜잭션 → 안 보임 (RR snapshot)

새 트랜잭션 → 보임

👉 핵심은 isolation이 아니라:

“새 트랜잭션이라서 보인다”

수정 추천
가시성은 isolation level 때문이 아니라,
loser가 새 트랜잭션에서 재조회하기 때문에 확보된다.

👉 이거 틀리면 DB 이해도 의심받을 수 있음

3. ❗ unique constraint 타이밍 설명 과신 (위험)

지금:

unique constraint는 커밋된 row 기준
→ loser 시점엔 이미 visible

👉 이건 약간 위험한 단정

실제로는

InnoDB:

insert 시점에도 충돌 감지 가능

commit timing에 따라 blocking 발생 가능

👉 즉:

항상 “커밋 이후”라고 단정하면 안 됨

안전한 표현
unique constraint 충돌은 insert 시점에서 감지되며,
일반적으로 winner의 row는 재조회 시점에 가시적이다.

👉 과한 확정 표현만 피하면 됨