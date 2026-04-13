# Day 40 - DB: EXPLAIN, 쿼리 최적화, 커넥션 풀, N+1

## 1. 핵심 질문

> **EXPLAIN 결과에서 가장 먼저 봐야 할 항목은?**

→ 섹션 6에서 상세 답변

---

## 2. 개념 설명

### 2.1 EXPLAIN — 실행 계획 읽는 법

EXPLAIN은 MySQL/PostgreSQL 등에서 쿼리가 **어떤 경로로 실행되는지** 보여주는 명령어다. 옵티마이저가 선택한 실행 계획을 사전에 확인하여 병목을 찾는 데 사용한다.

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 42 AND status = 'PAID';
```

#### type 칼럼 — 접근 방식 (성능 순서: 위가 최악, 아래가 최선)

| type | 설명 | 성능 |
|------|------|------|
| `ALL` | 풀 테이블 스캔. 인덱스를 전혀 사용하지 않음 | ❌ 최악 |
| `index` | 풀 인덱스 스캔. 인덱스 전체를 순회 | ⚠️ 나쁨 |
| `range` | 인덱스 범위 스캔. WHERE에 `>`, `<`, `BETWEEN`, `IN` 등 | 🔶 보통 |
| `ref` | 비고유 인덱스를 사용한 동등 비교 | ✅ 양호 |
| `eq_ref` | 고유 인덱스/PK를 사용한 JOIN. 행 1개 보장 | ✅ 우수 |
| `const` | PK/UNIQUE로 단일 행 조회. 상수 취급 | ✅ 최선 |

#### key 칼럼

실제로 사용된 인덱스 이름. `NULL`이면 인덱스를 사용하지 않았다는 의미로, 인덱스 추가 또는 쿼리 수정이 필요하다.

#### rows 칼럼

옵티마이저가 **예측한 검사 행 수**. 실제 값이 아닌 통계 기반 추정치다. 이 값이 테이블 전체 행 수에 가까우면 풀 스캔에 준하는 비용이 발생한다.

#### Extra 칼럼 — 주요 경고 신호

| Extra 값 | 의미 | 조치 |
|-----------|------|------|
| `Using filesort` | 정렬을 위해 추가 작업 필요 | ORDER BY에 맞는 인덱스 추가 |
| `Using temporary` | 임시 테이블 생성 (GROUP BY, DISTINCT 등) | 인덱스 재설계 또는 쿼리 변경 |
| `Using where` | 스토리지 엔진에서 가져온 후 서버에서 필터링 | 인덱스로 필터링 가능한지 확인 |
| `Using index` | 커버링 인덱스 사용. 테이블 접근 없음 | ✅ 이상적 상태 |
| `Using index condition` | 인덱스 컨디션 푸시다운(ICP) 적용 | ✅ 양호 |

---

### 2.2 쿼리 최적화

#### 인덱스 활용 원칙

```sql
-- ❌ 인덱스 무효화: 칼럼에 함수 적용
SELECT * FROM users WHERE YEAR(created_at) = 2024;

-- ✅ 범위 조건으로 변환
SELECT * FROM users WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
```

```sql
-- ❌ 암묵적 형변환으로 인덱스 무효화
SELECT * FROM users WHERE phone = 01012345678;  -- phone이 VARCHAR인 경우

-- ✅ 타입 일치
SELECT * FROM users WHERE phone = '01012345678';
```

#### 커버링 인덱스

쿼리에 필요한 모든 칼럼이 인덱스에 포함되어 **테이블 접근 없이** 인덱스만으로 결과를 반환하는 기법이다.

```sql
-- 복합 인덱스: (user_id, status, created_at)
-- 아래 쿼리는 커버링 인덱스로 처리됨 (Extra: Using index)
SELECT user_id, status, created_at
FROM orders
WHERE user_id = 42 AND status = 'PAID';
```

#### 서브쿼리 최적화

```sql
-- ❌ 상관 서브쿼리: 외부 행마다 내부 쿼리 실행
SELECT * FROM orders o
WHERE o.amount > (SELECT AVG(amount) FROM orders WHERE user_id = o.user_id);

-- ✅ JOIN으로 변환
SELECT o.*
FROM orders o
JOIN (SELECT user_id, AVG(amount) AS avg_amt FROM orders GROUP BY user_id) a
  ON o.user_id = a.user_id
