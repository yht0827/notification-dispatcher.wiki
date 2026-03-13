## 프로젝트 개요

> 알림 발송 요청을 비동기 파이프라인(Outbox + RabbitMQ)으로 처리하는 멀티 모듈 Spring Boot 프로젝트.

### 문서

| # | 문서 | 설명 |
|---|------|------|
| 01 | [요구사항 정의서](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C) | API 명세, 상태 전이, 비동기 처리 규칙 |
| 02 | [시퀀스 다이어그램](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%8B%9C%ED%80%80%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8) | 주요 런타임 흐름 (발송/읽음/아카이브) |
| 03 | [클래스 다이어그램](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8) | 계층 구조 및 핵심 클래스 관계 |
| 04 | [ERD](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-ERD-(Entity-Relationship-Diagram)) | 테이블 설계 및 파티션 구조 |
| 05 | [아키텍처 결정](https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B2%B0%EC%A0%95) | 헥사고날/메시지큐/분산락/Outbox/아카이브 선택 이유|

### 구현 목적

실시간성보다 **신뢰성**이 중요한 알림 발송 도메인에서, 세 가지 문제를 해결하는 것이 목표다.

1. **유실 없는 발송**: 알림 저장 성공 = 발송 시도 보장
2. **중복 발송 방지**: 재시도·장애복구 상황에서도 외부 API는 1회만 호출
3. **조회 성능 확보**: 발송 처리량이 늘어도 조회 응답시간이 급격히 늘어나지 않도록

### 주요 기능

| 기능 | 설명 |
|------|------|
| 알림 발송 | EMAIL / SMS / KAKAO 채널 지원, 단건 및 대량 발송 |
| 비동기 파이프라인 | Transactional Outbox → RabbitMQ WORK 큐 |
| 재시도 | WAIT 큐 TTL + DLX 라우팅 기반 지수 백오프 |
| 중복 방지 | 멱등성 키 (요청 레벨) + Redis 분산 락 (처리 레벨) |
| 읽음 처리 | 개별 / 그룹 단위 읽음 처리 |
| 아카이빙 | 만료 알림을 월별 RANGE 파티션 archive 테이블로 이관, 12개월 경과 파티션 자동 DROP |

### 모듈 구조

| 모듈 | 역할 |
|------|------|
| `domain` | 핵심 도메인 모델, 비즈니스 규칙 |
| `application` | 유스케이스, Port 인터페이스 |
| `infrastructure` | RabbitMQ / Redis / MySQL / Feign 어댑터 |
| `api` | REST API 컨트롤러 |
| `app` | 실행 진입점, 설정 통합 |
| `mock` | 채널 발송 외부 API Mock 서버 (로컬/테스트 전용) |

```
api → application → domain
infrastructure → application → domain
app → (all)
mock  (독립 실행)
```

- `domain`은 어떤 모듈도 의존하지 않는다.
- `application`은 `infrastructure`를 모른다 (Port/Adapter 분리).


## 성능 개선 수치

## 

## CI / 코드 커버리지

GitHub Actions (`push`: main / develop / feature*, `PR`: main / develop)

| 단계 | 명령 |
|------|------|
| 빌드 + 테스트 + 커버리지 검증 | `./gradlew check` |
| 집계 리포트 생성 | `./gradlew jacocoAggregateReport` |

커버리지 임계값 (LINE 기준)

| 모듈 | 임계값 |
|------|--------|
| `domain` | 80% |
| `application` | 80% |
| `api` | 70% |
| `infrastructure` | 60% |

PR마다 Jacoco HTML 리포트가 아티팩트로 업로드된다.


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

파티션 DROP 순서: S3 export → `DROP PARTITION`

수동으로 파티션을 DROP해야 할 경우:

```sql
ALTER TABLE notification_archive DROP PARTITION p202601;
ALTER TABLE notification_group_archive DROP PARTITION p202601;
ALTER TABLE notification_read_status_archive DROP PARTITION p202601;
```


