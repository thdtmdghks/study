# Day 39 - DB: 트랜잭션, ACID, 격리 수준, 락, MVCC

> 71일 CS 커리큘럼 - Day 39

---

## 1. 핵심 질문

> **READ COMMITTED 격리 수준에서 Phantom Read가 왜 발생하는가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 MVCC 스냅샷과 락 관점에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 ACID 속성

트랜잭션이 안전하게 수행되기 위해 보장해야 하는 4가지 속성이다.

#### Atomicity (원자성)

- 트랜잭션 내 모든 연산은 **전부 성공하거나 전부 실패**해야 한다 (All or Nothing)
- 중간에 실패하면 이미 수행된 연산을 모두 **롤백(Rollback)** 한다
- 구현: **Undo Log**를 통해 변경 전 데이터를 기록하고, 실패 시 복원

```
트랜잭션 시작
  ├─ UPDATE accounts SET balance = balance - 10000 WHERE id = 1;  ✅
  ├─ UPDATE accounts SET balance = balance + 10000 WHERE id = 2;  ❌ 실패
  └─ ROLLBACK → id=1의 balance 원복
```

#### Consistency (일관성)

- 트랜잭션 수행 전후로 데이터베이스는 항상 **일관된 상태**를 유지해야 한다
- 모든 제약 조건(PK, FK, CHECK, UNIQUE 등)이 만족되어야 한다
- 예: 계좌 이체 후 전체 잔액 합계는 변하지 않아야 한다

#### Isolation (격리성)

- 동시에 실행되는 트랜잭션들이 서로 **간섭하지 않아야** 한다
- 각 트랜잭션은 마치 혼자 실행되는 것처럼 보여야 한다
- 격리 수준(Isolation Level)에 따라 허용하는 간섭 정도가 달라진다

#### Durability (지속성)

- 커밋된 트랜잭션의 결과는 **영구적으로 보존**되어야 한다
- 시스템 장애(정전, 크래시)가 발생해도 데이터가 유실되지 않는다
- 구현: **Redo Log(WAL)** — 변경 사항을 먼저 로그에 기록한 후 디스크에 반영

```
┌─────────────────────────────────────────────┐
│              ACID 관계도                      │
│                                             │
│  Atomicity ──── Undo Log (롤백 보장)         │
│  Consistency ── 제약 조건 + 애플리케이션 로직  │
│  Isolation ──── 락 + MVCC (동시성 제어)       │
│  Durability ─── Redo Log / WAL (영속성 보장)  │
└─────────────────────────────────────────────┘
```

### 2.2 격리 수준 (Isolation Level)

격리 수준이 높을수록 데이터 정합성은 좋아지지만 동시성(성능)은 떨어진다.

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 성능 |
|---|---|---|---|---|
| Read Uncommitted | ⭕ 발생 | ⭕ 발생 | ⭕ 발생 | 최고 |
| Read Committed | ❌ 방지 | ⭕ 발생 | ⭕ 발생 | 높음 |
| Repeatable Read | ❌ 방지 | ❌ 방지 | ⭕ 발생* | 보통 |
| Serializable | ❌ 방지 | ❌ 방지 | ❌ 방지 | 최저 |

> *MySQL InnoDB의 Repeatable Read는 MVCC + Next-Key Lock으로 Phantom Read도 대부분 방지한다.

#### Read Uncommitted

- 다른 트랜잭션이 **커밋하지 않은 데이터**도 읽을 수 있다
- 실무에서 거의 사용하지 않는다

#### Read Committed

- **커밋된 데이터만** 읽을 수 있다
- 같은 쿼리를 두 번 실행하면 그 사이에 다른 트랜잭션이 커밋한 변경이 보인다
- Oracle, PostgreSQL의 기본 격리 수준

#### Repeatable Read

- 트랜잭션 시작 시점의 **스냅샷을 기준**으로 읽는다
- 같은 쿼리를 반복해도 동일한 결과를 보장한다
- MySQL InnoDB의 기본 격리 수준

#### Serializable

- 트랜잭션을 **순차적으로 실행**하는 것과 동일한 결과를 보장한다
- 읽기에도 공유 락을 걸어 동시성이 크게 저하된다

### 2.3 문제 유형

#### Dirty Read (더티 리드)

커밋되지 않은 데이터를 읽는 현상이다.

