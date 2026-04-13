# Day 26 - OS: 동시성 — 뮤텍스, 세마포어, 데드락

> 71일 CS 커리큘럼 — Day 26

---

## 1. 핵심 질문

> **데드락 4가지 조건 중 하나를 깨는 실전 방법은?**

이 질문에 대한 답변은 문서 마지막 섹션(6번)에서 각 조건별로 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 경쟁 조건 (Race Condition)

**정의:** 둘 이상의 스레드(또는 프로세스)가 공유 자원에 동시에 접근할 때, 실행 순서에 따라 결과가 달라지는 현상이다.

**왜 위험한가?**
- 버그가 비결정적(non-deterministic)으로 발생하여 재현이 극히 어렵다.
- 테스트 환경에서는 정상 동작하다가 운영 환경에서만 발생하기도 한다.

**임계 영역 (Critical Section):**
공유 자원에 접근하는 코드 영역을 말한다. 한 번에 하나의 스레드만 진입해야 안전하다.

```
[스레드 A] ──▶ 임계 영역 진입 ──▶ 공유 자원 수정 ──▶ 퇴장
[스레드 B] ──▶ (대기) ─────────────────────────────▶ 진입
```

**경쟁 조건 발생 예시:**

```c
// 공유 변수
int counter = 0;

// 스레드 A, B가 동시에 실행
void increment() {
    int temp = counter;  // 1) 읽기
    temp = temp + 1;     // 2) 수정
    counter = temp;      // 3) 쓰기
}
```

두 스레드가 동시에 `counter = 0`을 읽으면, 둘 다 1을 쓰게 되어 결과가 2가 아닌 1이 된다.

| 시점 | 스레드 A | 스레드 B | counter |
|------|----------|----------|---------|
| T1 | temp = 0 | - | 0 |
| T2 | - | temp = 0 | 0 |
| T3 | temp = 1 | - | 0 |
| T4 | - | temp = 1 | 0 |
| T5 | counter = 1 | - | 1 |
| T6 | - | counter = 1 | **1 (기대값: 2)** |

---

### 2.2 뮤텍스 (Mutex)

**정의:** Mutual Exclusion(상호 배제)의 약자. 임계 영역에 하나의 스레드만 진입하도록 보장하는 동기화 도구이다.

**핵심 특성 — 소유권(Ownership):**
- 뮤텍스를 잠근(lock) 스레드만이 해제(unlock)할 수 있다.
- 다른 스레드가 해제하려 하면 오류가 발생한다.
- 이 소유권 개념이 세마포어와의 가장 큰 차이점이다.

```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void safe_increment() {
    pthread_mutex_lock(&lock);    // 잠금
    counter++;                     // 임계 영역
    pthread_mutex_unlock(&lock);  // 해제
}
```

**재귀적 뮤텍스 (Recursive Mutex):**
같은 스레드가 이미 잠근 뮤텍스를 다시 잠글 수 있는 뮤텍스이다. 내부적으로 잠금 횟수를 카운팅하며, 같은 횟수만큼 해제해야 완전히 풀린다.

```c
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE);

pthread_mutex_t rec_lock;
pthread_mutex_init(&rec_lock, &attr);

void funcA() {
    pthread_mutex_lock(&rec_lock);
    funcB();  // 같은 뮤텍스를 다시 잠금 — 재귀적이므로 OK
    pthread_mutex_unlock(&rec_lock);
}

void funcB() {
    pthread_mutex_lock(&rec_lock);   // 데드락 없이 성공
    // 작업 수행
    pthread_mutex_unlock(&rec_lock);
}
```

> ⚠️ 재귀적 뮤텍스는 설계 결함을 숨길 수 있으므로 신중하게 사용해야 한다.

---

### 2.3 세마포어 (Semaphore)

**정의:** 정수 값을 가지는 동기화 도구로, `wait(P)` 연산과 `signal(V)` 연산으로 제어한다.

| 연산 | 동작 |
|------|------|
| `wait(S)` / `P(S)` | S > 0이면 S--, 아니면 대기 |
| `signal(S)` / `V(S)` | S++ 후 대기 중인 스레드 깨움 |

**카운팅 세마포어:**
초기값을 N으로 설정하여 최대 N개의 스레드가 동시에 자원에 접근할 수 있다.

