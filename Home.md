## 프로젝트 개요

### 해결하는 문제

> "order-service, payment-service 등 여러 서비스에서 알림 발송 로직이 중복 구현되고 있었다. 이를 단일 알림 전송 서비스로 통합해 일관된 재시도/상태 추적/채널 관리를 제공한다."

### 주요 기능

| 기능 | 설명 |
|------|------|
| 알림 발송 | EMAIL / SMS / KAKAO 채널 지원, 단건 및 대량 발송 |
| 비동기 파이프라인 | Transactional Outbox → RabbitMQ WORK 큐 |
| 재시도 | WAIT 큐 TTL + DLX 라우팅 기반 지수 백오프 |
| 중복 방지 | 멱등성 키 (요청 레벨) + Redis 분산 락 (처리 레벨) |
| 읽음 처리 | 개별 / 그룹 단위 읽음 처리 |
| 아카이빙 | 7일 경과 알림 월별 파티션 archive 테이블로 이관 |

### 연관 서비스

| 서비스 | 관계 | 비고 |
|--------|------|------|
| `order-service` | 알림 발송 요청 클라이언트 | - |
| `mock-api` | 채널 발송 외부 API Mock | 로컬/테스트 환경 |

---

## 아키텍처 결정 기록 (ADR)

### ADR-001 · Transactional Outbox 패턴 채택

**배경:** 알림 저장 후 RabbitMQ 발행 실패 시 메시지 유실 위험이 있었다.

**결정:** 동일 트랜잭션에 `outbox` 테이블을 함께 저장하고, `OutboxPoller`가 PENDING outbox를 폴링해 WORK 큐로 발행한다.

**결과:** 알림 저장 성공 = Outbox 존재 보장. Poller가 실패한 발행을 다음 주기에 재시도하므로 at-least-once 전달 보장.

---

### ADR-002 · Redis 캐시를 발송 경로에 적용하지 않음

**배경:** 발송 경로에 캐시를 도입해 DB 조회를 줄이는 방안을 검토했다.

**결정:** 적용하지 않는다.

**이유:**
- `Notification`은 발송 과정에서 `PENDING → SENDING → SENT/FAILED` 로 상태가 계속 바뀐다.
- `@Version` 낙관적 락을 사용하므로 캐시 데이터와 DB 버전이 어긋나면 충돌이 발생한다.
- 캐시 무효화 타이밍을 정확히 맞추기 어렵다.

**대안:** 종결 상태(SENT/FAILED/CANCELED)가 확정된 알림에 한해 조회 경로에서 캐싱한다.

---

### ADR-003 · 읽음 상태를 별도 테이블(notification_read_status)로 분리

**배경:** `notification` 엔티티에 `is_read` / `read_at` 컬럼을 추가하는 방안을 검토했다.

**결정:** 별도 테이블 `notification_read_status`로 분리한다.

**이유:**
- `Notification`이 종결 상태가 되면 이후 불변이므로 캐싱이 가능하다. `is_read`를 엔티티에 추가하면 읽음 처리마다 캐시 무효화가 필요하다.
- 읽음 여부는 표시 관심사(UI), 발송 결과는 도메인 관심사로 분리가 자연스럽다.

---

### ADR-004 · 아카이브 동일 DB + 월별 RANGE 파티션

**배경:** 7일 이상 경과한 알림의 보관/삭제 전략을 결정해야 했다. S3 Export, 별도 DB, 동일 DB 파티셔닝을 검토했다.

**결정:** 동일 DB, 월별 RANGE 파티션 (`YEAR * 100 + MONTH`) archive 테이블.

**이유:**
- S3 Export: 운영 편의성은 좋지만 감사/조회 도구가 별도 필요하다.
- 별도 DB: 운영 복잡도가 크게 증가한다.
- 동일 DB 파티션: `DROP PARTITION`으로 월 단위 삭제가 `DELETE` 대비 수백 배 빠르고, 운영 복잡도가 낮다.