```
시간  TX1                              TX2
─────────────────────────────────────────────────
t1    BEGIN;
t2    UPDATE users SET age=25
      WHERE id=1; (커밋 안 함)
t3                                     BEGIN;
t4                                     SELECT age FROM users
                                       WHERE id=1;
                                       → 25 (커밋 안 된 값!)
t5    ROLLBACK;
t6                                     -- age=25를 기반으로 로직 수행
                                       -- 하지만 실제 값은 원래 값
```

#### Non-Repeatable Read (반복 불가능 읽기)

같은 행을 두 번 읽었을 때 값이 달라지는 현상이다.

```
시간  TX1                              TX2
─────────────────────────────────────────────────
t1    BEGIN;
t2    SELECT age FROM users
      WHERE id=1; → 20
t3                                     BEGIN;
t4                                     UPDATE users SET age=25
                                       WHERE id=1;
t5                                     COMMIT;
t6    SELECT age FROM users
      WHERE id=1; → 25 (값이 변경됨!)
t7    COMMIT;
```

#### Phantom Read (팬텀 리드)

같은 조건으로 조회했을 때 **행의 수가 달라지는** 현상이다.

```
시간  TX1                              TX2
─────────────────────────────────────────────────
t1    BEGIN;
t2    SELECT * FROM users
      WHERE age > 20; → 3건
t3                                     BEGIN;
t4                                     INSERT INTO users(name, age)
                                       VALUES('새사용자', 22);
t5                                     COMMIT;
t6    SELECT * FROM users
      WHERE age > 20; → 4건 (유령 행 출현!)
t7    COMMIT;
```

### 2.4 락 (Lock)

#### 공유 락 (S-Lock, Shared Lock)

- 읽기 작업에 사용된다
- 여러 트랜잭션이 동시에 S-Lock을 획득할 수 있다
- S-Lock이 걸린 행에 X-Lock은 획득할 수 없다

```sql
-- 명시적 공유 락
SELECT * FROM users WHERE id = 1 LOCK IN SHARE MODE;    -- MySQL 5.x
SELECT * FROM users WHERE id = 1 FOR SHARE;              -- MySQL 8.0+
```

#### 배타 락 (X-Lock, Exclusive Lock)

- 쓰기 작업에 사용된다
- X-Lock이 걸린 행에는 다른 S-Lock, X-Lock 모두 획득 불가
- UPDATE, DELETE, INSERT 시 자동으로 획득

```sql
-- 명시적 배타 락
SELECT * FROM users WHERE id = 1 FOR UPDATE;
```

#### 락 호환성 매트릭스

```
         │ S-Lock  │ X-Lock
─────────┼─────────┼────────
S-Lock   │  ✅ 호환 │  ❌ 충돌
X-Lock   │  ❌ 충돌 │  ❌ 충돌
```

#### 의도 락 (Intent Lock: IS / IX)

- **테이블 수준**에서 행 수준 락의 존재를 알리는 락이다
- IS (Intent Shared): 하위 행에 S-Lock을 걸겠다는 의도
- IX (Intent Exclusive): 하위 행에 X-Lock을 걸겠다는 의도
- 테이블 락과 행 락 간의 충돌을 빠르게 판단하기 위해 사용

```
테이블 수준:  IX Lock (의도 배타 락)
    │
    └── 행 수준:  X Lock on row id=1
```

#### 갭 락 (Gap Lock)

- 인덱스 레코드 **사이의 간격(gap)** 을 잠그는 락이다
- 해당 간격에 새로운 행이 INSERT되는 것을 방지한다
- Phantom Read 방지에 핵심적인 역할

```sql
-- age 인덱스에 10, 20, 30이 있을 때
SELECT * FROM users WHERE age BETWEEN 15 AND 25 FOR UPDATE;

-- 잠기는 범위:
-- Gap Lock: (10, 20) 간격
-- Record Lock: age=20
-- Gap Lock: (20, 30) 간격
```

#### 넥스트키 락 (Next-Key Lock)

- **Record Lock + Gap Lock**의 조합이다
- InnoDB의 기본 행 잠금 방식 (Repeatable Read에서)
- 인덱스 레코드 자체 + 그 앞의 간격을 함께 잠근다

