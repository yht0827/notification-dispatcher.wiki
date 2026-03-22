# 멱등성 및 동시 중복 요청 검증

## 1. 개요

동일 `(clientId, idempotencyKey)` 요청이 동시에 진입했을 때, 중복 그룹 생성을 방지하면서 두 호출 모두 동일한 `groupId`를 정상 반환하는지 검증한다.

두 요청이 거의 동시에 들어오면 둘 다 "그룹 없음"을 확인하고 생성을 시도한다. DB 유니크 제약으로 하나만 성공하지만, 실패한 쪽도 예외 없이 기존 그룹을 반환해야 한다.

## 2. 결론

| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | 성공 2, 예외 0 |
| 경쟁 패자 응답 | 예외 종료 | 기존 groupId 정상 반환 |
| 최종 notification_group | 1 | 1 |
| 대량 경쟁 (N=50) | 미검증 | 50 / 0, 그룹 1건 수렴 |
| 판정 | DB 중복 차단만 있음 | DB 중복 차단 + 정상 멱등 응답 확보 |

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 실행 방식 | 통합 테스트 (Testcontainers) |
| 인프라 | MySQL, Redis, RabbitMQ |
| MySQL isolation level | REPEATABLE READ (InnoDB 기본값) |
| 동시 요청 제어 | `CountDownLatch`로 동시 출발 보장 |
| 요청 구성 | 동일 `(clientId, idempotencyKey)`, receiver 2명 |

---

## 4. 보정 흐름

```mermaid
sequenceDiagram
    participant A as Request A (경쟁 승자)
    participant B as Request B (경쟁 패자)
    participant S as NotificationCommandService
    participant DB as DB

    par 동시 진입
        A->>S: request(clientId, idempotencyKey)
    and
        B->>S: request(clientId, idempotencyKey)
    end

    par 조회 (둘 다 "없음" 확인)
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

    Note over B,DB: 보정: 경쟁 패자가 기존 그룹을 새 트랜잭션에서 재조회
    B->>DB: re-read group by same key
    DB-->>B: existing groupId

    A-->>A: success(groupId)
    B-->>B: success(same groupId)
```

---

## 5. 핵심 구현

### 5.1 코드

```java
// 1. 기존 그룹 조회 (일반적인 멱등 처리)
Optional<NotificationGroupResponse> existing = findExistingResult(clientId, idempotencyKey);
if (existing.isPresent()) {
    return existing.get();
}

// 2. 없으면 생성 시도 — 동시 요청 경쟁 발생 가능 구간
try {
    return writeTransactionTemplate.execute(status -> createAndPublish(command, idempotencyKey));
} catch (DataIntegrityViolationException e) {
    // 3. unique constraint 충돌 → 경쟁 승자가 만든 그룹을 재조회해 반환
    return findExistingResult(clientId, idempotencyKey)
        .orElseThrow(() -> e);
}
```

### 5.2 왜 새 트랜잭션에서 재조회하는가

`DataIntegrityViolationException`이 발생한 시점에 경쟁 패자의 트랜잭션은 롤백 상태로 마킹된다. 같은 트랜잭션에서 재조회하면 Spring이 `TransactionSystemException`을 던진다. `writeTransactionTemplate`으로 새 트랜잭션을 열어야 경쟁 승자가 커밋한 row를 읽을 수 있다.

### 5.3 설계 의도

- DB 유니크 제약을 최종 보호 장치로 사용하고, 경쟁 패자를 예외로 끝내지 않고 정상 멱등 응답으로 전환한다.
- 경쟁 패자는 기존 `groupId`만 반환하고, 하위 리소스(notification·outbox) 생성은 스킵한다. 경쟁 승자가 이미 생성했으므로 중복 생성할 이유가 없다.
- `orElseThrow(() -> e)` — 재조회 실패 시 원래 예외를 그대로 던진다. MySQL InnoDB 특성상 패자가 `DataIntegrityViolationException`을 받는 시점은 승자의 커밋 이후이므로, 이 분기에 도달하는 것은 사실상 불가능하다. 방어 코드로만 유지한다.

---

## 6. 확장 검증

**대량 경쟁 (N=10 / 20 / 50)**: 모든 케이스에서 성공/예외 = N/0, `notification_group` 1건 수렴, `notification/outbox` = 2/2 유지.
