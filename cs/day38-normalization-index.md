# Day 38 - DB: 정규화, JOIN, 인덱스 (B-Tree, B+Tree)

> 📅 71일 CS 커리큘럼 | DB 섹션 시작  
> 🔗 Day 12 트리 자료구조 개념과 연결 — B-Tree/B+Tree는 트리의 실전 응용이다

---

## 1. 핵심 질문

> **B+Tree가 B-Tree보다 DB 인덱스에 적합한 이유는?**

이 질문에 대한 답을 끝까지 읽으며 스스로 구성해보자. 최종 답변은 섹션 6에서 정리한다.

**힌트:** Day 12에서 학습한 트리의 핵심 성질을 떠올려보자.
- 균형 트리의 탐색 시간 복잡도: `O(log N)`
- 노드 내 키 정렬 → 이진 탐색 가능
- B-Tree는 이 개념을 **다진 트리(m-way tree)**로 확장한 것이다

핵심 비교 포인트:
| 관점 | B-Tree | B+Tree |
|------|--------|--------|
| 데이터 저장 위치 | 내부 노드 + 리프 노드 | **리프 노드에만** |
| 리프 노드 연결 | 없음 | **연결 리스트** |
| 범위 검색 | 트리 재탐색 필요 | 리프 순차 스캔 |
| 내부 노드 크기 | 큼 (데이터 포함) | 작음 (키만 저장) |
| 팬아웃(Fan-out) | 낮음 | **높음** → 트리 높이 낮음 |


---

## 2. 개념 설명

### 2.1 정규화 (Normalization)

정규화란 **데이터 중복을 제거**하고 **이상 현상(Anomaly)**을 방지하기 위해 릴레이션을 분해하는 과정이다.

#### 이상 현상 (Anomaly)

| 종류 | 설명 |
|------|------|
| 삽입 이상 | 불필요한 데이터를 함께 삽입해야 함 |
| 갱신 이상 | 일부 튜플만 수정 시 데이터 불일치 |
| 삭제 이상 | 필요한 데이터가 함께 삭제됨 |

#### 정규형 단계

**제1정규형 (1NF)** — 원자값(Atomic Value)
- 모든 속성 값이 더 이상 분해할 수 없는 원자값이어야 한다
- 반복 그룹(Repeating Group) 제거

```
❌ 비정규형
| 학생ID | 이름   | 수강과목          |
|--------|--------|-------------------|
| 1      | 김철수 | DB, 알고리즘      |

✅ 1NF
| 학생ID | 이름   | 수강과목   |
|--------|--------|------------|
| 1      | 김철수 | DB         |
| 1      | 김철수 | 알고리즘   |
```

**제2정규형 (2NF)** — 부분 함수 종속 제거
- 1NF 만족 + 기본키의 **일부 속성**에만 종속되는 속성 제거
- 복합키일 때만 의미가 있다

```
❌ 1NF (부분 종속 존재)
| 학생ID | 과목ID | 학생이름 | 성적 |
  PK: {학생ID, 과목ID}
  학생이름 → 학생ID에만 종속 (부분 종속)

✅ 2NF — 테이블 분리
[학생] 학생ID → 학생이름
[수강] {학생ID, 과목ID} → 성적
```

**제3정규형 (3NF)** — 이행 함수 종속 제거
- 2NF 만족 + A → B → C 에서 A → C (이행 종속) 제거

```
❌ 2NF (이행 종속 존재)
| 학생ID | 학과ID | 학과명 |
  학생ID → 학과ID → 학과명 (이행 종속)

✅ 3NF — 테이블 분리
[학생] 학생ID → 학과ID
[학과] 학과ID → 학과명
```

**BCNF (Boyce-Codd Normal Form)**
- 3NF 만족 + 모든 결정자가 후보키여야 한다
- 3NF에서 놓치는 경우: 후보키가 아닌 속성이 결정자일 때

※ 전제: 한 학생은 하나의 지도교수에게만 배정된다고 가정