```
인덱스 값:  10    20    30    40

Next-Key Lock on 20 = Gap(10,20] + Record(20)
                       ^^^^^^^^^^^^^^^^^^^^^^^^
                       (10, 20] 범위를 잠금

Next-Key Lock on 30 = Gap(20,30] + Record(30)
```

### 2.5 MVCC (Multi-Version Concurrency Control)

#### 개념

- 데이터를 변경할 때 **이전 버전을 보존**하여 읽기와 쓰기가 서로 블로킹하지 않게 하는 기법
- 읽기는 락 없이 스냅샷을 읽고, 쓰기만 락을 사용한다
- "읽기는 쓰기를 블로킹하지 않고, 쓰기는 읽기를 블로킹하지 않는다"

#### 스냅샷 읽기 (Consistent Read)

- SELECT 문은 특정 시점의 스냅샷을 읽는다 (락 없음)
- 격리 수준에 따라 스냅샷 시점이 다르다:
  - **Read Committed**: 각 SELECT 문 실행 시마다 새로운 스냅샷 생성
  - **Repeatable Read**: 트랜잭션의 첫 번째 SELECT 시점에 스냅샷 고정

```
┌─────────────────────────────────────────────────────┐
│           스냅샷 시점 비교                             │
│                                                     │
│  Read Committed:                                    │
│    SELECT① → 스냅샷A                                 │
│    SELECT② → 스냅샷B (새로 생성)                      │
│                                                     │
│  Repeatable Read:                                   │
│    SELECT① → 스냅샷A                                 │
│    SELECT② → 스냅샷A (동일 스냅샷 재사용)              │
└─────────────────────────────────────────────────────┘
```

#### 언두 로그 (Undo Log)

- 데이터 변경 시 **변경 전 값**을 언두 로그에 저장한다
- 롤백 시 원래 값 복원에 사용 (Atomicity)
- MVCC에서 과거 버전 읽기에 사용 (Isolation)

```
현재 데이터 (age=25, trx_id=200)
    │
    └── Undo Log: age=20, trx_id=100
                    │
                    └── Undo Log: age=18, trx_id=50
                                   │
                                   └── (더 오래된 버전...)

→ trx_id=150인 트랜잭션은 age=20 버전을 읽는다
→ trx_id=80인 트랜잭션은 age=18 버전을 읽는다
```

#### MySQL InnoDB의 MVCC 구현

InnoDB는 각 행에 숨겨진 컬럼을 추가하여 MVCC를 구현한다:

| 숨겨진 컬럼 | 설명 |
|---|---|
| `DB_TRX_ID` | 마지막으로 행을 수정한 트랜잭션 ID |
| `DB_ROLL_PTR` | 언두 로그를 가리키는 포인터 |
| `DB_ROW_ID` | 자동 증가 행 ID (PK 없을 때 사용) |

**ReadView (읽기 뷰)** 구조:

```
ReadView 생성 시점에 기록하는 정보:
┌──────────────────────────────────────────────┐
│  m_ids        : 현재 활성 트랜잭션 ID 목록     │
│  min_trx_id   : m_ids 중 최솟값               │
│  max_trx_id   : 다음에 할당될 트랜잭션 ID      │
│  creator_trx_id: ReadView를 생성한 트랜잭션 ID │
└──────────────────────────────────────────────┘

가시성 판단 알고리즘:
  행의 DB_TRX_ID를 trx_id라 하면:

  1. trx_id == creator_trx_id → ✅ 보임 (자기 자신이 수정)
  2. trx_id < min_trx_id     → ✅ 보임 (이미 커밋된 트랜잭션)
  3. trx_id >= max_trx_id    → ❌ 안 보임 (미래 트랜잭션)
  4. min_trx_id <= trx_id < max_trx_id:
     - trx_id가 m_ids에 있으면 → ❌ 안 보임 (아직 활성)
     - trx_id가 m_ids에 없으면 → ✅ 보임 (이미 커밋됨)
```

### 2.6 낙관적 vs 비관적 동시성 제어

| 구분 | 비관적 (Pessimistic) | 낙관적 (Optimistic) |
|---|---|---|
| 전략 | 충돌이 발생할 것이라 **가정**하고 미리 락 | 충돌이 드물다고 **가정**하고 커밋 시 검증 |
| 구현 | `SELECT ... FOR UPDATE` | 버전 컬럼 비교 (version, updated_at) |
| 장점 | 데이터 정합성 확실 | 락 대기 없어 높은 동시성 |
| 단점 | 락 대기, 데드락 위험 | 충돌 시 재시도 필요 |
| 적합 | 충돌 빈번, 짧은 트랜잭션 | 충돌 드묾, 읽기 위주 |

