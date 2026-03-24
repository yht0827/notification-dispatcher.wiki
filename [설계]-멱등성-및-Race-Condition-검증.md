# 멱등성 및 동시 중복 요청 검증

동일 `(clientId, idempotencyKey)` 요청이 중복으로 들어오면 새 그룹을 만들지 않고 기존 `groupId`를 반환한다. 요청이 동시에 진입하는 Race Condition에서도 예외 없이 동일한 `groupId`를 반환해야 한다.

## 결론

보정 전: `DataIntegrityViolationException`을 그대로 전파. 보정 후: 예외를 잡고 기존 그룹을 재조회해 정상 반환.

| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | 성공 2, 예외 0 |
| 경쟁 패자 응답 | 예외 종료 | 기존 groupId 정상 반환 |
| 최종 notification_group | 1 | 1 |

---

## 처리 흐름

### 전체 흐름
![제목 없음-2025-08-02-1546 excalidraw](https://github.com/user-attachments/assets/6c90b3bb-3171-49b7-b604-f4ceaef51233)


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

    B->>DB: 기존 그룹 재조회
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

**왜 DB 유니크 제약을 최종 보호 장치로 쓰는가**

애플리케이션 레벨에서 "조회 후 없으면 생성" 패턴은 동시 요청에서 TOCTOU(Time-of-Check-Time-of-Use) 문제를 피할 수 없다. DB 유니크 제약은 트랜잭션 커밋 시점에 원자적으로 중복을 차단하므로, 분산 환경에서도 단 하나의 그룹 생성을 보장하는 유일한 수단이다. 애플리케이션 락(Redis 등)을 추가하면 복잡도만 높아지고 DB 제약이 있는 한 중복 생성은 어차피 불가능하다.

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