```
❌ 3NF이지만 BCNF 위반
| 학생ID | 과목   | 교수   |
  {학생ID, 과목} → 교수
  교수 → 과목  (교수는 후보키가 아닌데 결정자)

✅ BCNF
[교수배정] 학생ID → 교수
[교수과목] 교수 → 과목
```

#### 반정규화 (Denormalization)

정규화의 **역방향** — 의도적으로 중복을 허용하여 **읽기 성능을 향상**시킨다.

**왜 하는가?**
- JOIN 비용이 과도할 때
- 읽기 빈도 >> 쓰기 빈도인 경우
- 실시간 집계/리포팅 테이블

**언제 하는가?**
- 정규화를 **먼저 완료**한 후, 성능 병목이 확인되었을 때
- 캐시 테이블, 요약 테이블, 미리 계산된 컬럼 추가

```sql
-- 반정규화 예: 주문 테이블에 고객명 중복 저장
ALTER TABLE orders ADD COLUMN customer_name VARCHAR(100);

-- 장점: JOIN 없이 바로 조회
SELECT order_id, customer_name, total FROM orders;

-- 단점: 고객명 변경 시 orders 테이블도 갱신 필요
```


### 2.2 JOIN

#### JOIN 유형

```sql
-- 예제 테이블
-- employees: {id, name, dept_id}
-- departments: {id, dept_name}

-- INNER JOIN: 양쪽 모두 매칭되는 행만
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- LEFT OUTER JOIN: 왼쪽 테이블 전체 + 매칭되는 오른쪽
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
-- dept_id가 NULL인 직원도 포함 (dept_name = NULL)

-- RIGHT OUTER JOIN: 오른쪽 테이블 전체 + 매칭되는 왼쪽
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
-- 직원이 없는 부서도 포함

-- FULL OUTER JOIN: 양쪽 모두 전체
SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;

-- CROSS JOIN: 카르테시안 곱 (M × N 행)
SELECT e.name, d.dept_name
FROM employees e
CROSS JOIN departments d;
```

**벤 다이어그램 시각화:**
```
INNER:       LEFT:        RIGHT:       FULL:
  ┌───┐       ┌───┐       ┌───┐       ┌───┐
 ┌┤███├┐     ┌┤███├┐     ┌┤███├┐     ┌┤███├┐
 │└───┘│     │└───┘│     │└───┘│     │└───┘│
 │ A∩B │     │█A█∩B│     │A∩█B█│     │█A█∩█B█│
 └─────┘     └─────┘     └─────┘     └─────┘
```

#### JOIN 실행 방식 (물리적 조인 알고리즘)

**1. Nested Loop Join**
```
for each row r in 외부 테이블:
    for each row s in 내부 테이블:
        if r.key == s.key:
            emit(r, s)
```
- 시간 복잡도: `O(M × N)`
- 내부 테이블에 **인덱스가 있으면** `O(M × log N)`
- 소규모 테이블 또는 인덱스 존재 시 유리

**2. Hash Join**
```
-- Build Phase
hash_table = {}
for each row s in 작은 테이블:
    hash_table[hash(s.key)] = s

-- Probe Phase
for each row r in 큰 테이블:
    if hash(r.key) in hash_table:
        emit(r, hash_table[hash(r.key)])
```
- 시간 복잡도: `O(M + N)`
- 등가 조인(=)에서만 사용 가능
- 메모리에 해시 테이블이 들어가야 함 → 작은 테이블을 Build

**3. Sort-Merge Join**
```
-- Sort Phase
sort 외부 테이블 by key
sort 내부 테이블 by key

-- Merge Phase (투 포인터)
i, j = 0, 0
while i < M and j < N:
    if outer[i].key == inner[j].key:
        emit(outer[i], inner[j])
    elif outer[i].key < inner[j].key:
        i++
    else:
        j++
```
- 시간 복잡도: `O(M log M + N log N)` (정렬) + `O(M + N)` (병합)
- 이미 정렬된 데이터(인덱스)가 있으면 매우 효율적
- 범위 조인에도 사용 가능