```sql
-- 비관적 동시성 제어
BEGIN;
SELECT stock FROM products WHERE id = 1 FOR UPDATE;  -- 락 획득
UPDATE products SET stock = stock - 1 WHERE id = 1;
COMMIT;

-- 낙관적 동시성 제어
SELECT stock, version FROM products WHERE id = 1;
-- (애플리케이션 로직 수행)
UPDATE products SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = 3;  -- version 불일치 시 0 rows affected → 재시도
```

---

## 3. 예시

### 3.1 격리 수준별 문제 발생 시나리오

#### Read Uncommitted — Dirty Read 발생

```sql
-- TX1 (세션 1)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
BEGIN;
UPDATE accounts SET balance = 0 WHERE id = 1;
-- 아직 COMMIT 안 함

-- TX2 (세션 2)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- → 0 (커밋되지 않은 값을 읽음 = Dirty Read)

-- TX1
ROLLBACK;  -- balance 원복

-- TX2는 잘못된 값(0)을 기반으로 이미 로직을 수행했을 수 있음
```

#### Read Committed — Non-Repeatable Read 발생

```sql
-- TX1
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
SELECT salary FROM employees WHERE id = 100;
-- → 5000

-- TX2
BEGIN;
UPDATE employees SET salary = 7000 WHERE id = 100;
COMMIT;

-- TX1 (같은 트랜잭션 내에서 다시 조회)
SELECT salary FROM employees WHERE id = 100;
-- → 7000 (값이 바뀜 = Non-Repeatable Read)
COMMIT;
```

#### Read Committed — Phantom Read 발생

```sql
-- TX1
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
SELECT COUNT(*) FROM orders WHERE status = 'pending';
-- → 5건

-- TX2
BEGIN;
INSERT INTO orders(status, amount) VALUES('pending', 30000);
COMMIT;

-- TX1
SELECT COUNT(*) FROM orders WHERE status = 'pending';
-- → 6건 (유령 행 = Phantom Read)
COMMIT;
```

### 3.2 MVCC 스냅샷 동작 시각화

```
시간축 →

TX1 (trx_id=100)          TX2 (trx_id=200)          실제 데이터
─────────────────────────────────────────────────────────────────
t1: BEGIN                                             name='Alice'
    (ReadView 생성:                                   trx_id=50
     m_ids=[], min=100,
     max=201)

t2:                        BEGIN
                           UPDATE users
                           SET name='Bob'
                           WHERE id=1;
                                                      name='Bob'
                                                      trx_id=200
                                                      undo→'Alice'(50)

t3: SELECT name            
    FROM users             
    WHERE id=1;            
                           
    trx_id=200 ∈ [100,201)
    200이 활성? → YES
    → 안 보임 → undo 탐색
    → trx_id=50 < 100
    → ✅ 보임
    결과: 'Alice'          

t4:                        COMMIT;

t5: SELECT name            
    FROM users             
    WHERE id=1;            
    
    [Repeatable Read]
    → 같은 ReadView 사용
    → 여전히 'Alice'
    
    [Read Committed]
    → 새 ReadView 생성
    → trx_id=200 커밋됨
    → 'Bob' 보임
```

### 3.3 데드락 발생 SQL

```sql
-- TX1
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- id=1에 X-Lock

-- TX2
BEGIN;
UPDATE accounts SET balance = balance - 200 WHERE id = 2;  -- id=2에 X-Lock

-- TX1
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- id=2 대기 (TX2가 보유)

-- TX2
UPDATE accounts SET balance = balance + 200 WHERE id = 1;  -- id=1 대기 (TX1이 보유)

-- 💀 DEADLOCK 발생!
-- InnoDB는 데드락을 감지하고 비용이 적은 트랜잭션을 롤백한다
```

```
데드락 대기 그래프:

  TX1 ──(id=2 대기)──→ TX2
   ↑                    │
   └──(id=1 대기)───────┘
   
   순환 대기 = 데드락
```

---

## 4. CS 활용

### 4.1 웹 애플리케이션 트랜잭션 설계

