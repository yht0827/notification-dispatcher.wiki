# DB 레플리카 도입

하나의 DB에 읽기/쓰기가 동시에 몰리면 서로 간섭이 생긴다. 읽기 전용 서버(Replica)를 추가해 읽기는 Replica, 쓰기는 Master로 분리했다.

## 결론

- 읽기 전용 부하에서는 Master의 읽기 쿼리가 85,883 → 212건으로 99.8% 줄었다.
- 읽기+쓰기 혼합 부하에서는 평균 응답시간 204ms → 163ms, 느린 응답(p95) 773ms → 474ms로 39% 개선됐다.
- 쓰기가 폭증하는 구간(VU=100+)은 Replica만으로 해결되지 않으며 쓰기 경로 별도 튜닝이 필요하다.

---

## 구조

### 동작 방식

트랜잭션이 읽기 전용(`readOnly=true`)이면 Replica로, 그 외엔 Master로 자동 연결된다.

```java
@Override
protected Object determineCurrentLookupKey() {
    return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
        ? "replica"
        : "master";
}
```

### 어떤 요청이 어디로 가나

| 요청 유형 | 연결 | 이유 |
|---|---|---|
| 알림 발송, 읽음 처리 (쓰기) | Master | 쓰기는 Master만 가능 |
| 목록 조회, 상세 조회, 통계 | Replica | 읽기 부하 분산 |
| 중복 요청 확인 (idempotency) | Master | 방금 저장한 데이터를 바로 읽어야 함 |

### 단일 DB vs Master-Replica

| 항목 | 단일 DB | Master-Replica |
|---|---|---|
| 읽기/쓰기 간섭 | 같은 서버에서 경합 | 분리되어 간섭 감소 |
| 장애 시 | DB 하나 다운되면 전체 불가 | Master 다운 시 읽기는 Replica로 유지 |
| 복잡도 | 낮음 | 라우팅 설정 + 복제 지연 관리 필요 |

---

## 테스트 환경

| 항목 | 값 |
|---|---|
| EC2 App | `c6i.large` |
| RDS Primary | `notification-db-master` |
| RDS Replica | `notification-db-replica` |
| 시드 데이터 | notification_group 1,000건, notification 5,000건 |

---

## 측정 결과

### 읽기 전용 부하

동시 사용자 50명, 60초, 조회만 발생 (groups 50% / receiver 35% / unread 15%)

| 구성 | 초당 요청 | 평균 응답 | 느린 응답(p95) | Master 읽기 쿼리 수 | Replica 읽기 쿼리 수 |
|---|---:|---:|---:|---:|---:|
| 단일 DB | 114/s | 93ms | 264ms | +85,883 | +157 |
| Master-Replica | 152/s | 124ms | 323ms | +212 | +78,250 |

Master의 읽기 쿼리가 85,883 → 212로 급감했다. 평균 응답시간이 소폭 늘어난 건 Replica 서버로 네트워크를 한 번 더 거치는 영향이다. 읽기 전용 부하에서 Replica의 역할은 응답 속도 개선보다 **Master 부하 분산**이다.

### 읽기+쓰기 혼합 부하

동시 사용자 50명, 60초, 읽기 70% / 쓰기 30%

| 구성 | 초당 요청 | 평균 응답 | 느린 응답(p95) | Master 읽기 쿼리 수 | Replica 읽기 쿼리 수 |
|---|---:|---:|---:|---:|---:|
| 단일 DB | 122/s | 204ms | 773ms | +52,962 | +97 |
| Master-Replica | 136/s | 163ms | 474ms | +10,378 | +49,117 |

쓰기가 섞이자 효과가 뚜렷해졌다. 단일 DB는 읽기와 쓰기가 같은 서버에서 서로 간섭하며 느린 응답이 773ms까지 올라갔지만, 분리 후 474ms로 줄었다.

---

## 해석

**읽기 전용 vs 혼합 부하**

읽기만 있을 때는 응답시간보다 Master 부하 분산이 핵심 효과다. 실제 서비스는 읽기+쓰기가 섞인 혼합 부하에 가깝기 때문에, Replica의 이점은 혼합 부하에서 더 잘 드러난다.

**한계**

쓰기가 폭증하는 구간에서는 Replica로 읽기를 분리해도 Master의 쓰기 부하 자체가 병목이 된다. 커넥션 풀 튜닝, Outbox 폴링 간격 조정 등 쓰기 경로 최적화가 별도로 필요하다.

**캐시 대신 Replica를 선택한 이유**

사용자 조회는 요청마다 페이지 커서, 알림 ID, 수신자 ID 등 조건이 달라서 캐시 적중률이 낮다. 반면 관리자 통계는 같은 데이터를 반복 조회하므로 캐시가 잘 맞는다. 캐시가 효과적인 곳(관리자 통계)엔 Redis를, 그렇지 않은 곳(사용자 조회)엔 Replica를 선택했다.