```c
#include <semaphore.h>

sem_t pool;
sem_init(&pool, 0, 3);  // 최대 3개 동시 접근

void use_resource() {
    sem_wait(&pool);    // 자원 획득 (카운트--)
    // 자원 사용
    sem_post(&pool);    // 자원 반환 (카운트++)
}
```

**이진 세마포어:**
초기값이 1인 세마포어. 뮤텍스와 유사하게 동작하지만 소유권이 없다.

**뮤텍스 vs 세마포어 핵심 차이:**

| 구분 | 뮤텍스 | 세마포어 |
|------|--------|----------|
| 소유권 | 있음 (잠근 스레드만 해제) | 없음 (아무 스레드나 signal 가능) |
| 값 범위 | 0 또는 1 | 0 이상 정수 |
| 용도 | 상호 배제 | 자원 카운팅, 신호 전달 |
| 우선순위 역전 처리 | 우선순위 상속 가능 | 불가 |

---

### 2.4 데드락 (Deadlock)

**정의:** 둘 이상의 스레드가 서로가 가진 자원을 기다리며 영원히 진행하지 못하는 상태이다.

```
스레드 A: Lock X 보유 → Lock Y 대기
스레드 B: Lock Y 보유 → Lock X 대기
→ 둘 다 영원히 대기 (데드락)
```

**데드락 발생의 4가지 필요조건 (Coffman 조건):**

모든 조건이 동시에 성립해야 데드락이 발생한다.

| 조건 | 설명 |
|------|------|
| **상호 배제 (Mutual Exclusion)** | 자원을 한 번에 하나의 스레드만 사용 가능 |
| **점유 대기 (Hold and Wait)** | 자원을 보유한 채 다른 자원을 대기 |
| **비선점 (No Preemption)** | 다른 스레드의 자원을 강제로 빼앗을 수 없음 |
| **순환 대기 (Circular Wait)** | 스레드들이 원형으로 서로의 자원을 대기 |

**데드락 처리 전략:**

**① 예방 (Prevention):** 4가지 조건 중 하나를 원천적으로 불가능하게 만든다.
- 자원 순서 지정 → 순환 대기 방지
- 모든 자원을 한 번에 요청 → 점유 대기 방지

