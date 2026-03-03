## 테스트 환경

| 항목 | 내용 |
|------|------|
| 환경 | 로컬 (k6 + Spring Boot + MySQL + Redis 동일 머신) |
| 도구 | k6 |
| HikariCP pool size | 30 |
| 테스트 대상 | `POST /api/v1/notifications` |
| 임계값 | p(95) < 1000ms, p(99) < 2000ms, 에러율 < 5% |

### 테스트 스크립트

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
    vus: __ENV.VUS || 30,
    duration: __ENV.DURATION || '30s',
    thresholds: {
        http_req_duration: ['p(95)<1000', 'p(99)<2000'],
        http_req_failed: ['rate<0.05'],
    },
};

const HEADERS = { 'Content-Type': 'application/json' };

const CLIENTS = ['order-service', 'payment-service', 'delivery-service'];
const CHANNELS = ['EMAIL', 'SMS', 'KAKAO'];
const RECEIVERS = ['user1@example.com', '01011112222', 'kakao-001'];

function randomItem(arr) {
    return arr[Math.floor(Math.random() * arr.length)];
}

export default function () {
    const res = http.post(
        `${BASE_URL}/api/v1/notifications`,
        JSON.stringify({
            clientId: randomItem(CLIENTS),
            sender: 'LoadTest',
            title: '부하 테스트 알림',
            content: `VU ${__VU} / ITER ${__ITER}`,
            channelType: randomItem(CHANNELS),
            receivers: [randomItem(RECEIVERS)],
            idempotencyKey: `simple-${Date.now()}-${__VU}-${__ITER}`,
        }),
        { headers: HEADERS }
    );

    check(res, {
        'status 201': (r) => r.status === 201,
        'success true': (r) => r.json('success') === true,
    });

    sleep(1);
}
```

## 가상스레드 ON vs OFF 비교

### VU 30 (Duration 60s)

| 지표 | 가상스레드 ON | 가상스레드 OFF |
|------|:---:|:---:|
| TPS | 27.5/s | 25.9/s |
| avg | 79ms | 140ms |
| median | 57ms | 57ms |
| p(95) | 253ms ✅ | 605ms ✅ |
| p(99) | 359ms ✅ | 1490ms ✅ |
| 에러율 | 0% | 0% |

### VU 50 (Duration 60s)

| 지표 | 가상스레드 ON | 가상스레드 OFF |
|------|:---:|:---:|
| TPS | 46.3/s | 46.2/s |
| avg | 71ms | 74ms |
| median | 46ms | 44ms |
| p(95) | 187ms ✅ | 221ms ✅ |
| p(99) | 664ms ✅ | 959ms ✅ |
| 에러율 | 0% | 0% |

### VU 100 (Duration 60s)

| 지표 | 가상스레드 ON | 가상스레드 OFF |
|------|:---:|:---:|
| TPS | 92.6/s | 92.3/s |
| avg | 70ms | 73ms |
| median | 38ms | 22ms |
| p(95) | 275ms ✅ | 265ms ✅ |
| p(99) | 421ms ✅ | 1640ms ✅ |
| 에러율 | 0% | 0% |

### VU 160 (Duration 60s)

| 지표 | 가상스레드 ON | 가상스레드 OFF |
|------|:---:|:---:|
| TPS | 133/s | 127/s |
| avg | 185ms | 247ms |
| median | 105ms | 72ms |
| p(95) | 764ms ✅ | 1300ms ❌ |
| p(99) | 1200ms ✅ | 1640ms ✅ |
| 에러율 | 0% | 0% |

### VU 200 (Duration 60s)

| 지표 | 가상스레드 ON | 가상스레드 OFF |
|------|:---:|:---:|
| TPS | 135/s | 110/s |
| avg | 455ms | 705ms |
| median | 282ms | 72ms |
| p(95) | 1660ms ❌ | 5940ms ❌ |
| p(99) | 2750ms ❌ | 10230ms ❌ |
| 에러율 | 0% | 0% |

## 안정 한계점 요약

| 가상스레드 | 안정 한계 VU | 최대 TPS |
|-----------|:-----------:|:-------:|
| ON | **VU 160** | ~133/s |
| OFF | **VU 150 이하** | ~127/s |

## HikariCP Pool Size 비교 (가상스레드 ON, VU 200)

| pool size | TPS | p(95) | p(99) | 에러율 |
|:---------:|:---:|:-----:|:-----:|:------:|
| 10 | 110/s | 5940ms ❌ | 10230ms ❌ | 0% |
| 30 | 135/s | 1660ms ❌ | 2750ms ❌ | 0% |
| 50 | 100/s | 2450ms ❌ | 8570ms ❌ | 0.42% |

> pool size 30이 현재 환경 최적값. pool 50은 MySQL 내부 경합으로 역효과 발생.

## 분석 및 결론

### 가상스레드 효과
- **VU 100 이하**: ON/OFF 차이 미미
- **VU 160**: ON은 p(95) 764ms로 통과, OFF는 1300ms로 임계값 초과 → **가상스레드 효과 명확**
- **VU 200 이상**: 둘 다 한계 초과, 단 ON이 p(95) 기준 **3.6배**, p(99) 기준 **3.7배** 안정적

### 병목 원인
- 주요 병목: **HikariCP 커넥션 풀 대기** (VU > pool size * 5 수준에서 급격히 지연 증가)
- median은 낮고 p(95)/p(99)가 높은 패턴 = 커넥션 풀 고갈 시 꼬리 지연(tail latency) 발생

### 최적 설정
| 항목 | 값 |
|------|-----|
| 가상스레드 | ON |
| HikariCP maximum-pool-size | 30 |
| 안정 동시 사용자 | VU 160 |
| 최대 TPS | ~133/s |

### 로컬 환경 한계
- k6, Spring Boot, MySQL, Redis가 동일 머신에서 실행되어 실제 서버 환경보다 수치가 낮게 측정됨
- 서버 분리 환경(k6 별도 머신)에서는 더 높은 성능 기대 가능