| 알고리즘 | 최적 상황 | 등가 조인 | 범위 조인 |
|----------|-----------|-----------|-----------|
| Nested Loop | 소규모, 인덱스 존재 | ✅ | ✅ |
| Hash Join | 대규모, 등가 조인 | ✅ | ❌ |
| Sort-Merge | 정렬된 대규모 데이터 | ✅ | ✅ |


### 2.3 인덱스 (Index)

인덱스는 **검색 속도를 높이기 위한 자료구조**다. 책의 색인(Index)과 동일한 개념.

#### B-Tree 구조 (Day 12 트리 개념 확장)

Day 12에서 배운 이진 탐색 트리(BST)를 일반화한 것이 B-Tree다.
- 각 노드가 **여러 개의 키**를 가짐 (차수 m → 최대 m-1개 키)
- 모든 리프 노드가 **같은 레벨** (균형 트리)
- 데이터가 **내부 노드와 리프 노드 모두**에 저장

```
              [30 | 60]                    ← 루트 (내부 노드, 데이터 포함)
             /    |    \
      [10|20]  [40|50]  [70|80|90]         ← 리프 노드 (데이터 포함)
```
- 키 30을 찾으면 → 루트에서 바로 발견 (트리 탐색 종료)
- 키 50을 찾으면 → 루트 → 중간 자식 → 발견

#### B+Tree 구조 (DB 인덱스의 표준)

B-Tree를 개선한 구조:
- **내부 노드**: 키만 저장 (라우팅 역할)
- **리프 노드**: 모든 데이터(또는 데이터 포인터) 저장
- **리프 노드끼리 연결 리스트**로 연결

```
              [30 | 60]                    ← 내부 노드 (키만, 데이터 없음)
             /    |    \
      [10|20] → [30|40|50] → [60|70|80]   ← 리프 노드 (데이터 저장, 연결 리스트)
```

**범위 검색 예시: WHERE id BETWEEN 25 AND 55**
```
1. 루트에서 25 탐색 → 왼쪽 자식으로
2. [10|20] 리프 도달 → 25 없음 → 연결 리스트로 다음 리프 이동
3. [30|40|50] → 30, 40, 50 순차 스캔
4. 다음 리프 [60|70|80] → 60 > 55 → 스캔 종료

결과: 30, 40, 50 (트리 재탐색 없이 리프만 순회)
```

#### 클러스터드 vs 논클러스터드 인덱스

| 구분 | 클러스터드 인덱스 | 논클러스터드 인덱스 |
|------|-------------------|---------------------|
| 데이터 정렬 | 인덱스 순서 = 물리적 저장 순서 | 별도의 인덱스 구조 |
| 테이블당 개수 | **1개만** 가능 | 여러 개 가능 |
| 리프 노드 | 실제 데이터 행 | 데이터 행의 포인터(RID) |
| 비유 | 사전 (알파벳 순 정렬) | 책 뒤의 색인 (페이지 번호) |

```sql
-- MySQL InnoDB: PK가 자동으로 클러스터드 인덱스
CREATE TABLE users (
    id INT PRIMARY KEY,        -- 클러스터드 인덱스
    email VARCHAR(255),
    name VARCHAR(100)
);

CREATE INDEX idx_email ON users(email);  -- 논클러스터드 인덱스
```

#### 커버링 인덱스 (Covering Index)

쿼리에 필요한 모든 컬럼이 인덱스에 포함되어 **테이블 접근 없이** 인덱스만으로 결과 반환.

```sql
-- 복합 인덱스 생성
CREATE INDEX idx_cover ON orders(customer_id, order_date, total);

-- 커버링 인덱스로 처리됨 (테이블 접근 X)
SELECT customer_id, order_date, total
FROM orders
WHERE customer_id = 100;

-- EXPLAIN 결과에서 Extra: Using index 확인
```

#### 복합 인덱스와 최좌선 원칙 (Leftmost Prefix Rule)