---

### ADR-005 · 단건/배치 컨슈머 스위치

**배경:** 처리량 향상을 위해 RabbitMQ 메시지를 배치로 소비하는 방식을 검토했다.

**결정:** `batch-listener-enabled` 설정으로 `RabbitMQConsumer` (단건) / `RabbitMQBatchConsumer` (배치)를 전환 가능하게 구현한다.

**이유:** 두 컨슈머 모두 `MessageProcessOrchestrator`를 통해 동일한 처리 로직을 공유하므로 전환 비용이 없다. 운영 환경에 따라 처리량 조정이 가능하다.

---

## 개발 가이드

### 환경 설정

```bash
# 인프라 기동 (MySQL + Redis + RabbitMQ)
make up

# 앱 실행
make run

# 전체 (인프라 + 모니터링)
make up-all
```

필수 환경변수

| 변수 | 설명 |
|------|------|
| `DB_URL` | MySQL JDBC URL |
| `DB_USERNAME` | DB 사용자 |
| `DB_PASSWORD` | DB 비밀번호 |
| `REDIS_HOST` | Redis 호스트 |
| `REDIS_PORT` | Redis 포트 |

### 새 채널 추가 방법

1. `ChannelType` enum에 채널 값 추가
2. `ChannelSender` 인터페이스 구현체 생성 (`@Component`)
3. `ChannelSenderFactory`에 자동 등록됨 (registry 패턴)

### 모듈 의존 방향

```
api → application → domain
infrastructure → application → domain
app → (all)
```

- `domain`은 어떤 모듈도 의존하지 않는다.
- `application`은 `infrastructure`를 모른다 (Port/Adapter 분리).

---

## 운영 런북

### DLQ 메시지 처리

```bash
# DLQ 메시지 확인 (RabbitMQ Management UI)
http://localhost:15672  # guest/guest
# Queues → notification.dlq → Get Messages
```

| 상황 | 조치 |
|------|------|
| 일시적 외부 API 장애 | 장애 복구 후 DLQ 메시지를 WORK 큐로 재발행 |
| 코드 버그로 인한 실패 | 수정 배포 후 재발행 |
| 영구 실패 | 수동 확인 후 폐기 |

### Archive 파티션 관리

- 앱 시작 시 `NotificationArchiveStartupRunner`가 다음 달 파티션 자동 생성
- 오래된 파티션 수동 삭제:

```sql
ALTER TABLE notification_archive DROP PARTITION p202601;
ALTER TABLE notification_group_archive DROP PARTITION p202601;
ALTER TABLE notification_read_status_archive DROP PARTITION p202601;
```

### 배치 컨슈머 전환

```yaml
# application.yml
notification:
  rabbitmq:
    batch-listener-enabled: true   # 배치 모드
    # batch-listener-enabled: false  # 단건 모드 (기본)
```

전환 후 앱 재시작 필요.

---

## 성능 테스트 결과

> 상세 결과: [인덱스 벤치마크](../index.md) | [results/](../results/)

### 주요 튜닝 히스토리

---

## 트러블슈팅

### Q. 알림이 DLQ에 쌓이는데 이유를 모르겠다

`NotificationDeadLetterPayload.reason` 필드 확인. DLQ 메시지에 실패 사유가 포함된다.

### Q. 동일 알림이 두 번 발송됐다

Redis 분산 락 TTL 확인 (`dispatch-lock:{notificationId}`). TTL이 너무 짧으면 재시도 중 락이 만료되어 중복 처리될 수 있다.

### Q. OutboxPoller가 메시지를 발행하지 않는다

1. `outbox` 테이블에 PENDING 건 존재 여부 확인
2. RabbitMQ 연결 상태 확인
3. `outbox.poll-interval-millis` 설정 확인

### Q. Archive 배치가 실행되지 않는다

`archive.cron-expression` 설정 확인. 기본값은 매일 새벽 2시 (`0 0 2 * * *`).
