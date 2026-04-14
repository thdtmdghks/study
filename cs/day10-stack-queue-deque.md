# Day 10 - 자료구조: Stack, Queue, Deque

## 📌 1. 핵심 질문

> **Stack 두 개로 Queue를 구현하면 시간복잡도는?**

이 질문에 대한 답은 문서 마지막 섹션에서 상세히 다룬다. 먼저 각 자료구조를 깊이 이해하자.

---

## 📖 2. 개념 설명

### 2.1 Stack (스택)

**원리:** LIFO (Last In, First Out) — 마지막에 넣은 데이터가 가장 먼저 나온다.

**핵심 연산:**

| 연산 | 설명 | 시간복잡도 |
|------|------|-----------|
| `push(x)` | 스택 꼭대기에 원소 삽입 | O(1) |
| `pop()` | 스택 꼭대기 원소 제거 및 반환 | O(1) |
| `peek()/top()` | 꼭대기 원소 확인 (제거 안 함) | O(1) |
| `isEmpty()` | 스택이 비었는지 확인 | O(1) |

#### 배열 기반 구현

```python
class ArrayStack:
    def __init__(self, capacity=100):
        self._data = [None] * capacity
        self._top = -1

    def push(self, val):
        self._top += 1
        self._data[self._top] = val

    def pop(self):
        val = self._data[self._top]
        self._top -= 1
        return val

    def peek(self):
        return self._data[self._top]

    def is_empty(self):
        return self._top == -1
```

- **장점:** 캐시 지역성(cache locality)이 좋아 접근 속도가 빠르다.
- **단점:** 고정 크기. 동적 배열(예: Python `list`)을 쓰면 해결되지만, 리사이징 시 O(n) 비용이 발생한다 (상각 O(1)).

#### 연결 리스트 기반 구현

```python
class Node:
    __slots__ = ('val', 'next')
    def __init__(self, val, nxt=None):
        self.val = val
        self.next = nxt

class LinkedStack:
    def __init__(self):
        self._head = None

    def push(self, val):
        self._head = Node(val, self._head)

    def pop(self):
        val = self._head.val
        self._head = self._head.next
        return val

    def peek(self):
        return self._head.val

    def is_empty(self):
        return self._head is None
```

- **장점:** 크기 제한 없음. 항상 O(1) push/pop (리사이징 없음).
- **단점:** 노드마다 포인터 오버헤드, 캐시 지역성 나쁨.

---

### 2.2 Queue (큐)

**원리:** FIFO (First In, First Out) — 먼저 넣은 데이터가 먼저 나온다.

**핵심 연산:**

| 연산 | 설명 | 시간복잡도 |
|------|------|-----------|
| `enqueue(x)` | 큐 뒤쪽에 원소 삽입 | O(1) |
| `dequeue()` | 큐 앞쪽 원소 제거 및 반환 | O(1) |
| `peek()/front()` | 앞쪽 원소 확인 | O(1) |
| `isEmpty()` | 큐가 비었는지 확인 | O(1) |

#### 배열 기반 구현의 문제

단순 배열로 큐를 구현하면 `dequeue` 시 앞쪽 공간이 낭비된다:

```
초기:    [A][B][C][D][_][_]
          ^front       ^rear

dequeue 2회 후:
         [_][_][C][D][_][_]
               ^front ^rear
→ 앞의 2칸이 영원히 낭비됨!
```

**해결 1:** dequeue 시 원소를 앞으로 이동 → O(n)으로 비효율적.
**해결 2:** **원형 큐(Circular Queue)** 사용.

#### 원형 큐 (Circular Queue)

배열의 끝과 시작을 논리적으로 연결하여 공간 낭비를 해결한다.

```python
class CircularQueue:
    def __init__(self, capacity):
        self._data = [None] * (capacity + 1)  # 한 칸 여유 (full/empty 구분)
        self._front = 0
        self._rear = 0
        self._cap = capacity + 1

    def enqueue(self, val):
        self._data[self._rear] = val
        self._rear = (self._rear + 1) % self._cap

    def dequeue(self):
        val = self._data[self._front]
        self._front = (self._front + 1) % self._cap
        return val

    def is_empty(self):
        return self._front == self._rear

    def is_full(self):
        return (self._rear + 1) % self._cap == self._front
```

**핵심 포인트:**
- `% capacity`(모듈러 연산)로 인덱스를 순환시킨다.
- 빈 상태와 가득 찬 상태를 구분하기 위해 한 칸을 비워둔다 (또는 `size` 변수를 별도로 관리).

---

### 2.3 Deque (덱, Double-Ended Queue)