WHERE o.amount > a.avg_amt;
```

#### 페이지네이션: Offset vs Cursor

```sql
-- ❌ Offset 방식: 페이지가 깊어질수록 느려짐 (앞의 행을 모두 스캔 후 버림)
SELECT * FROM posts ORDER BY id DESC LIMIT 20 OFFSET 100000;

-- ✅ Cursor 방식: 마지막으로 본 id 기준으로 조회
SELECT * FROM posts WHERE id < 900000 ORDER BY id DESC LIMIT 20;
```

| 비교 항목 | Offset | Cursor |
|-----------|--------|--------|
| 깊은 페이지 성능 | O(offset + limit) | O(limit) |
| 임의 페이지 접근 | 가능 | 불가 |
| 실시간 데이터 정합성 | 중복/누락 가능 | 안정적 |

---

### 2.3 커넥션 풀

#### 왜 필요한가?

DB 커넥션 생성은 TCP 핸드셰이크 → 인증 → 세션 초기화를 거치며 **수십~수백 ms**가 소요된다. 매 요청마다 커넥션을 생성/해제하면 성능이 급격히 저하된다. 커넥션 풀은 미리 생성한 커넥션을 재사용하여 이 오버헤드를 제거한다.

```
[Application Thread 1] ──┐
[Application Thread 2] ──┼──→ [Connection Pool] ──→ [Database]
[Application Thread 3] ──┘     (미리 생성된 N개)
```

#### HikariCP (Java/Spring 기본 커넥션 풀)

```yaml
# application.yml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000   # 커넥션 대기 최대 시간 (ms)
      idle-timeout: 600000        # 유휴 커넥션 유지 시간
      max-lifetime: 1800000       # 커넥션 최대 수명
      leak-detection-threshold: 2000  # 누수 감지 임계값 (ms)
```

#### 풀 크기 설정 공식

HikariCP 공식 위키 권장 공식:

```
pool_size = (core_count * 2) + effective_spindle_count
```

- `core_count`: CPU 코어 수
- `effective_spindle_count`: 디스크 스핀들 수 (SSD는 보통 1)
- 예: 4코어 서버 → `(4 * 2) + 1 = 9`

> 풀 크기를 무작정 늘리면 DB 측 커넥션 한계 초과, 컨텍스트 스위칭 증가, 메모리 낭비가 발생한다. **작은 풀이 오히려 빠르다.**

#### 커넥션 누수

커넥션을 빌려간 후 반환하지 않는 현상. `try-with-resources` 미사용, 예외 발생 시 `close()` 누락 등이 원인이다.

```java
// ❌ 누수 위험
Connection conn = dataSource.getConnection();
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT 1");
// 예외 발생 시 conn이 반환되지 않음

// ✅ try-with-resources로 안전하게 반환
try (Connection conn = dataSource.getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT 1")) {
    // 처리
}
```

---

### 2.4 N+1 문제

#### 정의

1개의 쿼리로 N개의 부모 엔티티를 조회한 후, 각 부모의 연관 엔티티를 조회하기 위해 **N개의 추가 쿼리**가 발생하는 현상. 총 `1 + N`번의 쿼리가 실행된다.

```
1번: SELECT * FROM users;                    -- 유저 100명 조회
2번: SELECT * FROM orders WHERE user_id = 1;  -- 유저 1의 주문
3번: SELECT * FROM orders WHERE user_id = 2;  -- 유저 2의 주문
...
101번: SELECT * FROM orders WHERE user_id = 100;
```

#### ORM에서 발생 원인

대부분의 ORM은 기본적으로 **Lazy Loading**을 사용한다. 연관 엔티티에 접근하는 시점에 쿼리가 발생하므로, 루프 안에서 연관 객체에 접근하면 N+1이 발생한다.

#### 해결법

| 방법 | 설명 | 장단점 |
|------|------|--------|
| Eager Loading | 처음부터 연관 데이터를 함께 로드 | 불필요한 데이터도 로드될 수 있음 |
| JOIN Fetch | JPQL/QueryDSL에서 명시적 JOIN | 가장 일반적인 해결법 |
| Batch Size | IN 절로 묶어서 조회 | 설정만으로 적용 가능, 유연함 |
| EntityGraph | JPA 표준 방식으로 로딩 전략 지정 | 선언적이고 재사용 가능 |

---

### 2.5 슬로우 쿼리

#### 정의

설정된 임계값(보통 1~2초)을 초과하는 실행 시간을 가진 쿼리.

#### 발견 방법

```sql
-- MySQL: 슬로우 쿼리 로그 활성화
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- 1초 이상 쿼리 기록
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';
```

```sql
-- PostgreSQL: pg_stat_statements 확장
CREATE EXTENSION pg_stat_statements;

SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

#### 해결 전략

1. `EXPLAIN ANALYZE`로 실행 계획 확인
2. 누락된 인덱스 추가
3. 불필요한 칼럼 제거 (`SELECT *` → 필요한 칼럼만)
4. 서브쿼리를 JOIN으로 변환
5. 대량 데이터 처리 시 배치 분할
6. 읽기 전용 쿼리는 Read Replica로 분산

---

## 3. 예시

### 3.1 EXPLAIN 결과 해석 예제

#### 예제 1: 풀 테이블 스캔 (최악)

```sql
EXPLAIN SELECT * FROM orders WHERE YEAR(created_at) = 2024;
```

```
+----+------+------+------+---------+------+--------+-------------+
| id | type | key  | rows | filtered| ref  | Extra               |
+----+------+------+------+---------+------+---------------------+
|  1 | ALL  | NULL | 500000| 100.00 | NULL | Using where         |
+----+------+------+------+---------+------+---------------------+
```

- `type: ALL` → 풀 테이블 스캔. 50만 행 전체를 읽음
- `key: NULL` → 인덱스 미사용
- 원인: `YEAR()` 함수가 인덱스를 무효화
- 해결: 범위 조건으로 변환 후 `created_at` 인덱스 활용

#### 예제 2: 범위 스캔 + 커버링 인덱스 (양호)

```sql
-- 인덱스: idx_orders_user_status (user_id, status, amount)
EXPLAIN SELECT user_id, status, amount FROM orders WHERE user_id = 42 AND status IN ('PAID','SHIPPED');
```

```
+----+-------+------------------------+------+---------+------+-------------+
| id | type  | key                    | rows | filtered| ref  | Extra       |
+----+-------+------------------------+------+---------+------+-------------+
|  1 | range | idx_orders_user_status |   15 |  100.00 | NULL | Using index |
+----+-------+------------------------+------+---------+------+-------------+
```

- `type: range` → IN 절로 인한 범위 스캔
- `key: idx_orders_user_status` → 복합 인덱스 사용
- `rows: 15` → 15행만 검사
- `Extra: Using index` → 커버링 인덱스. 테이블 접근 없음 ✅

#### 예제 3: JOIN에서의 eq_ref (우수)

```sql
EXPLAIN SELECT u.name, o.amount
FROM orders o
JOIN users u ON u.id = o.user_id
WHERE o.status = 'PAID';
```

```
+----+--------+------+---------+------+---------+---------------------+
| id | table  | type | key     | rows | filtered| Extra               |
+----+--------+------+---------+------+---------+---------------------+
|  1 | o      | ref  | idx_status |  200 | 100.00 | NULL               |
|  1 | u      | eq_ref| PRIMARY |    1 |  100.00 | NULL               |
+----+--------+------+---------+------+---------+---------------------+
```

- `orders` 테이블: `ref` 타입으로 status 인덱스 사용, 200행 검사
- `users` 테이블: `eq_ref` 타입으로 PK 조인, 행마다 정확히 1행 매칭 ✅

---

### 3.2 N+1 발생/해결 코드

#### JPA (Java/Spring)

```java
// ❌ N+1 발생: Lazy Loading + 루프 접근
List<User> users = userRepository.findAll(); // 1번 쿼리
for (User user : users) {
    List<Order> orders = user.getOrders(); // 유저마다 1번씩 = N번 쿼리
}
```

```java
// ✅ 해결 1: JOIN Fetch (JPQL)
@Query("SELECT u FROM User u JOIN FETCH u.orders")
List<User> findAllWithOrders();
```

```java
// ✅ 해결 2: @BatchSize
@Entity
public class User {
    @OneToMany(mappedBy = "user")
    @BatchSize(size = 100)  // IN 절로 100개씩 묶어서 조회
    private List<Order> orders;
}
```