```sql
CREATE INDEX idx_abc ON table1(a, b, c);

-- ✅ 인덱스 사용
WHERE a = 1
WHERE a = 1 AND b = 2
WHERE a = 1 AND b = 2 AND c = 3

-- ❌ 인덱스 미사용 (a가 빠짐)
WHERE b = 2
WHERE b = 2 AND c = 3
WHERE c = 3
```

#### 인덱스 선택 기준

```
✅ 인덱스를 걸어야 할 때:
  - WHERE, JOIN, ORDER BY에 자주 사용되는 컬럼
  - 카디널리티(Cardinality)가 높은 컬럼 (고유값이 많은)
  - 선택도(Selectivity)가 낮은 컬럼 (조회 결과가 전체의 소수)

❌ 인덱스를 피해야 할 때:
  - 데이터가 적은 테이블
  - INSERT/UPDATE/DELETE가 빈번한 컬럼
  - 카디널리티가 낮은 컬럼 (예: 성별 M/F)
  - 자주 변경되는 컬럼
```


---

## 3. 예시

### 3.1 정규화 단계별 변환 예제

**원본 테이블: 수강신청**
```
| 학생ID | 학생명 | 학과  | 학과장 | 과목코드 | 과목명     | 교수  | 성적 |
|--------|--------|-------|--------|----------|------------|-------|------|
| 1      | 김철수 | CS    | 이교수 | DB01     | 데이터베이스| 박교수| A    |
| 1      | 김철수 | CS    | 이교수 | AL01     | 알고리즘   | 최교수| B+   |
| 2      | 박영희 | EE    | 정교수 | DB01     | 데이터베이스| 박교수| A+   |
```

**→ 1NF:** 이미 원자값 (만족)

**→ 2NF:** PK = {학생ID, 과목코드}
```
부분 종속 제거:
  학생ID → 학생명, 학과, 학과장  (학생ID에만 종속)
  과목코드 → 과목명, 교수        (과목코드에만 종속)

[학생]     학생ID | 학생명 | 학과 | 학과장
[과목]     과목코드 | 과목명 | 교수
[수강]     학생ID | 과목코드 | 성적
```

**→ 3NF:** 이행 종속 제거
```
  학생ID → 학과 → 학과장  (이행 종속)

[학생]     학생ID | 학생명 | 학과코드
[학과]     학과코드 | 학과명 | 학과장
[과목]     과목코드 | 과목명 | 교수
[수강]     학생ID | 과목코드 | 성적
```

**→ BCNF:** 모든 결정자가 후보키인지 확인
```
  교수 → 과목명 (교수가 결정자이지만 후보키가 아님)

[학생]     학생ID | 학생명 | 학과코드
[학과]     학과코드 | 학과명 | 학과장
[교수과목]  교수 | 과목명
[과목]     과목코드 | 교수
[수강]     학생ID | 과목코드 | 성적
```

### 3.2 JOIN 실행 계획 비교

```sql
-- 테스트 쿼리
SELECT o.order_id, c.name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
WHERE c.region = 'SEOUL';
```

```
EXPLAIN 결과 비교:

Case 1: customers.id에 인덱스 없음
┌─────────────────────────────────────────────┐
│ Hash Join  (cost=450.00)                    │
│   → Seq Scan on customers (filter: SEOUL)   │
│   → Seq Scan on orders                      │
└─────────────────────────────────────────────┘

Case 2: customers.id에 PK 인덱스 존재
┌─────────────────────────────────────────────┐
│ Nested Loop  (cost=12.50)                   │
│   → Seq Scan on customers (filter: SEOUL)   │
│   → Index Scan on orders (idx_customer_id)  │
└─────────────────────────────────────────────┘

Case 3: 양쪽 모두 인덱스 + 대용량 데이터
┌─────────────────────────────────────────────┐
│ Merge Join  (cost=85.00)                    │
│   → Index Scan on customers (filter: SEOUL) │
│   → Index Scan on orders (idx_customer_id)  │
└─────────────────────────────────────────────┘
```

