## 1. 개요

동일한 UI 스크롤/더보기 경험이라도, 백엔드 조회 방식이 offset인지 cursor인지에 따라 DB 비용이 어떻게 달라지는지 확인한다. 현재 그룹 목록 조회 API인 `GET /api/v1/notifications/groups` 기준으로 비교한다.

## 2. 결론

현재 그룹 목록 조회는 cursor pagination를 사용이 맞다. 깊은 페이지(offset 1000 기준)에서 cursor가 offset 대비 약 40배 빠르며 (0.03ms vs 1.24ms), 읽는 row 수도 47건 vs 2,143건으로 DB 비용 차이가 크다. 무한 스크롤/더보기 UX에서는 cursor가 구조적으로 적합하다.

| 항목 | Offset | Cursor |
|---|---|---|
| 깊은 페이지 성능 (1000번째) | 1.24 ms / 2,143 rows 읽기 | 0.03 ms / 47 rows 읽기 |
| 데이터 증가 시 영향 | 대상 rows 전체를 읽고 정렬 후 잘라냄 | cursorId 이후만 읽고 종료 |
| UX 적합성 | 페이지 번호 기반 | 무한 스크롤/더보기 |

## 비교 대상
1. offset pagination
   - `LIMIT 20 OFFSET n`
2. cursor pagination
   - `WHERE id < :cursorId ORDER BY id DESC LIMIT 20`


### offset 방식
```sql
SELECT id, client_id, created_at
FROM notification_group_paging_bench
WHERE client_id = :clientId
  AND created_at >= :from
ORDER BY id DESC
LIMIT 20 OFFSET :offset;
```

### cursor 방식
```sql
SELECT id, client_id, created_at
FROM notification_group_paging_bench
WHERE client_id = :clientId
  AND created_at >= :from
  AND id < :cursorId
ORDER BY id DESC
LIMIT 20;
```

## 3. 왜 비교하는가

UI는 둘 다 "더보기"처럼 보일 수 있지만 DB는 다르게 동작한다. Offset은 `LIMIT 20 OFFSET n`으로 앞 rows를 계속 건너뛰어야 하고, cursor는 `WHERE id < :cursorId ORDER BY id DESC LIMIT 20`으로 마지막 id 이후로 바로 이어 읽는다. 깊은 페이지로 갈수록 이 차이가 누적된다.

## 4. 장단점 비교

| 항목 | Offset | Cursor |
|---|---|---|
| 구현 난이도 | 단순. 페이지 번호 개념이 익숙 | cursor 값을 클라이언트가 보관해야 함 |
| 깊은 페이지 성능 | 앞 rows를 계속 스캔/정렬 → 느려짐 | 인덱스를 타고 이어 읽기 → 안정적 |
| 데이터 일관성 | 신규 데이터 끼어들면 페이지 일관성 흔들림 | cursorId 기준으로 안정적 |
| 페이지 번호 UX | 직접 매핑 가능 | 직접 매핑 어려움 |

## 5. 테스트 조건

| 항목 | 값 |
|---|---|
| 테이블 | `notification_group_paging_bench` |
| 데이터 | 100,000 rows |
| client 수 | 20 |
| 대상 client | `client-005` |
| 생성일 분포 | 최근 14일 |
| recent window | 최근 7일 (대상 client 해당 row: 2,143건) |
| 인덱스 | `(client_id, created_at)` |
| 측정 | `EXPLAIN ANALYZE` (actual time) |

## 6. 비교 결과

| Query | Actual Time | 읽은 Rows |
|---|---:|---:|
| offset 0 (첫 페이지) | 2.82 ms | — |
| offset 100 | 1.27 ms | 2,143 (전체 스캔 후 정렬) |
| offset 1000 | 1.24 ms | 2,143 (전체 스캔 후 정렬) |
| cursor after 100 | 0.03 ms | ~47 |
| cursor after 1000 | 0.03 ms | ~47 |

> 첫 페이지(offset 0)가 오히려 느린 이유: optimizer가 첫 호출에서 다른 실행 계획을 선택하거나 캐시 상태에 따라 달라질 수 있다. 깊은 페이지에서의 비교가 더 의미 있다.

## 7. 대표 실행 계획

### 7.1 Offset 1000

```text
-> Limit/Offset: 20/1000 row(s)  (cost=496 rows=20) (actual time=1.23..1.24 rows=20 loops=1)
    -> Sort: id DESC, limit input to 1020 row(s) per chunk
       (cost=496 rows=2143) (actual time=1.17..1.21 rows=1020 loops=1)
        -> Filter: client_id = 'client-005' AND created_at >= @from_time
           (cost=496 rows=2143) (actual time=0.026..0.945 rows=2143 loops=1)
            -> Index range scan using idx_ng_paging_client_created
               over (client_id = 'client-005' AND '2026-03-03' <= created_at)
               (cost=496 rows=2143) (actual time=0.023..0.412 rows=2143 loops=1)
```

**동작:** 인덱스로 2,143건을 읽고 → id DESC 정렬 → 1,020번째까지 건너뛴 뒤 → 20건 반환.

### 7.2 Cursor after 1000

```text
-> Limit: 20 row(s)  (cost=496 rows=20) (actual time=0.00958..0.0277 rows=20 loops=1)
    -> Filter: client_id = 'client-005' AND created_at >= @from_time AND id < @cursor1000
       (cost=496 rows=1071) (actual time=0.0095..0.027 rows=20 loops=1)
        -> Index range scan using PRIMARY over (id < 59983) (reverse)
           (cost=496 rows=49665) (actual time=0.00742..0.0148 rows=47 loops=1)
```

**동작:** PK 역순으로 `id < cursorId` 이후를 읽기 시작 → 조건에 맞는 20건을 찾는 즉시 종료. 실제로 47건만 읽었다.

## 8. 해석

Offset은 페이지 깊이와 무관하게 대상 rows 전체(2,143건)를 읽고 정렬한 뒤 일부만 잘라낸다. 데이터가 늘어나면 이 비용이 선형으로 증가한다. Cursor는 `id < cursorId` 조건으로 바로 이어 읽어 47건 수준에서 종료하므로, 페이지 깊이에 거의 영향을 받지 않는다.

현재 대상 client의 최근 7일 row가 2,143건이라 offset도 절대 수치로는 빠르지만(1.24ms), row 수가 수만~수십만으로 늘어나면 차이가 급격히 벌어진다. 무한 스크롤/더보기 패턴에서는 cursor가 구조적으로 유리하다.