```
설계 원칙:
1. 트랜잭션은 가능한 짧게 유지한다 (락 보유 시간 최소화)
2. 외부 API 호출을 트랜잭션 안에 넣지 않는다
3. 동일한 순서로 테이블/행에 접근하여 데드락을 예방한다
4. 재고 차감 등 경합이 심한 작업은 비관적 락을 사용한다
5. 조회 위주 작업은 낙관적 락 또는 MVCC 스냅샷 읽기를 활용한다
```

```sql
-- ❌ 나쁜 예: 트랜잭션 안에서 외부 호출
BEGIN;
UPDATE orders SET status = 'processing' WHERE id = 1;
-- 외부 결제 API 호출 (수 초 소요) → 락 장시간 보유
UPDATE orders SET status = 'paid' WHERE id = 1;
COMMIT;

-- ✅ 좋은 예: 외부 호출을 트랜잭션 밖으로
UPDATE orders SET status = 'processing' WHERE id = 1;
-- 외부 결제 API 호출
BEGIN;
UPDATE orders SET status = 'paid', paid_at = NOW() WHERE id = 1;
INSERT INTO payments(...) VALUES(...);
COMMIT;
```

### 4.2 ORM 격리 수준 설정

```python
# SQLAlchemy (Python)
from sqlalchemy import create_engine
engine = create_engine(
    "mysql+pymysql://user:pass@host/db",
    isolation_level="REPEATABLE READ"
)

# 세션 단위 격리 수준 변경
with Session(engine) as session:
    session.execute(text("SET TRANSACTION ISOLATION LEVEL READ COMMITTED"))
```

```java
// Spring (Java) - @Transactional 어노테이션
@Transactional(isolation = Isolation.READ_COMMITTED)
public void transferMoney(Long fromId, Long toId, int amount) {
    // ...
}

// JPA 비관적 락
em.find(Product.class, productId, LockModeType.PESSIMISTIC_WRITE);
```

### 4.3 분산 트랜잭션과의 차이

| 구분 | 로컬 트랜잭션 | 분산 트랜잭션 |
|---|---|---|
| 범위 | 단일 DB | 여러 DB / 서비스 |
| 프로토콜 | DB 내부 락 + MVCC | 2PC, Saga, TCC |
| ACID 보장 | 완전 보장 | 부분적 (BASE 모델) |
| 성능 | 높음 | 네트워크 오버헤드 |
| 롤백 | DB가 자동 처리 | 보상 트랜잭션 필요 |

```
2PC (Two-Phase Commit):
  Phase 1 (Prepare): 코디네이터 → 모든 참여자에게 "준비됐나?"
  Phase 2 (Commit):  모두 OK → COMMIT / 하나라도 실패 → ROLLBACK

Saga 패턴:
  T1 → T2 → T3 (실패) → C2 → C1
                         ^^^^^^^^
                         보상 트랜잭션 역순 실행
```

---

## 5. 면접 질문 & 답변

### Q1. MVCC에서 읽기 작업이 락을 사용하지 않는 이유는?

**A:** MVCC는 데이터의 여러 버전을 언두 로그에 유지하므로, 읽기 작업은 현재 데이터가 아닌 **자신의 ReadView에 맞는 과거 버전**을 읽는다. 따라서 쓰기 트랜잭션이 현재 행을 수정하더라도 읽기 트랜잭션은 이전 버전을 참조하면 되므로 락 없이도 일관된 읽기가 가능하다. 이를 **Consistent Non-Locking Read**라 하며, 읽기-쓰기 간 블로킹이 없어 동시성이 크게 향상된다. 단, `SELECT ... FOR UPDATE`처럼 명시적으로 락을 요청하는 **Locking Read**는 현재 버전을 읽으며 락을 획득한다.

### Q2. MySQL InnoDB의 Repeatable Read에서 Phantom Read가 방지되는 원리는?

**A:** InnoDB는 두 가지 메커니즘을 조합한다:
1. **MVCC 스냅샷**: 일반 SELECT는 트랜잭션 시작 시점의 ReadView를 사용하므로, 이후 다른 트랜잭션이 INSERT한 행은 가시성 판단에서 걸러진다.
2. **Next-Key Lock**: `SELECT ... FOR UPDATE` 같은 Locking Read에서는 인덱스 레코드와 그 사이 간격(Gap)을 함께 잠그는 Next-Key Lock을 사용하여 새로운 행의 INSERT 자체를 물리적으로 차단한다.

