# Wiki

알림 발송 요청을 접수한 뒤 Outbox와 RabbitMQ 기반 비동기 파이프라인으로 외부 채널(SMS, Email, Kakao)에 전달하는 Spring Boot 프로젝트입니다.

이 Wiki는 README에 담기 어려운 설계 판단, 성능 측정, 튜닝 근거, 테스트 전략을 정리합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Language / Framework | Java 21, Spring Boot |
| Persistence | MySQL, JPA |
| Messaging / Lock | RabbitMQ, Redis |
| Reliability | Resilience4j, Transactional Outbox |
| Test / Load Test | JUnit 5, Mockito, Testcontainers, k6 |
| Observability | Prometheus, Grafana |
| Infra / CI | Docker, GitHub Actions |

## 먼저 볼 문서

처음 보는 경우 아래 순서로 보면 전체 흐름을 가장 빠르게 파악할 수 있습니다.

| 순서 | 문서 | 보는 이유 |
| --- | --- | --- |
| 1 | [아키텍처 결정][architecture] | 멀티모듈, Hexagonal Architecture, Outbox, RabbitMQ 선택 이유 |
| 2 | [비동기 처리 방식 전환][async] | 동기 방식의 한계와 비동기 전환 효과 |
| 3 | [쓰기 성능 개선][write] | 수신자 수 증가에 따른 write 병목과 개선 과정 |
| 4 | [성능 최적화][tuning] | HikariCP, Outbox, Consumer, Resilience 튜닝 결과 |
| 5 | [테스트 전략 및 커버리지][test] | 단위/통합/부하 테스트 구성과 검증 범위 |

## 시스템 아키텍처

