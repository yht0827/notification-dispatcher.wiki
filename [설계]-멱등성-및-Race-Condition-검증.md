# 멱등성 및 동시 중복 요청 검증

동일 `(clientId, idempotencyKey)` 요청이 중복으로 들어오면 새 그룹을 만들지 않고 기존 `groupId`를 반환한다. 요청이 동시에 진입하는 Race Condition에서도 예외 없이 동일한 `groupId`를 반환해야 한다.

## 멱등성 키 구조

클라이언트가 요청 시 `idempotencyKey`를 직접 전달한다. 서버는 `(clientId, idempotencyKey)` 조합에 DB 유니크 제약을 걸어 중복 생성을 막는다.

```sql
-- notification_group 테이블
idempotency_key VARCHAR(255) NULL

CREATE UNIQUE INDEX idx_notification_group_client_idempotency_key
    ON notification_group (client_id, idempotency_key);
```

| 상황 | 동작 |
|---|---|
| `idempotencyKey` 있음 | 동일 키로 재요청 시 기존 `groupId` 반환 |
| `idempotencyKey` 없음 (null/blank) | 멱등성 미적용 — 항상 새 그룹 생성 |

`null`이 여러 개여도 유니크 제약이 충돌하지 않는 이유는 MySQL이 UNIQUE INDEX에서 NULL을 서로 다른 값으로 취급하기 때문이다.

서버에서는 전달받은 키를 `trim()` 처리하고 blank면 `null`로 정규화한 뒤 저장한다.

---

## 결론

| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | 성공 2, 예외 0 |
| 경쟁 패자 응답 | 예외 종료 | 기존 groupId 정상 반환 |
| 최종 notification_group | 1 | 1 |

---

## 처리 흐름

### 전체 흐름

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#f0f4ff", "primaryBorderColor": "#4a6cf7", "primaryTextColor": "#1a1a2e", "lineColor": "#6b7280", "fontSize": "14px"}}}%%
flowchart TD
    A[요청 수신] --> B{기존 그룹 조회}
    B -- 있음 --> C[기존 groupId 반환]
    B -- 없음 --> D[그룹 생성 시도]
    D -- 성공 --> E[새 groupId 반환]
    D -- "DataIntegrityViolationException\n(unique constraint 충돌)" --> F["REQUIRES_NEW 트랜잭션으로 재조회"]
    F --> G[기존 groupId 반환]
```

### Race Condition 시나리오

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#f0f4ff", "primaryBorderColor": "#4a6cf7", "primaryTextColor": "#1a1a2e", "lineColor": "#6b7280", "fontSize": "14px"}}}%%
sequenceDiagram
    participant A as Request A (승자)
    participant B as Request B (패자)
    participant DB as DB

    par 동시 진입 — 둘 다 "그룹 없음" 확인
        A->>DB: lookup → 없음
    and
        B->>DB: lookup → 없음
    end

    A->>DB: insert group → 성공
    B->>DB: insert group → unique constraint error

    Note over B: rollback-only 상태
    Note over B,DB: REQUIRES_NEW 트랜잭션에서 재조회

    B->>DB: re-read by same key
    DB-->>B: existing groupId

    A-->>A: success(groupId)
    B-->>B: success(same groupId)
```

---

## 핵심 구현

```java
// NotificationWriteService
Optional<NotificationCommandResult> existing = findExistingResult(clientId, idempotencyKey);
if (existing.isPresent()) return existing.get(); // 일반 중복

try {
    return notificationWriteExecutor.createAndPublish(command, idempotencyKey);
} catch (DataIntegrityViolationException e) {
    // Race Condition 보정: REQUIRES_NEW 트랜잭션에서 재조회
    return recoverExistingResult(clientId, idempotencyKey).orElseThrow(() -> e);
}
```

```java
// NotificationIdempotencyLookupService
@Transactional(propagation = Propagation.REQUIRES_NEW)
public Optional<NotificationCommandResult> findExistingResultAfterCollision(...) { ... }
```

**왜 `REQUIRES_NEW`인가**

`DataIntegrityViolationException` 발생 시점에 패자의 트랜잭션은 rollback-only로 마킹된다. 같은 트랜잭션에서 재조회하면 `TransactionSystemException`이 발생하므로, `REQUIRES_NEW`로 완전히 새 트랜잭션을 열어야 승자가 커밋한 row를 읽을 수 있다.

---

## 검증 결과

| 항목 | 값 |
|---|---|
| 실행 방식 | 통합 테스트 (Testcontainers) |
| MySQL isolation level | REPEATABLE READ (InnoDB 기본값) |
| 동시 요청 제어 | `CountDownLatch`로 동시 출발 보장 |

동일 요청 N개를 동시에 보낸 결과.

| N | 성공 / 예외 | notification_group | notification / outbox |
|---|---:|---:|---:|
| 2 | 2 / 0 | 1 | 2 / 2 |
| 10 | 10 / 0 | 1 | 2 / 2 |
| 20 | 20 / 0 | 1 | 2 / 2 |
| 50 | 50 / 0 | 1 | 2 / 2 |