**② 회피 (Avoidance):** 자원 할당 전에 안전 상태인지 확인한다.
- 은행원 알고리즘 (Banker's Algorithm): 최대 요구량을 미리 파악하고, 안전 순서가 존재할 때만 할당

**③ 탐지 (Detection):** 데드락 발생을 허용하되, 주기적으로 탐지한다.
- 자원 할당 그래프에서 사이클 탐지
- Wait-for 그래프 분석

**④ 복구 (Recovery):** 탐지 후 데드락을 해소한다.
- 프로세스 종료 (하나씩 또는 전체)
- 자원 선점 (롤백 후 재시작)

---

### 2.5 스핀락 (Spinlock)

**정의:** 락을 획득할 때까지 루프를 돌며 계속 확인(busy-waiting)하는 동기화 도구이다.

```c
typedef struct { int flag; } spinlock_t;

void spin_lock(spinlock_t *lock) {
    while (__sync_lock_test_and_set(&lock->flag, 1))
        ;  // 바쁜 대기
}

void spin_unlock(spinlock_t *lock) {
    __sync_lock_release(&lock->flag);
}
```

**뮤텍스 vs 스핀락:**

| 구분 | 뮤텍스 | 스핀락 |
|------|--------|--------|
| 대기 방식 | 슬립 (컨텍스트 스위칭) | 바쁜 대기 (CPU 소모) |
| 적합한 상황 | 임계 영역이 긴 경우 | 임계 영역이 매우 짧은 경우 |
| 멀티코어 | 효율적 | 매우 효율적 (컨텍스트 스위칭 비용 없음) |
| 싱글코어 | 적합 | 부적합 (CPU 낭비) |

> 💡 리눅스 커널 내부에서는 인터럽트 핸들러 등 슬립이 불가능한 컨텍스트에서 스핀락을 사용한다.

---

### 2.6 라이브락 (Livelock)

**정의:** 스레드들이 서로 양보하며 상태를 계속 변경하지만, 실질적인 진행이 없는 상태이다. 데드락과 달리 스레드가 블록되지는 않는다.

**발생 예시:**
좁은 복도에서 두 사람이 마주쳤을 때, 동시에 같은 방향으로 비키는 상황이 반복되는 것과 같다.

```
T1: Lock A 획득 → Lock B 시도 실패 → Lock A 해제 → 재시도
T2: Lock B 획득 → Lock A 시도 실패 → Lock B 해제 → 재시도
→ 무한 반복 (진행 없음)
```

**해결 방법:**
- 재시도 시 랜덤 지연(random backoff) 추가
- 재시도 횟수 제한

---

## 3. 예시

### 3.1 은행 계좌 이체 경쟁 조건

```c
typedef struct { int balance; pthread_mutex_t lock; } Account;

// ❌ 경쟁 조건 발생
void unsafe_transfer(Account *from, Account *to, int amount) {
    if (from->balance >= amount) {
        from->balance -= amount;
        to->balance += amount;
    }
}

// ✅ 뮤텍스로 해결 (순서 지정으로 데드락 방지)
void safe_transfer(Account *from, Account *to, int amount) {
    // 주소 기반 순서로 항상 작은 주소 먼저 잠금
    Account *first = from < to ? from : to;
    Account *second = from < to ? to : from;

    pthread_mutex_lock(&first->lock);
    pthread_mutex_lock(&second->lock);

    if (from->balance >= amount) {
        from->balance -= amount;
        to->balance += amount;
    }

    pthread_mutex_unlock(&second->lock);
    pthread_mutex_unlock(&first->lock);
}
```

### 3.2 식사하는 철학자 문제 (Dining Philosophers)

5명의 철학자가 원형 테이블에 앉아 있고, 포크가 5개 있다. 식사하려면 양쪽 포크 2개가 필요하다.

```c
#define N 5
pthread_mutex_t forks[N];

// ❌ 데드락 가능: 모두 왼쪽 포크를 집으면 순환 대기
void philosopher_deadlock(int id) {
    pthread_mutex_lock(&forks[id]);          // 왼쪽
    pthread_mutex_lock(&forks[(id+1) % N]);  // 오른쪽
    // 식사
    pthread_mutex_unlock(&forks[(id+1) % N]);
    pthread_mutex_unlock(&forks[id]);
}

// ✅ 해결: 자원 순서 지정 (순환 대기 조건 제거)
void philosopher_safe(int id) {
    int first = id < (id+1) % N ? id : (id+1) % N;
    int second = id < (id+1) % N ? (id+1) % N : id;

    pthread_mutex_lock(&forks[first]);
    pthread_mutex_lock(&forks[second]);
    // 식사
    pthread_mutex_unlock(&forks[second]);
    pthread_mutex_unlock(&forks[first]);
}
```

### 3.3 데드락 발생 및 해결

```python
import threading

lock_a = threading.Lock()
lock_b = threading.Lock()

# ❌ 데드락 발생
def thread1():
    lock_a.acquire()
    lock_b.acquire()    # thread2가 lock_b 보유 중 → 대기
    lock_b.release()
    lock_a.release()

def thread2():
    lock_b.acquire()
    lock_a.acquire()    # thread1이 lock_a 보유 중 → 대기
    lock_a.release()
    lock_b.release()

# ✅ 해결: 락 순서 통일
def thread1_fixed():
    lock_a.acquire()
    lock_b.acquire()
    lock_b.release()
    lock_a.release()

def thread2_fixed():
    lock_a.acquire()    # 순서 통일: 항상 a → b
    lock_b.acquire()
    lock_b.release()
    lock_a.release()
```

### 3.4 생산자-소비자 문제 (Producer-Consumer)

```c
#include <semaphore.h>
#include <pthread.h>

#define BUF_SIZE 5
int buffer[BUF_SIZE];
int in = 0, out = 0;

sem_t empty, full;
pthread_mutex_t mutex;

void init() {
    sem_init(&empty, 0, BUF_SIZE);  // 빈 슬롯 수
    sem_init(&full, 0, 0);          // 채워진 슬롯 수
    pthread_mutex_init(&mutex, NULL);
}

void *producer(void *arg) {
    int item = *(int *)arg;
    sem_wait(&empty);               // 빈 슬롯 대기
    pthread_mutex_lock(&mutex);
    buffer[in] = item;
    in = (in + 1) % BUF_SIZE;
    pthread_mutex_unlock(&mutex);
    sem_post(&full);                // 채워진 슬롯 증가
    return NULL;
}

void *consumer(void *arg) {
    sem_wait(&full);                // 채워진 슬롯 대기
    pthread_mutex_lock(&mutex);
    int item = buffer[out];
    out = (out + 1) % BUF_SIZE;
    pthread_mutex_unlock(&mutex);
    sem_post(&empty);               // 빈 슬롯 증가
    return NULL;
}
```

> 💡 세마포어 2개(empty, full)로 버퍼 상태를 관리하고, 뮤텍스로 버퍼 접근을 보호하는 전형적인 패턴이다.

---

## 4. CS 활용

### 4.1 DB 락

| 락 종류 | 설명 | 예시 |
|---------|------|------|
| **공유 락 (S-Lock)** | 읽기 허용, 쓰기 차단 | `SELECT ... FOR SHARE` |
| **배타 락 (X-Lock)** | 읽기/쓰기 모두 차단 | `SELECT ... FOR UPDATE` |
| **행 수준 락** | 특정 행만 잠금 (높은 동시성) | InnoDB 기본 |
| **테이블 수준 락** | 테이블 전체 잠금 (낮은 동시성) | MyISAM 기본 |

```sql
-- 트랜잭션에서 데드락 방지: 항상 같은 순서로 접근
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;  -- 항상 작은 id 먼저
SELECT * FROM accounts WHERE id = 2 FOR UPDATE;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

> MySQL InnoDB는 데드락을 자동 탐지하고, 비용이 적은 트랜잭션을 롤백한다.

### 4.2 웹 서버 동시 요청 처리

- **스레드 풀:** 세마포어로 동시 스레드 수 제한 (카운팅 세마포어 활용)
- **커넥션 풀:** DB 커넥션 수를 세마포어로 관리
- **Rate Limiting:** 세마포어 기반으로 초당 요청 수 제한

```java
// Java 세마포어로 커넥션 풀 구현
Semaphore pool = new Semaphore(10); // 최대 10개 커넥션

void handleRequest() throws InterruptedException {
    pool.acquire();
    try {
        // DB 커넥션 사용
    } finally {
        pool.release();
    }
}
```

### 4.3 분산 시스템 락

단일 머신의 뮤텍스/세마포어는 분산 환경에서 사용할 수 없다.

| 방식 | 도구 | 특징 |
|------|------|------|
| **분산 락** | Redis (Redlock), ZooKeeper | TTL 기반 자동 해제 |
| **낙관적 락** | DB 버전 컬럼 | 충돌 시 재시도 |
| **비관적 락** | DB SELECT FOR UPDATE | 충돌 전 미리 잠금 |

```python
# Redis 분산 락 (간략)
import redis

r = redis.Redis()

def with_lock(key, ttl=10):
    acquired = r.set(key, "locked", nx=True, ex=ttl)
    if acquired:
        try:
            pass  # 작업 수행
        finally:
            r.delete(key)
```

> ⚠️ 분산 락은 네트워크 파티션, 클럭 드리프트 등 추가적인 문제를 고려해야 한다.

---

## 5. 면접 질문 & 답변

### Q1. 뮤텍스와 세마포어의 차이를 설명하세요.

**A:** 가장 핵심적인 차이는 **소유권**이다. 뮤텍스는 잠근 스레드만 해제할 수 있지만, 세마포어는 어떤 스레드든 signal을 보낼 수 있다. 뮤텍스는 상호 배제(0 또는 1)에 특화되어 있고, 세마포어는 카운팅을 통해 N개의 동시 접근을 허용할 수 있다. 또한 뮤텍스는 우선순위 상속(priority inheritance)을 지원하여 우선순위 역전 문제를 해결할 수 있지만, 세마포어는 이를 지원하지 않는다.

### Q2. 데드락이 발생하는 조건과 예방 방법을 설명하세요.

**A:** 데드락은 상호 배제, 점유 대기, 비선점, 순환 대기 4가지 조건이 모두 성립할 때 발생한다. 실무에서 가장 많이 사용하는 예방법은 **자원 순서 지정(Lock Ordering)**으로 순환 대기를 제거하는 것이다. 모든 스레드가 락을 항상 같은 순서로 획득하면 순환이 형성될 수 없다. 또한 `tryLock`과 타임아웃을 사용하여 일정 시간 내에 락을 획득하지 못하면 보유한 락을 해제하고 재시도하는 방법도 있다.

### Q3. 스핀락은 언제 사용하는 것이 적절한가요?

**A:** 스핀락은 **임계 영역이 매우 짧고, 멀티코어 환경**일 때 적합하다. 컨텍스트 스위칭 비용(수 마이크로초)보다 대기 시간이 짧을 것으로 예상되면 스핀락이 뮤텍스보다 효율적이다. 리눅스 커널에서는 인터럽트 핸들러처럼 슬립이 불가능한 컨텍스트에서 필수적으로 사용한다. 반면 싱글코어 환경이나 임계 영역이 긴 경우에는 CPU를 낭비하므로 뮤텍스를 사용해야 한다.

---

## 6. 핵심 질문 답변: 데드락 4가지 조건별 실전 해결 방법

### 조건 1: 상호 배제 (Mutual Exclusion) 깨기

상호 배제 자체를 제거하기는 어렵다. 대신 **락-프리(Lock-Free) 자료구조**를 사용하여 우회한다.

```c
// CAS(Compare-And-Swap) 기반 락-프리 카운터
void atomic_increment(int *counter) {
    int old;
    do {
        old = *counter;
    } while (!__sync_bool_compare_and_swap(counter, old, old + 1));
}
```

- `atomic` 연산, CAS 기반 알고리즘 사용
- 읽기 전용 데이터는 불변(immutable) 객체로 공유
- 실무: `java.util.concurrent.atomic`, C++ `std::atomic`

### 조건 2: 점유 대기 (Hold and Wait) 깨기

**방법: 필요한 모든 자원을 한 번에 요청한다.**

```python
def transfer_all_at_once(accounts, amounts):
    # 모든 락을 한 번에 획득 시도
    all_locks = [acc.lock for acc in accounts]
    acquired = []
    try:
        for lock in sorted(all_locks, key=id):
            if not lock.acquire(timeout=1):
                # 하나라도 실패하면 전부 해제
                for l in acquired:
                    l.release()
                return False
            acquired.append(lock)
        # 모든 락 획득 성공 → 작업 수행
    finally:
        for l in acquired:
            l.release()
    return True
```

- 실무: 2PL(Two-Phase Locking)에서 Growing Phase에 모든 락 획득
- 단점: 자원 활용률 저하, 기아(starvation) 가능

### 조건 3: 비선점 (No Preemption) 깨기

**방법: 락 획득 실패 시 보유한 자원을 자발적으로 해제한다.**

```java
boolean tryTransfer(Account from, Account to, int amount) {
    while (true) {
        if (from.lock.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                if (to.lock.tryLock(100, TimeUnit.MILLISECONDS)) {
                    try {
                        // 이체 수행
                        return true;
                    } finally {
                        to.lock.unlock();
                    }
                }
            } finally {
                from.lock.unlock();  // 실패 시 보유 락 해제
            }
        }
        Thread.sleep(new Random().nextInt(50));  // 랜덤 백오프
    }
}
```

- `tryLock` + 타임아웃으로 강제 해제
- 실무: DB 트랜잭션 타임아웃, Redis 락 TTL

### 조건 4: 순환 대기 (Circular Wait) 깨기 ⭐ 가장 실용적

**방법: 모든 자원에 전역 순서를 부여하고, 항상 오름차순으로만 획득한다.**

```python
def safe_transfer(acc_a, acc_b, amount):
    # 계좌 ID 기준 정렬 → 항상 작은 ID 먼저 잠금
    first, second = sorted([acc_a, acc_b], key=lambda a: a.id)

    with first.lock:
        with second.lock:
            if acc_a.balance >= amount:
                acc_a.balance -= amount
                acc_b.balance += amount
```

- 가장 널리 사용되는 방법 (구현 간단, 오버헤드 적음)
- 실무: DB 테이블/행 접근 순서 통일, 락 계층(Lock Hierarchy) 설계
- Linux 커널의 `lockdep`은 락 순서 위반을 런타임에 탐지한다

**실전 요약:**

| 조건 | 해결 방법 | 실용성 | 비용 |
|------|----------|--------|------|
| 상호 배제 | 락-프리, atomic | 중 | 높음 (구현 복잡) |
| 점유 대기 | 한 번에 모든 자원 요청 | 중 | 중 (자원 낭비) |
| 비선점 | tryLock + 타임아웃 | 높음 | 낮음 |
| 순환 대기 | 자원 순서 지정 | **가장 높음** | **가장 낮음** |

> ✅ 실무에서는 **순환 대기 제거(Lock Ordering)**가 가장 보편적이고 효과적인 방법이다. tryLock + 타임아웃을 보조적으로 함께 사용하면 더욱 안전하다.