```java
// ✅ 해결 3: EntityGraph
@EntityGraph(attributePaths = {"orders"})
List<User> findAll();
```

#### Django (Python)

```python
# ❌ N+1 발생
users = User.objects.all()  # 1번 쿼리
for user in users:
    print(user.orders.all())  # 유저마다 1번씩 = N번 쿼리
```

```python
# ✅ 해결 1: select_related (FK, OneToOne → JOIN)
users = User.objects.select_related('profile').all()

# ✅ 해결 2: prefetch_related (ManyToMany, Reverse FK → 별도 쿼리 + 파이썬에서 조합)
users = User.objects.prefetch_related('orders').all()
# 실행되는 쿼리: SELECT * FROM users; + SELECT * FROM orders WHERE user_id IN (1,2,3,...);
```

---

### 3.3 슬로우 쿼리 개선 전후 비교

#### 개선 전

```sql
-- 실행 시간: 4.2초
SELECT u.name, COUNT(o.id) AS order_count, SUM(o.amount) AS total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.created_at >= '2024-01-01'
GROUP BY u.id
ORDER BY total DESC
LIMIT 20 OFFSET 50000;
```

문제점:
- `OFFSET 50000`: 5만 행 스캔 후 버림
- `GROUP BY u.id` + `ORDER BY total DESC`: filesort + temporary 발생
- `o.created_at`에 인덱스 없음

#### 개선 후

```sql
-- 1단계: 인덱스 추가
CREATE INDEX idx_orders_created_user ON orders(created_at, user_id, amount);

-- 2단계: 커서 기반 페이지네이션 + 서브쿼리 최적화
-- 실행 시간: 0.05초
SELECT u.name, sub.order_count, sub.total
FROM (
    SELECT user_id, COUNT(*) AS order_count, SUM(amount) AS total
    FROM orders
    WHERE created_at >= '2024-01-01'
    GROUP BY user_id
    ORDER BY total DESC
    LIMIT 20
) sub
JOIN users u ON u.id = sub.user_id
ORDER BY sub.total DESC;
```

| 항목 | 개선 전 | 개선 후 |
|------|---------|---------|
| 실행 시간 | 4.2초 | 0.05초 |
| 스캔 행 수 | ~500,000 | ~20,000 |
| Extra | Using filesort; Using temporary | Using index |

---

## 4. CS 활용

### APM 모니터링

- Datadog, New Relic, Pinpoint 등으로 **쿼리별 실행 시간, 호출 빈도, 에러율**을 실시간 추적
- 슬로우 쿼리 알림 설정: 임계값 초과 시 Slack/PagerDuty 알림
- N+1 탐지: 동일 패턴 쿼리가 짧은 시간에 반복 호출되는지 모니터링

### 쿼리 리뷰 문화

- PR에 쿼리 변경이 포함되면 **EXPLAIN 결과를 함께 첨부**하는 규칙
- ORM이 생성하는 실제 SQL을 로그로 확인하는 습관 (`show_sql`, `django-debug-toolbar`)
- 쿼리 수 제한 정책: 단일 API 요청에서 쿼리 N개 이상 발생 시 경고

### DB 마이그레이션 시 성능 검증

- 스키마 변경 전후 주요 쿼리의 EXPLAIN 비교
- 대용량 테이블 ALTER 시 `pt-online-schema-change` 또는 `gh-ost` 사용
- 인덱스 추가/삭제 시 프로덕션 트래픽 규모의 부하 테스트 수행
- Read Replica에서 먼저 테스트 후 Primary에 적용

---

## 5. 면접 질문 & 답변

### Q1. EXPLAIN에서 type이 ALL인 쿼리를 발견했습니다. 어떻게 개선하시겠습니까?

**A:** `type: ALL`은 풀 테이블 스캔을 의미합니다. 개선 순서는 다음과 같습니다:

1. WHERE 절의 조건 칼럼에 인덱스가 있는지 확인
2. 인덱스가 있는데 사용되지 않는다면 원인 파악 — 칼럼에 함수 적용, 암묵적 형변환, `OR` 조건, `LIKE '%...'` 등이 인덱스를 무효화
3. 적절한 인덱스 추가 (단일 또는 복합 인덱스)
4. 복합 인덱스의 경우 **왼쪽 접두사 규칙(Leftmost Prefix Rule)**을 준수하여 칼럼 순서 결정
5. 개선 후 EXPLAIN으로 type이 `range` 이상으로 변경되었는지 확인

