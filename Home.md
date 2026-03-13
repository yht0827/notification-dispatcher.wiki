## 프로젝트 개요

> 알림 발송 요청을 비동기 파이프라인(Outbox + RabbitMQ)으로 처리하는 멀티 모듈 Spring Boot 프로젝트입니다.

### 구현 목적

실시간성보다 **신뢰성**이 중요한 알림 발송 도메인에서, 다음 세 가지 문제를 해결하는 것이 목표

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


## 아키텍처 결정

### 헥사고날 아키텍처 채택 이유

**문제:** 초기에 Controller → Service → Repository 3계층 구조로 시작하면 인프라 기술(RabbitMQ, Redis, JPA)이 비즈니스 로직에 직접 침투하게 된다. 외부 API 연동·메시지 큐·캐시를 바꿀 때마다 서비스 코드까지 수정해야 한다.

**결정:** `Port/Adapter` (헥사고날) 구조를 채택한다.
- `domain`: 외부 의존 없는 순수 비즈니스 로직
- `application`: 유스케이스 + Port 인터페이스만 정의 (구현 모름)
- `infrastructure`: Port 구현체 (JPA, Redis, RabbitMQ, Feign)

**효과:**
- 인프라 기술 교체 시 `infrastructure` 어댑터만 수정하면 된다.
- `domain` / `application`은 Spring 없이 단위 테스트 가능하다.
- 의존 방향이 항상 안쪽(domain)으로 향하므로 순환 의존이 생기지 않는다.


### 메시지 큐 도입 이유

**문제:** 알림 발송 API가 외부 채널 API를 동기 호출하면 다음 문제가 발생한다.
- 외부 API 지연(수초)이 요청 응답시간에 그대로 반영된다.
- 외부 API 장애 시 알림 자체가 누락된다.
- 대량 발송 시 DB + 외부 API를 동시에 처리하므로 확장이 어렵다.

**결정:** 알림 저장과 발송을 분리한다. 저장은 동기(DB), 발송은 비동기(RabbitMQ).

**효과:**
- API 응답시간이 외부 채널 속도에 무관하게 빠르다.
- 외부 API 장애 시 WAIT 큐에서 재시도하므로 발송이 누락되지 않는다.
- consumer 수를 조정해 발송 처리량을 독립적으로 확장할 수 있다.

### Redis Stream vs Kafka vs RabbitMQ 선택 이유

| 항목 | Redis Stream | Kafka | RabbitMQ |
|------|-------------|-------|----------|
| 운영 복잡도 | 낮음 | 높음 | 중간 |
| 재시도/DLQ | 직접 구현 | 직접 구현 | 기본 제공 |
| 메시지 라우팅 | 제한적 | 제한적 | Exchange/Binding 유연 |
| 지연 전달(TTL) | 별도 구현 | 별도 구현 | TTL + DLX로 기본 지원 |
| 적합 규모 | 소규모 | 대용량 스트리밍 | 중간 규모 태스크 처리 |

**Kafka를 선택하지 않은 이유:** Kafka는 대용량 이벤트 스트리밍에 강하지만, 알림처럼 건당 처리 + 재시도 + DLQ가 중요한 태스크 큐 용도에는 운영 복잡도 대비 이점이 적다. Zookeeper/KRaft 운영, offset 관리, Consumer Group 설계가 필요하다.

**Redis Stream을 선택하지 않은 이유:** 이미 분산 락으로 Redis를 사용하고 있어서 Redis 장애 시 발송 파이프라인 전체가 멈추는 단일 장애점이 된다. WAIT 큐 TTL 지연 전달도 별도 구현이 필요하다.

**RabbitMQ 선택 이유:**
- Exchange → Queue 라우팅으로 WORK / WAIT / DLQ 큐 분리가 선언적으로 구성된다.
- TTL + DLX 조합으로 지연 재시도를 추가 코드 없이 구현할 수 있다.
- at-least-once + manual ACK로 메시지 유실을 방지한다.