**원리:** 양쪽 끝에서 삽입과 삭제가 모두 가능한 자료구조.

| 연산 | 설명 | 시간복잡도 |
|------|------|-----------|
| `push_front(x)` | 앞쪽에 삽입 | O(1) |
| `push_back(x)` | 뒤쪽에 삽입 | O(1) |
| `pop_front()` | 앞쪽 제거 | O(1) |
| `pop_back()` | 뒤쪽 제거 | O(1) |

- Stack과 Queue를 모두 대체할 수 있는 일반화된 자료구조.
- Python의 `collections.deque`는 이중 연결 리스트 기반으로 구현되어 있다.

```python
from collections import deque

dq = deque()
dq.append(1)       # push_back
dq.appendleft(2)   # push_front
dq.pop()            # pop_back → 1
dq.popleft()        # pop_front → 2
```

**구현 방법:**
- **이중 연결 리스트:** 양쪽 끝 노드에 대한 포인터를 유지. 모든 연산 O(1).
- **원형 배열:** 원형 큐를 확장하여 front 방향으로도 삽입/삭제 가능하게 구현.

---

### 2.4 Priority Queue 맛보기

일반 큐와 달리 **우선순위가 높은 원소가 먼저** 나온다.

| 구현 방식 | enqueue | dequeue (최우선) |
|-----------|---------|-----------------|
| 정렬되지 않은 배열 | O(1) | O(n) |
| 정렬된 배열 | O(n) | O(1) |
| **힙(Heap)** | **O(log n)** | **O(log n)** |

> 힙 기반 Priority Queue는 **Day 13**에서 상세히 다룬다.

```python
import heapq

pq = []
heapq.heappush(pq, 3)
heapq.heappush(pq, 1)
heapq.heappush(pq, 2)
heapq.heappop(pq)  # → 1 (최솟값)
```

---

### 2.5 시간복잡도 비교표

| 연산 | Stack | Queue | Deque | Priority Queue (Heap) |
|------|-------|-------|-------|-----------------------|
| 삽입 | O(1) | O(1) | O(1) | O(log n) |
| 삭제 | O(1) | O(1) | O(1) | O(log n) |
| 조회 (top/front) | O(1) | O(1) | O(1) | O(1) |
| 임의 접근 | O(n) | O(n) | O(n) | O(n) |
| 탐색 | O(n) | O(n) | O(n) | O(n) |

---

## 💻 3. 예시

### 3.1 Stack으로 괄호 검사

```python
def is_valid(s: str) -> bool:
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for ch in s:
        if ch in '([{':
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack[-1] != pairs[ch]:
                return False
            stack.pop()
    return len(stack) == 0
```

```
is_valid("({[]})")  → True
is_valid("([)]")    → False
```

**원리:** 여는 괄호는 push, 닫는 괄호를 만나면 pop하여 짝이 맞는지 확인.

---

### 3.2 Stack으로 후위 표기법(Postfix) 계산

후위 표기법: `3 4 + 2 *` → 중위: `(3 + 4) * 2` → 결과: `14`

```python
def eval_postfix(tokens: list) -> int:
    stack = []
    ops = {'+': lambda a, b: a + b, '-': lambda a, b: a - b,
           '*': lambda a, b: a * b, '/': lambda a, b: int(a / b)}
    for t in tokens:
        if t in ops:
            b, a = stack.pop(), stack.pop()
            stack.append(ops[t](a, b))
        else:
            stack.append(int(t))
    return stack[0]
```

```
eval_postfix(["3", "4", "+", "2", "*"])  → 14
```

**주의:** 연산자를 만나면 **두 번째로 pop한 값이 왼쪽 피연산자**이다 (순서 중요).

---

### 3.3 Stack 2개로 Queue 구현 (상각 분석 포함)

```python
class QueueWithTwoStacks:
    def __init__(self):
        self._in = []   # enqueue용
        self._out = []  # dequeue용

    def enqueue(self, val):
        self._in.append(val)

    def dequeue(self):
        if not self._out:
            while self._in:
                self._out.append(self._in.pop())
        return self._out.pop()
```

**동작 과정:**

```
enqueue(1), enqueue(2), enqueue(3):
  _in  = [1, 2, 3]
  _out = []

dequeue():
  _out이 비었으므로 _in → _out으로 전부 이동
  _in  = []
  _out = [3, 2, 1]
  _out.pop() → 1 ✓ (FIFO 순서)

dequeue():
  _out = [3, 2]
  _out.pop() → 2 ✓

enqueue(4):
  _in = [4]

dequeue():
  _out = [3]
  _out.pop() → 3 ✓
```

