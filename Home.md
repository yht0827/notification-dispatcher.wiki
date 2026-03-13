## 프로젝트 개요

> 알림 발송 요청을 비동기 파이프라인(Outbox + RabbitMQ)으로 처리하는 멀티 모듈 Spring Boot 프로젝트.

### 기술 스택

- ![Java](https://img.shields.io/badge/Java-17-007396?logo=java)
- ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.2-6DB33F?logo=spring%20boot&logoColor=6DB33F)
- ![MySQL](https://img.shields.io/badge/MySQL-8.0.32-4479A1?logo=mysql&logoColor=4479A1)
- ![Redis](https://img.shields.io/badge/Redis-7.2.4-DC382D?logo=redis&logoColor=white)
- ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.13.0-FF6600?logo=rabbitmq&logoColor=white)
- ![Gradle](https://img.shields.io/badge/Gradle-8.5-02303A?logo=gradle&logoColor=02303A)
- ![JUnit](https://img.shields.io/badge/JUnit-5-25A162?logo=junit&logoColor=white)
- ![JaCoCo](https://img.shields.io/badge/JaCoCo-_-FF4088)
- ![Docker](https://img.shields.io/badge/Docker-24.0.2-2496ED?logo=docker&logoColor=white)

### 문서

|  | 문서 | 설명 |
|---|------|------|
| 01 | [요구사항 정의](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98) | API 명세, 상태 전이, 비동기 처리 규칙 |
| 02 | [시퀀스 다이어그램](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%8B%9C%ED%80%80%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8) | 주요 런타임 흐름 (발송/읽음/아카이브) |
| 03 | [클래스 다이어그램](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8) | 계층 구조 및 핵심 클래스 관계 |
| 04 | [ERD](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-ERD-(Entity-Relationship-Diagram)) | 테이블 설계 및 파티션 구조 |
| 05 | [아키텍처 결정](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B2%B0%EC%A0%95) | 아키텍처 선택 이유|
| 06 | [성능 개선](https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0) | 성능 개선 수치 |
| 07 | [테스트](https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%85%8C%EC%8A%A4%ED%8A%B8%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5-%EB%B0%8F-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%AA%A9%ED%91%9C) | 테스트 전략 및 커버리지 |

### 시스템 아키텍처

![시스템 아키텍처](https://github.com/user-attachments/assets/d99325d2-77d7-4f59-9027-0aecbf125407)

### 비동기 발송 파이프라인

![비동기 발송 파이프라인](https://github.com/user-attachments/assets/71f86aa4-65ba-48b5-9f4d-fff42b2fa5f1)



### 구현 목적

실시간성보다 **신뢰성**이 중요한 알림 발송 도메인에서, 세 가지 문제를 해결하는 것이 목표다.

1. **유실 없는 발송**: 알림 저장 성공 = 발송 시도 보장
2. **중복 발송 방지**: 재시도·장애복구 상황에서도 외부 API는 1회만 호출
3. **조회 성능 확보**: 발송 처리량이 늘어도 조회 응답시간이 급격히 늘어나지 않도록

## 운영 런북

### DLQ 메시지 처리

```bash
# RabbitMQ Management UI
http://localhost:15672  # guest/guest
# Queues → notification.dlq → Get Messages
```

| 상황 | 조치 |
|------|------|
| 일시적 외부 API 장애 | 장애 복구 후 DLQ 메시지를 WORK 큐로 재발행 |
| 코드 버그로 인한 실패 | 수정 배포 후 재발행 |
| 영구 실패 | 수동 확인 후 폐기 |

### Archive 파티션 관리

파티션은 `NotificationArchiveScheduler`가 자동으로 관리한다.

| 스케줄 | 작업 |
|--------|------|
| 매일 00:00 (`archive.cron`) | 만료 알림 archive 테이블로 이관 |
| 매월 1일 00:05 (`archive.partition-cron`) | 다음 달 파티션 생성 + 12개월 초과 파티션 DROP |

파티션 DROP 순서: S3 export → `DROP PARTITION`.
수동으로 파티션을 DROP해야 할 경우:

```sql
ALTER TABLE notification_archive DROP PARTITION p202601;
ALTER TABLE notification_group_archive DROP PARTITION p202601;
ALTER TABLE notification_read_status_archive DROP PARTITION p202601;
```

### Outbox 적체 대응

`outbox` 테이블에 PENDING 건이 계속 쌓이면 Poller가 발행을 못 따라가고 있거나 RabbitMQ 연결에 문제가 있는 것이다.

```sql
-- PENDING 건수 및 가장 오래된 항목 확인
SELECT status, COUNT(*) AS cnt, MIN(created_at) AS oldest
FROM outbox
GROUP BY status;
```

| 상황 | 원인 | 조치 |
|------|------|------|
| PENDING 건수가 계속 증가 | RabbitMQ 연결 불량 | RabbitMQ Management UI에서 연결 상태 확인 |
| PENDING 건수가 일정 수준에서 유지 | Poller 처리 속도 < 발송 속도 | `outbox.batch-size` 상향 또는 인스턴스 증설 |
| 특정 시점 이후 급증 | 배포 직후 앱 재시작 지연 | 로그 확인 후 Poller 정상 동작 대기 |

### WAIT 큐 적체 대응

WAIT 큐(`notification.wait`) 메시지가 줄지 않으면 외부 API가 지속적으로 실패하고 있거나 재시도 지연이 너무 긴 것이다.

```bash
# RabbitMQ Management UI
http://localhost:15672
# Queues → notification.wait → Messages 확인
# Queues → notification.dlq → Messages 확인 (max-retry 도달 건)
```

| 상황 | 조치 |
|------|------|
| 외부 API 장애 | 장애 복구까지 대기. WAIT TTL이 만료되면 WORK로 자동 복귀 |
| 재시도 한도 초과 DLQ 급증 | 외부 API 상태 확인 후 DLQ 메시지 일괄 재발행 |
| WAIT 잔량이 0으로 수렴하지 않음 | `max-retry-count` 및 `retry-base-delay-millis` 설정 검토 |

### Redis 분산 락 강제 해제

앱이 비정상 종료된 경우 `dispatch-lock:{notificationId}` 키가 남아 해당 알림이 영구적으로 처리되지 않을 수 있다. 락 TTL(기본 5분) 이후 자동 만료되지만, 즉시 해제해야 할 때는 아래 명령을 사용한다.

```bash
# 특정 알림 락 확인
redis-cli GET dispatch-lock:{notificationId}

# 강제 해제
redis-cli DEL dispatch-lock:{notificationId}

# 전체 dispatch-lock 키 목록 (잠금 현황 파악)
redis-cli KEYS "dispatch-lock:*"
```

> 락 강제 해제 후 해당 알림이 중복 발송되지 않는지 `notification` 테이블의 `status`를 확인한다.

### PENDING 알림 수동 진단

`NotificationRecoveryPoller`가 5분 주기로 일정 시간(`recovery.threshold-minutes`, 기본값 설정 참조) 이상 PENDING 상태인 알림을 자동으로 WORK 큐에 재발행한다. 자동 복구가 동작하지 않는다면 아래 쿼리로 상태를 확인한다.

```sql
-- threshold 이상 PENDING 상태인 알림 확인 (예: 10분 초과)
SELECT id, group_id, receiver, created_at, updated_at
FROM notification
WHERE status = 'PENDING'
  AND created_at < NOW() - INTERVAL 10 MINUTE
ORDER BY created_at ASC
LIMIT 50;
```

| 상황 | 조치 |
|------|------|
| RecoveryPoller 로그에 복구 완료 메시지 없음 | RabbitMQ 연결 및 `outbox` 적체 먼저 확인 |
| PENDING 건이 회수되지 않고 계속 누적 | `recovery.threshold-minutes` 설정 확인, Poller 정상 실행 여부 로그 점검 |
| PENDING → WORK 재발행 후에도 SENT 안 됨 | 분산 락 잔존 여부 확인 후 강제 해제 |