![시스템 아키텍처](https://github.com/user-attachments/assets/09634669-b278-4d23-af7d-5725a0924d66)

```text
Client -> API Server -> DB(Notification + Outbox) -> RabbitMQ -> Consumer -> External API
```

## 구현 목적

실시간성보다 신뢰성이 중요한 알림 발송 도메인에서 아래 문제를 다룹니다.

- 유실 방지: 알림 저장 성공 이후 발송 시도를 보장합니다.
- 중복 방지: 재시도와 장애 복구 상황에서도 동일 알림의 중복 발송을 차단합니다.
- 부하 분리: 접수 API 응답 경로와 외부 발송 처리 경로를 분리합니다.

## 문서 목록

### 설계

| 문서 | 설명 |
| --- | --- |
| [요구사항 정의][requirements] | API 명세, 상태 전이, 비동기 처리 규칙 |
| [아키텍처 결정][architecture] | 모듈 분리, Outbox, RabbitMQ, 분산락 선택 이유 |
| [시퀀스 다이어그램][sequence] | 발송, 읽음, 아카이브 주요 런타임 흐름 |
| [클래스 다이어그램][class-diagram] | 계층 구조와 핵심 클래스 관계 |
| [ERD][erd] | 테이블 설계와 파티션 구조 |
| [아웃박스 설계][outbox] | Outbox 저장, 발행, 재처리 전략 |
| [동시성 제어][concurrency] | 낙관적 락, 분산락, 비관적 락 비교 |
| [멱등성 및 Race Condition 검증][idempotency] | 중복 요청 보정과 동시성 검증 |
| [인덱스 최적화][index] | 조회 쿼리 인덱스 전략 |
| [커서 페이지네이션 전략][cursor] | Offset vs Cursor 비교와 채택 근거 |
| [알림 아카이브 설계 및 운영 전략][archive] | 데이터 수명주기와 파티션 운영 |

### 성능

| 문서 | 설명 |
| --- | --- |
| [비동기 처리 방식 전환][async] | 동기/비동기 응답시간 비교와 전환 근거 |
| [쓰기 성능 개선][write] | Bulk Insert, group 단위 Outbox 적용 과정 |
| [DB 레플리카 도입][replica] | Read/Write 분리 효과 |
| [Redis 캐시 전략][cache] | 관리자 통계 캐시 설계 |

### 튜닝 및 검증

| 문서 | 설명 |
| --- | --- |
| [성능 최적화][tuning] | 최종 튜닝 결과 요약 |
| [Baseline 부하 테스트][baseline] | 기본 성능과 포화 구간 확인 |
| [HikariCP Connection Pool Size][hikari] | 커넥션 풀 크기 결정 |
| [Outbox Batch Size][outbox-batch] | Outbox 배치 크기와 polling 주기 결정 |
| [RabbitMQ Consumer 튜닝][rabbitmq-consumer] | Consumer concurrency와 prefetch 설정 |
| [Resilience 설정][resilience] | RateLimiter, Retry, CircuitBreaker 설정 |
| [Grafana 대시보드 구성][grafana] | 부하 테스트 지표 확인 방법 |

### 테스트 및 운영

| 문서 | 설명 |
| --- | --- |
| [테스트 전략 및 커버리지][test] | 모듈별 테스트 구성과 JaCoCo 기준 |
| [GitHub Actions 빌드 및 배포 파이프라인][cicd] | CI/CD 구성 |
| [트래픽 폭증 및 장애 복구 시나리오][traffic-recovery] | 트래픽 증가, 외부 API 장애, Consumer 장애 대응 흐름 |
| [장애 대응 런북][runbook] | Outbox, WAIT, DLQ, Redis Lock, Archive 운영 대응 |

## 문서 사용 기준

- README: 프로젝트 소개, 실행 방법, 핵심 구조를 짧게 정리합니다.
- Portfolio: 문제, 개선, 결과 중심의 전후 비교를 보여줍니다.
- Wiki: 설계 근거, 측정 조건, 테스트 전략, 운영 대응을 상세히 남깁니다.

[requirements]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98
[architecture]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B2%B0%EC%A0%95
[sequence]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%8B%9C%ED%80%80%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8
[class-diagram]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8
[erd]: <https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-ERD-(Entity-Relationship-Diagram)>
[outbox]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%95%84%EC%9B%83%EB%B0%95%EC%8A%A4-%EC%84%A4%EA%B3%84
[concurrency]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4
[idempotency]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EB%A9%B1%EB%93%B1%EC%84%B1-%EB%B0%8F-Race-Condition-%EA%B2%80%EC%A6%9D
[index]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%B5%9C%EC%A0%81%ED%99%94
[cursor]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D--%EC%BB%A4%EC%84%9C-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%84%A4%EC%9D%B4%EC%85%98-%EC%A0%84%EB%9E%B5
[archive]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%95%8C%EB%A6%BC-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EC%9A%B4%EC%98%81-%EC%A0%84%EB%9E%B5
[async]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%B1%EB%8A%A5%5D-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D-%EC%A0%84%ED%99%98
[write]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%B1%EB%8A%A5%5D-%EC%93%B0%EA%B8%B0-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0
[replica]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%B1%EB%8A%A5%5D-DB-%EB%A0%88%ED%94%8C%EB%A6%AC%EC%B9%B4-%EB%8F%84%EC%9E%85
[cache]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%84%B1%EB%8A%A5%5D-Redis-%EC%BA%90%EC%8B%9C-%EC%A0%84%EB%9E%B5
[tuning]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94
[baseline]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-Baseline-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8
[hikari]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-HikariCP-Connection-Pool-Size
[outbox-batch]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-Outbox-Batch%E2%80%90Size
[rabbitmq-consumer]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-RabbitMQ-Consumer
[resilience]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%8A%9C%EB%8B%9D%5D-Resilience-%EC%84%A4%EC%A0%95
[grafana]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EA%B0%80%EC%9D%B4%EB%93%9C%5D-Grafana-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C-%EA%B5%AC%EC%84%B1
[test]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%ED%85%8C%EC%8A%A4%ED%8A%B8%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5-%EB%B0%8F-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80
[cicd]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EB%B0%B0%ED%8F%AC%5D-GitHub-Actions-%EB%B9%8C%EB%93%9C-%EB%B0%8F-%EB%B0%B0%ED%8F%AC-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8
[traffic-recovery]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%9A%B4%EC%98%81%5D-%ED%8A%B8%EB%9E%98%ED%94%BD-%ED%8F%AD%EC%A6%9D-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EB%B3%B5%EA%B5%AC-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4
[runbook]: https://github.com/yht0827/notification-dispatcher/wiki/%5B%EC%9A%B4%EC%98%81%5D-%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91-%EB%9F%B0%EB%B6%81