**상각 분석:** 각 원소는 `_in`에 push 1회, `_in`에서 pop 1회, `_out`에 push 1회, `_out`에서 pop 1회 — 총 4회 연산. 따라서 n개 원소에 대해 총 O(4n) = **O(n)**, 원소당 **상각 O(1)**.

> 상세 증명은 섹션 6에서 다룬다.

---

### 3.4 BFS에서 Queue 활용

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order
```

```
graph = {0: [1,2], 1: [3], 2: [3], 3: []}
bfs(graph, 0)  → [0, 1, 2, 3]
```

**Queue가 BFS에 필수인 이유:** 같은 깊이의 노드를 먼저 처리해야 하므로 FIFO 순서가 필요하다.

---

### 3.5 슬라이딩 윈도우 최대값에서 Deque 활용

> 배열에서 크기 k인 윈도우를 이동하며 각 위치의 최대값을 구하라.

```python
from collections import deque

def max_sliding_window(nums: list, k: int) -> list:
    dq = deque()  # 인덱스 저장, 값은 단조 감소 유지
    result = []
    for i, val in enumerate(nums):
        # 윈도우 범위 밖의 인덱스 제거
        if dq and dq[0] <= i - k:
            dq.popleft()
        # 현재 값보다 작은 값들은 더 이상 최대값 후보가 될 수 없으므로 제거
        while dq and nums[dq[-1]] <= val:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(nums[dq[0]])
    return result
```

```
max_sliding_window([1,3,-1,-3,5,3,6,7], 3)
→ [3, 3, 5, 5, 6, 7]
```

**핵심:** Deque에 **단조 감소(monotone decreasing)** 순서로 인덱스를 유지한다. 앞쪽(`dq[0]`)이 항상 현재 윈도우의 최대값. 전체 시간복잡도 **O(n)** — 각 원소가 deque에 최대 1번 삽입, 1번 삭제.

---

## 🌐 4. CS에서의 활용

### 4.1 함수 호출 스택 (Call Stack)

프로그램이 함수를 호출할 때마다 **스택 프레임**이 콜 스택에 push된다:

```
main() 호출 → funcA() 호출 → funcB() 호출

콜 스택:
| funcB() |  ← top (현재 실행 중)
| funcA() |
| main()  |
```

- `funcB()`가 return하면 pop → `funcA()`로 복귀.
- **스택 오버플로우:** 재귀가 너무 깊으면 스택 공간이 초과되어 발생.

### 4.2 브라우저 뒤로가기/앞으로가기

```
Back Stack: [홈, 검색, 블로그]  ← 현재 페이지: 블로그
Forward Stack: []

"뒤로가기" 클릭:
  Back Stack에서 pop → "블로그"를 Forward Stack에 push
  Back Stack: [홈, 검색]  ← 현재 페이지: 검색
  Forward Stack: [블로그]

"앞으로가기" 클릭:
  Forward Stack에서 pop → "블로그"를 Back Stack에 push
  Back Stack: [홈, 검색, 블로그]  ← 현재 페이지: 블로그
  Forward Stack: []
```

두 개의 Stack으로 뒤로가기/앞으로가기를 구현한다.

### 4.3 OS 작업 스케줄링

- **프로세스 스케줄링:** Ready Queue에 프로세스를 넣고 FIFO 순서로 CPU를 할당 (Round Robin).
- **I/O 요청 큐:** 디스크 I/O 요청을 큐에 넣고 순서대로 처리.
- **Priority Queue:** 우선순위 기반 스케줄링 (높은 우선순위 프로세스 먼저 실행).

### 4.4 메시지 큐

분산 시스템에서 서비스 간 비동기 통신에 사용:

```
Producer → [Message Queue] → Consumer
           (FIFO 순서 보장)