### Q2. N+1 문제를 설명하고, 실무에서 어떻게 해결하셨는지 말씀해주세요.

**A:** N+1은 1번의 목록 조회 후 각 항목의 연관 데이터를 개별 조회하여 총 N+1번의 쿼리가 발생하는 문제입니다. ORM의 Lazy Loading이 주요 원인입니다.

실무 해결 방법:
- JPA: `JOIN FETCH`로 한 번의 쿼리로 연관 데이터를 함께 조회. 컬렉션이 여러 개면 `@BatchSize`로 IN 절 배치 처리
- Django: `select_related`(FK/OneToOne)와 `prefetch_related`(M2M/역참조)를 상황에 맞게 사용
- 근본적으로는 APM 도구로 쿼리 수를 모니터링하고, 개발 환경에서 쿼리 카운트 테스트를 작성하여 회귀를 방지

### Q3. 커넥션 풀 크기를 어떻게 결정하시겠습니까?

**A:** HikariCP 권장 공식 `(CPU 코어 수 × 2) + 디스크 스핀들 수`를 기준으로 시작합니다. 4코어 서버라면 약 9~10개가 적정합니다.

핵심 원칙:
- 풀 크기를 무작정 늘리면 DB 측 `max_connections` 초과, OS 컨텍스트 스위칭 증가로 오히려 성능이 저하됩니다
- 여러 애플리케이션 인스턴스가 하나의 DB를 공유하면 `DB max_connections / 인스턴스 수`를 고려해야 합니다
- 부하 테스트로 실제 처리량과 응답 시간을 측정하며 점진적으로 조정합니다
- `leak-detection-threshold`를 설정하여 커넥션 누수를 조기에 발견합니다

---

## 6. 핵심 질문 답변

> **EXPLAIN 결과에서 가장 먼저 봐야 할 항목은?**

### 1순위: type 칼럼

쿼리의 **접근 방식**을 나타내며, 성능에 가장 직접적인 영향을 준다.

```
성능: const > eq_ref > ref > range > index > ALL
       최선 ─────────────────────────────→ 최악
```

- `ALL`이 보이면 즉시 인덱스 추가를 검토
- `index`도 풀 인덱스 스캔이므로 대용량 테이블에서는 문제
- 최소 `range` 이상을 목표로 최적화

### 2순위: rows 칼럼

옵티마이저가 예측한 **검사 행 수**. 이 값이 클수록 비용이 높다.

- 테이블 전체 행 수 대비 rows 비율을 확인
- JOIN이 있으면 각 테이블의 rows를 **곱한 값**이 총 비용에 가까움
- `EXPLAIN ANALYZE`로 예측값과 실제값의 차이를 비교 (통계가 오래되면 `ANALYZE TABLE` 실행)

### 3순위: Extra 칼럼 — 경고 신호

| 경고 신호 | 위험도 | 의미 |
|-----------|--------|------|
| `Using filesort` | 🔴 높음 | 인덱스로 정렬 불가. 메모리/디스크에서 별도 정렬 수행 |
| `Using temporary` | 🔴 높음 | 임시 테이블 생성. GROUP BY, DISTINCT, UNION 등에서 발생 |
| `Using where` | 🟡 중간 | 스토리지 엔진 레벨이 아닌 서버 레벨에서 필터링. 인덱스가 조건을 완전히 커버하지 못함 |
| `Using join buffer` | 🟡 중간 | JOIN 시 인덱스 미사용으로 버퍼 사용 |

| 긍정 신호 | 의미 |
|-----------|------|
| `Using index` | ✅ 커버링 인덱스. 테이블 접근 없이 인덱스만으로 처리 |
| `Using index condition` | ✅ ICP(Index Condition Pushdown) 적용 |

**실전 점검 순서 요약:**

```
1. type이 ALL/index인가? → 인덱스 추가/수정
2. rows가 비정상적으로 큰가? → 조건절 최적화, 통계 갱신
3. Extra에 filesort/temporary가 있는가? → ORDER BY/GROUP BY 인덱스 정렬 활용
4. key가 NULL인가? → 인덱스 누락 또는 무효화 원인 파악
```
