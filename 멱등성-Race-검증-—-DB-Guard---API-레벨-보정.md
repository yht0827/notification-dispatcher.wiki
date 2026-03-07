## 1. 개요

동일 `(clientId, idempotencyKey)` 요청이 동시에 진입했을 때, 중복 그룹 생성을 방지하면서도 race loser가 정상 응답을 받을 수 있는지 검증한다. 단순히 DB 제약으로 중복을 막는 것을 넘어, API 레벨에서 양쪽 호출 모두 동일한 `groupId`를 반환하는 race-friendly idempotency까지 확인하는 것이 목표다.

## 2. 결론

| 항목 | 값 |
|---|---|
| 현재 상태 | **DB hard guard + API 레벨 race-friendly idempotency** |
| 핵심 메커니즘 | DB unique 제약으로 중복 생성 차단 + loser가 기존 groupId를 재조회해 정상 반환 |

| 항목 | 보정 전 | 보정 후 |
|---|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 | **성공 2, 예외 0** |
| Loser 응답 | 예외 종료 | **기존 groupId 정상 반환** |
| 최종 notification_group | 1 | 1 |
| 최종 notification / outbox | 2 / 2 | 2 / 2 |
| 판정 | DB hard guard만 있음 | **API 레벨 race-friendly idempotency 반영** |

차이의 핵심: 보정 전에는 중복 생성은 막았지만 loser가 실패로 끝났다. 보정 후에는 winner가 만든 그룹을 loser도 공유해 정상 응답으로 수렴한다.

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 검증 시나리오

동일 `(clientId, idempotencyKey)` 요청 2개를 동시에 진입시켜, 둘 다 lookup을 통과한 뒤 생성 단계에서 경쟁시킨다.

## 5. 보정 전 — Race 결과

### 5.1 흐름

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as NotificationCommandService
    participant DB as DB

    A->>S: request(clientId, idempotencyKey)
    B->>S: request(clientId, idempotencyKey)
    S->>DB: lookup group by key
    DB-->>S: 없음
    S->>DB: lookup group by key
    DB-->>S: 없음
    A->>S: create group + notifications + outbox
    S->>DB: insert group
    DB-->>S: 성공
    B->>S: create group + notifications + outbox
    S->>DB: insert group
    DB-->>S: unique constraint error
    S-->>A: success(groupId)
    S-->>B: exception
```

### 5.2 결과

| 항목 | 결과 |
|---|---|
| 동시 요청 결과 | 성공 1, 예외 1 |
| 최종 notification_group | 1 |
| 최종 notification / outbox | 2 / 2 |

**해석:** DB 유니크 인덱스 덕분에 중복 그룹 생성 자체는 막혔다. 하지만 race loser는 기존 그룹을 재조회하지 못하고 예외로 종료한다. DB hard guard는 있으나 API 레벨 replay 친화성은 부족한 상태다.

## 6. 보정 내용

**적용:**
- `NotificationCommandService.request()`를 명시 트랜잭션 경계로 변경
- 생성 경로에서 `DataIntegrityViolationException` 발생 시 동일 `(clientId, idempotencyKey)`를 재조회해 기존 `groupId`를 반환

**핵심 의미:** winner가 생성한 그룹을 loser도 공유한다. Loser를 예외로 끝내지 않고 정상 멱등 응답으로 전환한다.

## 7. 보정 후 — 재검증 결과

### 7.1 흐름

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as NotificationCommandService
    participant DB as DB

    A->>S: request(clientId, idempotencyKey)
    B->>S: request(clientId, idempotencyKey)
    S->>DB: lookup group by key
    DB-->>S: 없음
    S->>DB: lookup group by key
    DB-->>S: 없음
    A->>S: create group + notifications + outbox
    S->>DB: insert group
    DB-->>S: 성공
    B->>S: create group + notifications + outbox
    S->>DB: insert group
    DB-->>S: unique constraint error
    S->>DB: re-read group by same key
    DB-->>S: existing groupId
    S-->>A: success(groupId)
    S-->>B: success(same groupId)
```

### 7.2 결과

| 항목 | 결과 |
|---|---|
| 동시 요청 결과 | **성공 2, 예외 0** |
| 반환 groupId | 두 호출 모두 동일 |
| 최종 notification_group | 1 |
| 최종 notification / outbox | 2 / 2 |

**해석:** DB unique 제약이 중복 생성을 막고, race loser도 기존 그룹을 재조회해 동일 `groupId`를 정상 반환한다. API 레벨 race-friendly idempotency가 확보된 상태다.

## 8. 대량 경쟁 확대 (`N=10 / 20 / 50`)

| 동시 요청 수 | 성공 / 예외 | 반환 groupId | notification_group | notification / outbox |
|---:|---|---|---:|---:|
| 10 | **10 / 0** | 모두 동일 | 1 | 2 / 2 |
| 20 | **20 / 0** | 모두 동일 | 1 | 2 / 2 |
| 50 | **50 / 0** | 모두 동일 | 1 | 2 / 2 |

**해석:** 현재 보정 로직은 2-way race만 통과하는 수준이 아니라, 같은 `(clientId, idempotencyKey)`에 대한 고경쟁 요청에서도 결과를 1개의 그룹으로 수렴시킨다. 중요한 점은 다음 두 가지다.

- loser도 예외로 끝나지 않고 정상 응답을 받는다
- row 수가 늘어나지 않으므로 중복 생성은 발생하지 않는다

즉 현재 idempotency 구현은 **DB hard guard + race-friendly recovery**를 대량 경쟁 조건까지 확장해도 유지한다.