### WORK / WAIT / DLQ 큐 분리 이유

단일 큐만 사용하면 실패한 메시지를 재시도하는 동안 뒤에 있는 정상 메시지가 차단된다(Head-of-line blocking). 세 큐로 역할을 나눠 이 문제를 해결한다.

```
WORK 큐 ──────────────────────────────────────────────────────────────
  처리 성공         → ACK (완료)
  retryable 실패    → WAIT 큐로 발행 (재시도 대기) + ACK
  non-retryable 실패 → DLQ로 발행 + ACK

WAIT 큐 (TTL 설정)
  TTL 만료          → DLX 라우팅 → WORK 큐로 자동 복귀 (재시도)

DLQ
  수동 확인 / 재발행 / 폐기
```

| 큐 | 역할 |
|----|------|
| WORK | 현재 처리 중인 메시지 |
| WAIT | 지수 백오프 재시도 대기 (TTL 만료 후 WORK로 복귀) |
| DLQ | 복구 불가 메시지 격리, 수동 처리 |

### Transactional Outbox 패턴 채택 이유

**문제:** 알림 저장(DB) 후 RabbitMQ 발행을 별도로 하면 두 작업 사이에 앱이 죽었을 때 메시지가 유실된다. 반대로 RabbitMQ 발행 후 DB 저장이 실패하면 발송은 됐는데 기록이 없는 상태가 된다.

**결정:** 동일 DB 트랜잭션에 `outbox` 테이블을 함께 저장한다. `OutboxPoller`가 PENDING outbox를 폴링해 WORK 큐로 발행 후 PUBLISHED로 업데이트한다.

**효과:** 알림 저장 성공 = Outbox 존재 보장. 앱 재시작 후 Poller가 미발행 Outbox를 재처리하므로 at-least-once 전달이 보장된다.

**Outbox 배치 크기 튜닝 결과:**

| batch-size | TPS | p95 | p99 | WAIT 잔량 |
|---:|---:|---:|---:|---:|
| 100 | 18.032 | 921.9ms | 1120.3ms | 0 |
| 200 | 19.207 (+6.5%) | 888.8ms (-3.6%) | 1682.5ms | 2 |

→ `200`은 처리량은 높지만 tail latency와 큐 적체 안정성에서 `100`이 유리. **현재 기본값: `batch-size=100`**

### 읽음 상태를 별도 테이블(notification_read_status)로 분리한 이유

**검토한 방안:** `notification` 테이블에 `is_read` / `read_at` 컬럼 추가.

**분리 결정 이유:**
- `Notification`이 SENT/FAILED 종결 상태가 되면 이후 불변이므로 캐싱이 가능하다. `is_read`를 함께 두면 읽음 처리마다 캐시를 무효화해야 한다.
- 읽음 여부는 **표시 관심사**(UI), 발송 결과는 **도메인 관심사**로 분리가 자연스럽다.
- `notification_read_status` 테이블만 별도 인덱스 전략을 가져갈 수 있다.

### Redis 분산 락 채택 이유

**문제:** RabbitMQ at-least-once 보장 + consumer 다중 인스턴스 환경에서 동일 `notificationId` 메시지가 동시에 복수 worker에게 전달될 수 있다.

**전략 비교 결과 (실제 테스트):**

| 전략 | DB 정합성 | 외부 발송 중복 | 판정 |
|------|-----------|--------------|------|
| Optimistic Only | 수렴 | 동시 2회 발생 | **미채택** |
| 분산 락 + Optimistic | 수렴 | 1회 | **현재 기준선** |
| Pessimistic | 수렴 | 1회 | 조건부 대안 |

- `Optimistic Only`는 충돌이 트랜잭션 종료 시점에 드러나 외부 API 호출이 이미 완료된 이후라 중복을 막을 수 없다.
- `분산 락`은 처리 입구에서 same-key 경쟁을 차단해 외부 발송 중복을 방지한다.

