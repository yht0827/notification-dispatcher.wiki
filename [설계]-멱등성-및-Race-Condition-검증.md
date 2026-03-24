# 멱등성 및 동시 중복 요청 검증

동일 `(clientId, idempotencyKey)` 요청이 동시에 진입하면, 두 요청이 모두 "그룹 없음"을 확인하고 생성을 시도한다. DB 유니크 제약으로 하나만 성공하지만, 실패한 쪽도 예외 없이 동일한 `groupId`를 반환해야 한다.

## 결론

| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | 성공 2, 예외 0 |
| 경쟁 패자 응답 | 예외 종료 | 기존 groupId 정상 반환 |
| 최종 notification_group | 1 | 1 |
| 대량 경쟁 (N=50) | 미검증 | 50 / 0, 그룹 1건 수렴 |

## 테스트 환경

| 항목 | 값 |
|---|---|
| 실행 방식 | 통합 테스트 (Testcontainers) |
| 인프라 | MySQL, Redis, RabbitMQ |
| MySQL isolation level | REPEATABLE READ (InnoDB 기본값) |
| 동시 요청 제어 | `CountDownLatch`로 동시 출발 보장 |
| 요청 구성 | 동일 `(clientId, idempotencyKey)`, receiver 2명 |

---

## 보정 흐름

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#f0f4ff", "primaryBorderColor": "#4a6cf7", "primaryTextColor": "#1a1a2e", "lineColor": "#6b7280", "fontSize": "14px"}}}%%
sequenceDiagram
    participant A as Request A (승자)
    participant B as Request B (패자)
    participant DB as DB

    par 동시 진입 — 둘 다 "그룹 없음" 확인
        A->>DB: lookup group by key → 없음
    and
        B->>DB: lookup group by key → 없음
    end

    A->>DB: insert group → 성공
    B->>DB: insert group → unique constraint error

    Note over B,DB: 보정: 새 트랜잭션에서 기존 그룹 재조회
    B->>DB: re-read group by same key
    DB-->>B: existing groupId

    A-->>A: success(groupId)
    B-->>B: success(same groupId)
```

---

## 핵심 구현

```java
// 1. 기존 그룹 조회
Optional<NotificationCommandResult> existing = findExistingResult(clientId, idempotencyKey);
if (existing.isPresent()) return existing.get();

// 2. 없으면 생성 시도
try {
    return notificationWriteExecutor.createAndPublish(command, idempotencyKey);
} catch (DataIntegrityViolationException e) {
    // 3. unique constraint 충돌 → REQUIRES_NEW 트랜잭션에서 재조회
    return recoverExistingResult(clientId, idempotencyKey).orElseThrow(() -> e);
}
```

```java
// REQUIRES_NEW: 완전히 새 트랜잭션을 열어 재조회
@Transactional(propagation = Propagation.REQUIRES_NEW)
public Optional<NotificationCommandResult> findExistingResultAfterCollision(...) { ... }
```

`DataIntegrityViolationException` 발생 시 패자의 트랜잭션은 rollback-only 상태로 마킹된다. 같은 트랜잭션 안에서 재조회하면 `TransactionSystemException`이 발생하므로, `REQUIRES_NEW`로 새 트랜잭션을 열어야 승자가 커밋한 row를 읽을 수 있다.

DB 유니크 제약을 최종 보호 장치로 사용하고, 경쟁 패자를 예외로 끝내지 않고 정상 멱등 응답으로 전환하는 것이 설계 의도다.

---

## 확장 검증 결과

동일 요청 N개를 동시에 보내는 경우.

| N | 성공 / 예외 | notification_group | notification / outbox |
|---|---:|---:|---:|
| 10 | 10 / 0 | 1 | 2 / 2 |
| 20 | 20 / 0 | 1 | 2 / 2 |
| 50 | 50 / 0 | 1 | 2 / 2 |