### 3.3 B+Tree 검색/삽입 과정 시각화

**검색: key = 45 찾기 (차수 m=3)**
```
Step 1: 루트 노드 [30 | 60]
        45 > 30, 45 < 60 → 중간 포인터

Step 2: 내부 노드 [35 | 50]
        45 > 35, 45 < 50 → 중간 포인터

Step 3: 리프 노드 [40 | 45 | 48]
        45 발견! → 해당 데이터 포인터 반환

탐색 경로:
[30|60] → [35|50] → [40|45|48] ✓
                          ↑ 발견
디스크 I/O: 3회 (트리 높이만큼)
```

**삽입: key = 25 삽입**
```
Before:
              [30 | 60]
             /    |    \
      [10|20] → [30|40|50] → [60|70|80]

Step 1: 25의 위치 탐색 → [10|20] 리프
Step 2: [10|20]에 25 삽입 → [10|20|25] (공간 있음, 완료)

After:
              [30 | 60]
             /    |    \
   [10|20|25] → [30|40|50] → [60|70|80]
```

**삽입: key = 55 삽입 (리프 분할 발생)**
```
Before:
              [30 | 60]
             /    |    \
   [10|20|25] → [30|40|50] → [60|70|80]

Step 1: 55의 위치 탐색 → [30|40|50] 리프 (가득 참!)
Step 2: 삽입 후 [30|40|50|55] → 분할 필요
Step 3: 중간값 50을 부모로 올림, 리프 분할

After:
           [30 | 50 | 60]
          /    |    |    \
  [10|20|25]→[30|40]→[50|55]→[60|70|80]
```


---

## 4. CS 활용

### 4.1 ORM과 정규화

```python
# Django ORM — 정규화된 모델 설계
class Department(models.Model):
    name = models.CharField(max_length=100)
    head = models.CharField(max_length=100)

class Student(models.Model):
    name = models.CharField(max_length=100)
    department = models.ForeignKey(Department, on_delete=models.CASCADE)

class Course(models.Model):
    name = models.CharField(max_length=100)
    professor = models.CharField(max_length=100)

class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    grade = models.CharField(max_length=2)
```

**ORM의 N+1 문제와 JOIN:**
```python
# ❌ N+1 문제 — 학생마다 추가 쿼리 발생
for enrollment in Enrollment.objects.all():
    print(enrollment.student.name)  # 매번 SELECT 실행

# ✅ select_related — SQL JOIN으로 변환
enrollments = Enrollment.objects.select_related('student', 'course').all()
# 단일 쿼리: SELECT ... FROM enrollment
#             INNER JOIN student ON ...
#             INNER JOIN course ON ...
```

### 4.2 인덱스 튜닝 실무

```sql
-- 1. 슬로우 쿼리 확인
SHOW VARIABLES LIKE 'slow_query_log';
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- 1초 이상

-- 2. 실행 계획 분석
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE customer_id = 100 AND status = 'SHIPPED'
ORDER BY created_at DESC
LIMIT 10;

-- 3. 복합 인덱스 설계 (등호 → 범위 → 정렬 순서)
CREATE INDEX idx_orders_opt
ON orders(customer_id, status, created_at DESC);

-- 4. 인덱스 사용 현황 모니터링 (MySQL)
SELECT * FROM sys.schema_unused_indexes;
SELECT * FROM sys.schema_redundant_indexes;
```

**인덱스 튜닝 체크리스트:**
```
□ WHERE 절 컬럼에 인덱스가 있는가?
□ 복합 인덱스의 컬럼 순서가 쿼리 패턴과 일치하는가?
□ 커버링 인덱스로 테이블 접근을 줄일 수 있는가?
□ 사용되지 않는 인덱스가 있는가? (쓰기 성능 저하)
□ 인덱스 카디널리티가 충분히 높은가?
```

### 4.3 파티셔닝과 인덱스