**확장 검증:**

| 동시 시도 수 | 외부 발송 횟수 | 최종 상태 |
|---:|---:|---|
| 10 | **1회** | SENT 1건 |
| 20 | **1회** | SENT 1건 |
| 50 | **1회** | SENT 1건 |

- 실 서버 2대 end-to-end 반복 검증 5/5 통과 (외부 발송 1회, 큐 잔량 0)
- 락 TTL: 5분 (발송 지연 최대치 고려), 처리 완료 후 명시적 해제


### 멱등성 키 (요청 레벨 중복 방지)

분산 락이 **처리 레벨** 중복을 막는다면, 멱등성 키는 **요청 레벨** 중복을 막는다. 동일 알림 발송 요청이 네트워크 재시도 등으로 API에 두 번 들어와도 알림이 한 번만 생성되어야 한다.

- `notification_group` 테이블에 `idempotency_key` UNIQUE 제약
- 충돌 시 `REQUIRES_NEW` 트랜잭션 안에서 기존 결과를 조회해 반환


### 이벤트 분리 이유 (OutboxEventListener)

`NotificationWriteService`에서 알림을 저장한 뒤 직접 RabbitMQ를 호출하지 않는다. 대신 도메인 이벤트를 발행하고 `OutboxEventListener`가 수신해 Outbox를 저장한다.

**이유:**
- 서비스 코드가 메시징 인프라를 직접 참조하지 않아 도메인 로직이 오염되지 않는다.
- 이벤트 발행 → Outbox 저장 흐름이 명확히 분리되어 테스트가 쉽다.
- 향후 이벤트 수신자를 추가할 때 서비스 코드 수정 없이 리스너만 추가하면 된다.


### 인덱스 전략

| 테이블 | 인덱스 | 이유 |
|--------|--------|------|
| `notification` | `(notification_group_id)` | 그룹별 알림 조회 |
| `notification` | `(status, created_at)` | 아카이브 대상 조회 |
| `notification_group` | `(client_id, created_at DESC)` | 요청자별 최신 그룹 목록 |
| `notification_read_status` | `(notification_id)` | 알림별 읽음 상태 조회 |
| `outbox` | `(status, created_at)` | PENDING outbox 폴링 |

인덱스 없이 `notification_group`을 `client_id` + 날짜 범위로 조회하면 full scan이 발생한다. `(client_id, created_at)` 복합 인덱스로 range scan으로 전환한다.


### 커서 페이징 채택 이유

그룹 목록 조회(`GET /api/v1/notifications/groups`)는 무한 스크롤 성격의 더보기 API다.

**100,000건 기준 실측 비교:**

| 방식 | 조건 | 실행 시간 | 스캔 rows |
|------|------|----------:|----------:|
| offset | OFFSET 1000 | 1.47ms | 2,143건 전체 |
| cursor | id < cursor (1000번째) | **0.03ms** | **47건** |

→ 깊은 페이지에서 cursor가 offset 대비 약 **40배 빠름**. `no-paging`은 기준선으로만 사용, 실제 운영 불가.

### 아카이브 도입 이유

**문제:** 메인 테이블에 수개월치 완료된 알림이 쌓이면 조회 성능이 떨어지고, `DELETE` 대량 실행 시 락 경합이 발생한다.

**결정:** 만료 알림(7일 경과 + 종결 상태)을 archive 테이블로 이관하고 메인에서 physical delete. archive 테이블만 월별 RANGE 파티션을 적용한다.

**이유:**
- `DROP PARTITION`은 `DELETE`보다 수백 배 빠르고 락 경합이 없다.
- 메인 테이블은 최근 데이터만 남아 조회 인덱스 효율이 유지된다.
- 파티션 단위로 S3 export → DROP 순서를 강제해 데이터 손실 없이 삭제할 수 있다 (현재 S3는 `NoOpArchiveStorage`).