따라서 일반 읽기는 MVCC가, 잠금 읽기는 Next-Key Lock이 Phantom Read를 방지한다.

### Q3. 데드락이 발생했을 때 DB는 어떻게 처리하며, 애플리케이션에서는 어떻게 대응해야 하는가?

**A:** InnoDB는 **Wait-for Graph** 알고리즘으로 데드락을 감지한다. 순환 대기가 발견되면 **언두 로그가 적은(롤백 비용이 낮은) 트랜잭션**을 선택하여 강제 롤백하고, 해당 세션에 `ERROR 1213 (40001): Deadlock found` 에러를 반환한다.

애플리케이션 대응 전략:
- 에러 코드 1213을 캐치하여 **자동 재시도** 로직을 구현한다
- 모든 트랜잭션에서 **테이블과 행에 접근하는 순서를 통일**한다
- 트랜잭션을 가능한 짧게 유지하여 락 보유 시간을 줄인다
- `SHOW ENGINE INNODB STATUS`로 데드락 로그를 분석한다

---

## 6. 핵심 질문 답변

### READ COMMITTED에서 Phantom Read가 발생하는 원리

#### MVCC 스냅샷 관점

Read Committed는 **매 SELECT 문마다 새로운 ReadView(스냅샷)를 생성**한다. 이것이 핵심 원인이다.

```
TX1 (Read Committed)                TX2
────────────────────────────────────────────────
t1: BEGIN;

t2: SELECT * FROM orders
    WHERE amount > 1000;
    → ReadView_A 생성
    → 결과: {id=1, id=2, id=3}
    
t3:                                 BEGIN;
                                    INSERT INTO orders(amount)
                                    VALUES(5000);  -- id=4
                                    COMMIT;  (trx_id=300)

t4: SELECT * FROM orders
    WHERE amount > 1000;
    → ReadView_B 생성 (새로운 스냅샷!)
    → trx_id=300은 이미 커밋됨
    → 가시성 판단: ✅ 보임
    → 결과: {id=1, id=2, id=3, id=4}  ← Phantom!
```

ReadView_A 시점에는 TX2가 아직 시작도 하지 않았거나 활성 상태였으므로 id=4가 보이지 않았다. 하지만 ReadView_B는 TX2 커밋 이후에 생성되었으므로 id=4가 가시 범위에 포함된다.

#### 락 관점

Read Committed에서 일반 SELECT는 **락을 전혀 사용하지 않는다** (MVCC 스냅샷 읽기). 따라서:

1. **Gap Lock을 사용하지 않는다** — Read Committed에서는 Gap Lock이 비활성화되어 있다
2. 인덱스 범위 사이의 간격이 잠기지 않으므로 다른 트랜잭션이 자유롭게 INSERT할 수 있다
3. `SELECT ... FOR UPDATE`를 사용하더라도 Read Committed에서는 **Record Lock만** 걸리고 Gap Lock은 걸리지 않는다

```
인덱스 상태 (amount):  1000    2000    3000

[Repeatable Read + FOR UPDATE]
  → Next-Key Lock: (1000, 2000], (2000, 3000], (3000, +∞)
  → INSERT 차단됨

[Read Committed + FOR UPDATE]  
  → Record Lock: 2000, 3000 (기존 레코드만)
  → Gap은 열려 있음 → INSERT 가능 → Phantom Read!
```

#### 종합 정리

```
┌─────────────────────────────────────────────────────────┐
│  READ COMMITTED에서 Phantom Read 발생 원인 요약          │
│                                                         │
│  1. 매 SELECT마다 새 ReadView 생성                       │
│     → 중간에 커밋된 INSERT가 새 스냅샷에서 보임            │
│                                                         │
│  2. Gap Lock 미사용                                      │
│     → 인덱스 간격에 INSERT 차단 불가                      │
│     → Locking Read에서도 Phantom Read 발생               │
│                                                         │
│  비교: Repeatable Read는                                 │
│  - 첫 SELECT 시점의 ReadView를 재사용 → 스냅샷 읽기 안전  │
│  - Next-Key Lock 사용 → Locking Read도 안전              │
└─────────────────────────────────────────────────────────┘
```

---

> 📅 Day 39 완료 | 다음: Day 40