```sql
-- 범위 파티셔닝: 날짜 기준
CREATE TABLE orders (
    id BIGINT,
    customer_id INT,
    order_date DATE,
    total DECIMAL(10,2)
) PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025)
);

-- 파티션 프루닝: 해당 파티션만 스캔
SELECT * FROM orders WHERE order_date = '2024-03-15';
-- → p2024 파티션만 검색 (나머지 파티션 무시)
```

**파티셔닝 + 인덱스 전략:**
- 로컬 인덱스: 각 파티션 내에서 독립적 인덱스
- 글로벌 인덱스: 전체 테이블에 걸친 인덱스 (파티션 관리 시 재구성 필요)
- 파티션 키를 WHERE 절에 포함해야 파티션 프루닝 효과

---

## 5. 면접 질문 & 답변

### Q1. 정규화와 반정규화의 트레이드오프를 설명하세요.

**A:**
정규화는 데이터 중복을 제거하여 삽입/갱신/삭제 이상을 방지합니다. 데이터 무결성이 보장되고 저장 공간이 절약됩니다. 그러나 테이블이 많이 분리되면 JOIN 연산이 증가하여 읽기 성능이 저하될 수 있습니다.

반정규화는 의도적으로 중복을 허용하여 JOIN을 줄이고 읽기 성능을 향상시킵니다. 대신 데이터 일관성 유지 비용이 증가하고, 쓰기 시 여러 곳을 갱신해야 합니다.

실무에서는 **정규화를 먼저 수행**한 후, 성능 테스트를 통해 병목이 확인된 부분만 선택적으로 반정규화합니다. 캐시 테이블, 요약 테이블, 미리 계산된 컬럼 등이 대표적인 반정규화 기법입니다.

### Q2. 인덱스를 걸었는데 쿼리가 느린 경우, 원인은 무엇일까요?

**A:**
여러 원인이 있습니다:

1. **인덱스 미사용**: 컬럼에 함수를 적용하거나(`WHERE YEAR(date) = 2024`), 암시적 타입 변환이 발생하면 인덱스를 타지 않습니다.
2. **복합 인덱스 순서 불일치**: 최좌선 원칙(Leftmost Prefix)을 위반하면 인덱스가 사용되지 않습니다.
3. **낮은 선택도**: 인덱스 스캔 후 대부분의 행을 반환하면 옵티마이저가 Full Scan을 선택합니다.
4. **테이블 접근 비용**: 논클러스터드 인덱스에서 많은 행을 조회하면 랜덤 I/O가 과다 발생합니다. 커버링 인덱스로 해결 가능합니다.
5. **통계 정보 부정확**: 테이블 통계가 오래되면 옵티마이저가 잘못된 실행 계획을 선택합니다. `ANALYZE TABLE`로 갱신합니다.

### Q3. 클러스터드 인덱스와 논클러스터드 인덱스의 차이를 설명하고, 각각 언제 사용하는지 말씀해주세요.

**A:**
클러스터드 인덱스는 테이블의 물리적 데이터 정렬 순서를 결정합니다. 테이블당 하나만 존재하며, 리프 노드가 실제 데이터 행입니다. 범위 검색(`BETWEEN`, `ORDER BY`)에 매우 효율적입니다. MySQL InnoDB에서는 PK가 자동으로 클러스터드 인덱스가 됩니다.

논클러스터드 인덱스는 별도의 인덱스 구조를 가지며, 리프 노드에 데이터 행의 포인터(RID 또는 클러스터드 인덱스 키)를 저장합니다. 테이블당 여러 개 생성 가능합니다. 특정 컬럼 검색이나 커버링 인덱스로 활용합니다.

선택 기준:
- 클러스터드: 범위 검색이 빈번한 컬럼, 순차 접근이 많은 컬럼 (예: 날짜, 자동 증가 ID)
- 논클러스터드: 다양한 조건 검색, 여러 컬럼 조합 검색, 커버링 인덱스 활용

---

## 6. 핵심 질문 답변

> **B+Tree가 B-Tree보다 DB 인덱스에 적합한 이유는?**