**데이터 수명주기:**
```
메인 테이블 ──7일──▶ archive 파티션(DB) ──12개월──▶ S3 장기 보관(미구현) ──▶ DROP
```

## 성능 개선 수치

### Redis 캐시 도입 효과 (VU15, 20초 측정)

| 엔드포인트 | 모드 | TPS | avg | p95 |
|------------|------|----:|----:|----:|
| Unread Count | DB only | 114.2 | 29.7ms | 36.8ms |
| Unread Count | Redis warm hit | 130.2 | 13.2ms | 23.5ms |
| Unread Count | **개선율** | **+14.0%** | **-55.6%** | **-36.1%** |
| Group Detail | DB only | 115.2 | 27.6ms | 39.3ms |
| Group Detail | Redis warm hit | 130.0 | 13.7ms | 22.2ms |
| Group Detail | **개선율** | **+12.8%** | **-50.4%** | **-43.5%** |
| Notification Detail | DB only | 116.3 | 26.9ms | 37.5ms |
| Notification Detail | Redis warm hit | 129.4 | 14.2ms | 22.7ms |
| Notification Detail | **개선율** | **+11.3%** | **-47.2%** | **-39.5%** |
| Group List Latest 60 | DB only | 121.8 | 21.8ms | 31.9ms |
| Group List Latest 60 | Redis warm hit | 130.6 | 13.4ms | 22.0ms |
| Group List Latest 60 | **개선율** | **+7.2%** | **-38.5%** | **-31.0%** |

- `Group Detail` 캐시 적중 시 Hikari Active: 22.2 → 2.8 (DB 커넥션 압박 대폭 감소)

### RabbitMQ 배치 컨슈머 튜닝 결과 (VU15, random latency 25%@800~4000ms, failure 10%)

| mode | concurrency | prefetch | TPS | p95 | p99 | DB write TPS | Hikari Active |
|------|---:|---:|---:|---:|---:|---:|---:|
| batch OFF | 5 | 20 | 22.940 | **642.0ms** | 710.6ms | 1242.9 | 15.86 |
| batch ON | 2 | 1 | **23.732** | 762.4ms | 943.3ms | 1162.8 | 9.43 |
| batch ON | 2 | 5 | 23.392 | 705.7ms | 801.6ms | **1312.4** | **6.57** |
| batch ON | 2 | 100 | 23.452 | 666.8ms | 737.3ms | 1307.1 | 9.71 |

→ **현재 기본값: `batch ON / concurrency=2 / prefetch=5`**
- batch ON이 DB write TPS와 Hikari Active 균형 측면에서 유리
- `prefetch=5`가 WAIT 잔량 0, DB write TPS, Hikari Active 모두 가장 균형적

### 현재 시스템 처리량 기준선 (random latency baseline)

| VU | TPS | p95 | Error Rate | k6 Exit |
|---:|---:|---:|---:|---:|
| 5 | 13.089 | 239.9ms | 0% | 0 |
| 10 | 18.791 | 500.0ms | 0% | 0 |
| 15 | 18.068 | 987.3ms | 0% | 0 |
| 20 | 18.867 | 1316.1ms | 0% | 99 (한계) |

→ VU15가 메인 스트레스 구간, VU20이 로컬 한계 구간. 병목은 외부 API 지연이고 Hikari pending=0으로 DB pool은 여유 있음.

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
3. `ChannelSenderFactory`에 자동 등록됨 (생성자 주입 registry 패턴)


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

파티션 DROP 순서: S3 export → `DROP PARTITION`. 현재 S3는 NoOp(로그 출력만).

수동으로 파티션을 DROP해야 할 경우:

```sql
ALTER TABLE notification_archive DROP PARTITION p202601;
ALTER TABLE notification_group_archive DROP PARTITION p202601;
ALTER TABLE notification_read_status_archive DROP PARTITION p202601;
```


