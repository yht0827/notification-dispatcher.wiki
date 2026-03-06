## 1. 개요

같은 `notificationId`에 대한 동시 처리 요청이 발생했을 때, 각 동시성 전략이 DB 정합성과 외부 전송 중복을 어떻게 제어하는지 검증한다. 단순 정합성뿐 아니라 외부 side-effect(중복 발송) 억제까지 함께 평가하는 것이 핵심이다.

## 2. 결론

| 항목 | 값 |
|---|---|
| 운영 기준선 | **분산락 + optimistic lock** |
| 선정 근거 | 외부 전송 중복 방지 + 분산 환경 적합성 |

| 전략 | 최종 DB 정합성 | 외부 전송 중복 방지 | Hot-key 결과 | 운영 적합성 | 판정 |
|---|---|---|---|---|---|
| optimistic only | 수렴함 | **부족** | 8회 전송 / 3건 완료 | 낮음 | 미채택 |
| **분산락 + optimistic** | **수렴함** | **가능** | **same-key 1회 전송 확인** | **높음** | **현재 기준선** |
| pessimistic | 수렴함 | 가능 | 3회 전송 / 3건 완료 | 조건부 | 대안 후보 |

optimistic only는 정합성은 맞추지만 side-effect 중복 방지에는 부족하다. 분산락 + optimistic이 현재 분산 구조와 가장 잘 맞는다. pessimistic은 DB 중심 환경에서 유효하나, 기본값으로 채택할 만큼의 운영 이점은 아직 확인하지 않았다.

## 3. 테스트 환경

| 항목 | 값 |
|---|---|
| 머신 | MacBookPro18,3 — Apple M1 Pro (8P / 8L) · 16 GB |
| OS | macOS 26.3 (25D125) |
| JDK | OpenJDK Corretto 25.0.1 LTS |
| Docker | 28.5.2 · Compose v2.40.3 |
| 실행 구성 | 로컬 단일 머신 |

## 4. 용어

**Hot-key:** 동시 요청이 특정 키 하나에 집중되는 상황. 이 문서에서는 같은 `notificationId`에 여러 처리 시도가 몰리는 경우를 뜻한다. 예를 들어 "8 attempts / 3 unique notification"이면 총 시도는 8번이지만 고유 알림은 3개뿐이라 일부 알림에 요청이 집중된 상태다. Hot-key 시나리오에서는 lock 충돌 · optimistic lock 실패 · DB wait · 외부 전송 중복이 급격히 커지므로, 동시성 전략의 실제 한계를 관찰하기 좋다.

## 5. 검증 범위

| # | 시나리오 | 목적 |
|---|---|---|
| 1 | optimistic lock만으로 같은 알림 동시 dispatch | 정합성 수렴 + 외부 중복 확인 |
| 2 | pessimistic lock으로 같은 알림 동시 dispatch | DB 직렬화 효과 확인 |
| 3 | 분산락 + optimistic으로 같은 notificationId 동시 process | 현재 운영 경로 검증 |
| 4 | hot-key 분포(8 attempts / 3 unique)에서 optimistic vs pessimistic | 충돌 집중 시 side-effect 비교 |

## 6. 검증 결과

### 6.1 Optimistic Only

| 항목 | 결과 |
|---|---|
| 동시 dispatch 결과 | 성공 1, `ObjectOptimisticLockingFailureException` 1 |
| 최종 DB 상태 | SENT 1건 |
| 외부 전송 호출 수 | **2회** |

**해석:** 최종 DB 상태는 1건으로 수렴하지만, 충돌이 트랜잭션 경계에서 늦게 드러나기 때문에 외부 전송은 이미 2회 발생한 뒤다. 정합성 보호에는 의미가 있으나, 외부 side-effect 중복 방지에는 부족하다.

### 6.2 분산락 + Optimistic (현재 운영 경로)

| 항목 | 결과 |
|---|---|
| 동시 process 결과 | 두 호출 모두 예외 없이 종료 |
| 최종 DB 상태 | SENT 1건 |
| 외부 전송 호출 수 | **1회** |

**해석:** 분산락이 입구에서 동시 접근을 제어하고, optimistic lock이 최종 정합성을 보조한다. 같은 `notificationId`에 대해 외부 발송이 정확히 1회로 제한되었다.

### 6.3 Pessimistic Same-Key

| 항목 | 결과 |
|---|---|
| 동시 dispatch 결과 | 두 호출 모두 성공 |
| 최종 DB 상태 | SENT 1건 |
| 외부 전송 호출 수 | **1회** |

**해석:** pessimistic도 DB 레벨 직렬화로 외부 중복 전송을 막는다. 다만 병목 위치가 다르다. pessimistic은 DB 락에 의존하고, 분산락 + optimistic은 DB 외부 입구에서 제어한 뒤 최종 정합성을 보조한다.

### 6.4 Hot-Key 분포 (8 attempts / 3 unique notification)

| 전략 | 성공 / 예외 | 외부 전송 호출 수 | 최종 상태 |
|---|---|---:|---|
| optimistic | 성공 3, OptimisticLock 실패 5 | **8회** | SENT 3건 |
| pessimistic | 성공 8, 예외 0 | **3회** | SENT 3건 |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#e67e22'}}}}%%
xychart-beta
    title "Hot-key 외부 전송 호출 수"
    x-axis ["optimistic", "pessimistic"]
    y-axis "send count" 0 --> 9
    bar [8, 3]
```

**해석:** hot-key에서 optimistic only는 시도 수만큼 외부 전송이 발생해 중복 비용이 급격히 커진다. pessimistic은 고유 notification 수만큼만 전송해 side-effect 억제가 명확하다. 다만 운영 기본값을 정할 때는 DB 락 비용보다 현재 분산 구조 적합성을 더 우선해서 판단해야 한다.

## 7. 전략 전환 판단 기준

### 현재 기준선(분산락 + optimistic) 유지가 적합한 경우

- worker가 여러 인스턴스로 수평 확장되는 분산 환경
- 분산락 인프라를 이미 안정적으로 운영 중
- DB 락 경합을 더 늘리는 것보다 입구 제어가 유리한 구조

### Pessimistic 전환을 검토할 수 있는 경우

- 분산락 인프라를 쓰지 않거나 쓰기 어려운 환경
- same-key 충돌이 빈번하고 외부 중복 전송 비용이 매우 큰 환경
- 단일 DB 중심 구조에서 DB 락 비용을 감수해도 side-effect 억제가 더 중요한 환경
- 사전 부하 테스트에서 DB lock wait · deadlock · 처리량 손해가 운영 허용 범위 안에 있는 경우

## 8. 검증 명령

```bash
./gradlew :infrastructure:test \
  --tests 'com.example.infrastructure.analysis.DispatchConcurrencyIntegrationTest'
```