### 답변

B+Tree가 DB 인덱스의 사실상 표준이 된 이유는 **디스크 기반 데이터베이스의 특성**에 최적화되어 있기 때문이다.

**1. 리프 노드 연결 리스트 → 범위 검색 성능**

DB에서 가장 빈번한 연산 중 하나가 범위 검색이다 (`BETWEEN`, `>`, `<`, `ORDER BY`).

- B-Tree: 범위 내 각 키를 찾기 위해 **루트부터 매번 재탐색**해야 한다. 중위 순회(In-order traversal)가 필요하며, 이는 Day 12에서 배운 트리 순회의 비용이 그대로 적용된다.
- B+Tree: 시작 키를 한 번 찾은 후, **리프 노드의 연결 리스트를 따라 순차 스캔**하면 된다. 트리를 다시 올라갈 필요가 없다.

```
B-Tree 범위 검색 (30~50):
  루트→리프(30 찾기) → 루트→리프(35 찾기) → 루트→리프(40 찾기) ...
  매번 O(log N) × 결과 수

B+Tree 범위 검색 (30~50):
  루트→리프(30 찾기) → 30→35→40→45→50 (연결 리스트 순회)
  O(log N) + O(결과 수)
```

**2. 높은 팬아웃(Fan-out) → 낮은 트리 높이 → 적은 디스크 I/O**

- B-Tree: 내부 노드에 키 + 데이터를 모두 저장 → 노드당 키 수가 적음
- B+Tree: 내부 노드에 키만 저장 → **같은 노드 크기에 더 많은 키** 수용

```
디스크 페이지 크기: 16KB
키 크기: 8B, 데이터 포인터: 8B, 데이터: 200B

B-Tree 노드당 키 수:  16KB / (8+8+200)B ≈ 74개
B+Tree 노드당 키 수:  16KB / (8+8)B      ≈ 1000개

1000만 건 기준:
  B-Tree 높이:  log₇₄(10,000,000)  ≈ 3.7 → 4레벨
  B+Tree 높이:  log₁₀₀₀(10,000,000) ≈ 2.3 → 3레벨

→ B+Tree가 디스크 I/O 1회 절약 (매 쿼리마다!)
```

**3. 순차 I/O 활용 → 디스크 친화적**

리프 노드가 연결 리스트로 연결되어 있으므로, 범위 스캔 시 **순차 I/O(Sequential I/O)**가 발생한다. 디스크(HDD/SSD)에서 순차 I/O는 랜덤 I/O보다 수십~수백 배 빠르다.

**4. 풀 스캔 효율성**

전체 데이터 스캔이 필요할 때:
- B-Tree: 트리 전체를 순회해야 함
- B+Tree: 첫 번째 리프 노드부터 연결 리스트를 따라 순차 스캔 → `O(N)`

**결론:**

| 관점 | B-Tree | B+Tree | 승자 |
|------|--------|--------|------|
| 단일 키 검색 | O(log N) | O(log N) | 동등 |
| 범위 검색 | O(log N × K) | O(log N + K) | **B+Tree** |
| 트리 높이 | 높음 | **낮음** | **B+Tree** |
| 디스크 I/O | 많음 | **적음** | **B+Tree** |
| 순차 스캔 | 비효율 | **효율적** | **B+Tree** |
| 캐시 효율 | 낮음 | **높음** (내부 노드 작음) | **B+Tree** |

> Day 12에서 배운 트리의 핵심 — "균형을 유지하면 O(log N) 탐색 보장" — 이 원리 위에, B+Tree는 **디스크 I/O 최소화**와 **범위 검색 최적화**라는 DB 특화 요구사항을 해결한 자료구조다.

---

> 📝 **복습 포인트:** Day 12 트리 → Day 38 B+Tree로 이어지는 흐름을 정리하자.  
> BST → AVL/Red-Black (균형) → B-Tree (다진 트리, 디스크 최적화) → B+Tree (리프 연결, DB 인덱스 표준)