```

- 예: Kafka, RabbitMQ, AWS SQS
- **장점:** 서비스 간 결합도 감소, 부하 분산, 장애 격리.

---

## 🎯 5. 면접 질문 & 답변

### Q1. Stack과 Queue의 차이점과 각각 언제 사용하는가?

**A:** Stack은 LIFO로 가장 최근 데이터를 먼저 처리할 때 사용한다 — DFS, 괄호 검사, Undo 기능, 재귀 시뮬레이션. Queue는 FIFO로 순서대로 처리할 때 사용한다 — BFS, 작업 스케줄링, 버퍼. 핵심 차이는 삽입과 삭제가 같은 쪽(Stack)인지 반대쪽(Queue)인지이다.

### Q2. 원형 큐에서 빈 상태와 가득 찬 상태를 어떻게 구분하는가?

**A:** 두 가지 방법이 있다:
1. **한 칸 비우기:** 배열 크기를 `capacity + 1`로 잡고, `(rear + 1) % size == front`이면 full, `rear == front`이면 empty.
2. **count 변수 사용:** 별도의 `count` 변수를 유지하여 `count == 0`이면 empty, `count == capacity`이면 full.

첫 번째 방법은 추가 변수 없이 구현 가능하지만 한 칸을 낭비한다. 두 번째 방법은 공간 낭비가 없지만 count 동기화가 필요하다 (멀티스레드 환경에서 주의).

### Q3. Deque로 Stack과 Queue를 모두 구현할 수 있는데, 왜 별도의 자료구조가 필요한가?

**A:** 기능적으로는 Deque가 상위 호환이지만, 별도 자료구조가 필요한 이유:
- **의도 명확성:** Stack을 쓰면 "LIFO 접근만 한다"는 의도가 코드에 드러난다. Deque를 쓰면 양쪽 접근이 가능하므로 의도가 불분명해진다.
- **인터페이스 제한:** 불필요한 연산을 노출하지 않아 버그를 방지한다 (예: Stack에서 실수로 앞쪽 삭제).
- **최적화 가능성:** 특정 용도에 맞게 메모리와 성능을 최적화할 수 있다.

---

## 🔑 6. 핵심 질문 답변: Stack 2개로 Queue 구현의 상각 O(1) 증명

### 구조 복습

- `_in` 스택: enqueue 시 push
- `_out` 스택: dequeue 시 pop. 비어있으면 `_in`의 모든 원소를 `_out`으로 이동.

### 상각 분석 (Amortized Analysis) — Aggregate Method

n번의 enqueue와 n번의 dequeue를 수행한다고 가정하자.

**각 원소의 생애주기:**

```
원소 x의 여정:
1. _in.push(x)      ← enqueue 시 (1회)
2. _in.pop(x)       ← _out으로 이동 시 (최대 1회)
3. _out.push(x)     ← _out으로 이동 시 (최대 1회)
4. _out.pop(x)      ← dequeue 시 (1회)
```

- 각 원소는 **정확히 4번**의 O(1) 연산을 거친다.
- n개 원소에 대해 총 연산 횟수: **4n**
- 총 2n번의 연산(enqueue n번 + dequeue n번)에 대해 총 비용 4n
- **연산당 상각 비용: 4n / 2n = O(1)**

### 상각 분석 — Accounting Method (회계법)

각 enqueue 연산에 **3원**의 비용을 부과한다:
- 1원: `_in.push()` 실제 비용
- 1원: 나중에 `_in.pop()` 할 때 사용할 크레딧
- 1원: 나중에 `_out.push()` 할 때 사용할 크레딧

각 dequeue 연산에 **1원**의 비용을 부과한다:
- 1원: `_out.pop()` 실제 비용
- `_out`이 비어서 이동이 필요한 경우? → enqueue 때 미리 저축한 크레딧으로 충당!

```
enqueue 상각 비용: 3 (실제 1 + 저축 2)
dequeue 상각 비용: 1 (실제 1 + 저축분 사용)
```

**크레딧이 음수가 되지 않으므로** 상각 분석이 유효하다.

### 상각 분석 — Potential Method (퍼텐셜법)

퍼텐셜 함수: **Φ = 2 × |_in|** (in 스택의 원소 수의 2배)

- **enqueue:** 실제 비용 1, Φ 변화 = +2 → 상각 비용 = 1 + 2 = **3**
- **dequeue (_out이 비어있지 않을 때):** 실제 비용 1, Φ 변화 = 0 → 상각 비용 = **1**
- **dequeue (_out이 비어서 k개 이동):** 실제 비용 = 2k + 1 (k번 pop + k번 push + 1번 pop), Φ 변화 = -2k → 상각 비용 = 2k + 1 - 2k = **1**

**결론: enqueue O(1) 상각, dequeue O(1) 상각.**

### 주의사항

| 분석 | enqueue | dequeue |
|------|---------|---------|
| 최악 (Worst-case) | O(1) | **O(n)** |
| 상각 (Amortized) | O(1) | **O(1)** |

- 개별 dequeue는 최악 O(n)이 될 수 있다 (이동 발생 시).
- 하지만 **연속된 연산의 평균**으로 보면 O(1)이 보장된다.
- 실시간 시스템처럼 **개별 연산의 최악 시간이 중요한 경우**에는 이 구현이 적합하지 않을 수 있다.

---

> 📅 **다음:** Day 11 학습 예정
> 📅 **이전:** Day 9 학습 완료
