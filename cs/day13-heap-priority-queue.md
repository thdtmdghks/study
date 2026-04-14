# Day 13 - 자료구조: Heap, 우선순위 큐

> 71일 CS 커리큘럼 | Day 13

---

## 1. 핵심 질문

시작하기 전에 다음 질문에 스스로 답해보자. 학습 후 섹션 6에서 정답을 확인한다.

1. **배열로 힙을 구현할 때 부모-자식 인덱스 관계는 어떻게 되는가?** 왜 그런 관계가 성립하는지 수학적으로 유도할 수 있는가?
2. **heapify(배열을 힙으로 변환)가 O(n)인 이유는?** 직관적으로 O(n log n)일 것 같은데, 왜 O(n)인지 증명할 수 있는가?

---

## 2. 개념 설명

### 2.1 완전 이진 트리 (Complete Binary Tree)

힙의 기반이 되는 트리 구조다.

- 마지막 레벨을 제외한 모든 레벨이 완전히 채워져 있다
- 마지막 레벨은 왼쪽부터 순서대로 채워진다

```
        1            ← 레벨 0 (루트)
       / \
      2    3         ← 레벨 1
     / \  /
    4   5 6          ← 레벨 2 (왼쪽부터 채움)
```

이 성질 덕분에 **배열로 빈 공간 없이** 표현할 수 있다.

### 2.2 힙 속성 (Heap Property)

| 종류 | 조건 | 루트 |
|------|------|------|
| **최대 힙 (Max-Heap)** | 부모 ≥ 자식 | 최댓값 |
| **최소 힙 (Min-Heap)** | 부모 ≤ 자식 | 최솟값 |

주의: 힙은 **부분 정렬(partial order)** 상태다. 형제 노드 간에는 대소 관계가 보장되지 않는다.

### 2.3 배열 기반 구현과 인덱스 관계

완전 이진 트리를 레벨 순서(BFS 순서)로 배열에 저장한다.

```
인덱스:  [0]  1   2   3   4   5   6   7   8   9  10
값:       -   50  30  40  10  20  35  38   5   8  15
              ↑루트

트리 표현 (1-based indexing):

              50 (i=1)
            /        \
        30 (i=2)     40 (i=3)
        /    \       /    \
    10(i=4) 20(i=5) 35(i=6) 38(i=7)
    / \     /
  5(8) 8(9) 15(10)
```

**1-based 인덱스 관계 (인덱스 0은 사용하지 않음):**

| 관계 | 공식 |
|------|------|
| 부모 | `parent(i) = i / 2` (정수 나눗셈) |
| 왼쪽 자식 | `left(i) = 2 * i` |
| 오른쪽 자식 | `right(i) = 2 * i + 1` |

**0-based 인덱스 관계:**

| 관계 | 공식 |
|------|------|
| 부모 | `parent(i) = (i - 1) / 2` |
| 왼쪽 자식 | `left(i) = 2 * i + 1` |
| 오른쪽 자식 | `right(i) = 2 * i + 2` |

### 2.4 삽입 (Insert) — Sift-Up

새 원소를 배열 끝에 추가한 뒤, 힙 속성이 만족될 때까지 부모와 교환하며 올라간다.

```python
def insert(heap, val):
    heap.append(val)
    i = len(heap) - 1
    while i > 1 and heap[i] > heap[i // 2]:  # 최대 힙
        heap[i], heap[i // 2] = heap[i // 2], heap[i]
        i = i // 2
```

- **시간 복잡도: O(log n)** — 트리 높이만큼 올라갈 수 있다.

### 2.5 삭제 (Extract-Max/Min) — Sift-Down

루트를 제거하고, 마지막 원소를 루트로 옮긴 뒤, 힙 속성이 만족될 때까지 자식과 교환하며 내려간다.

```python
def extract_max(heap):
    n = len(heap) - 1
    max_val = heap[1]
    heap[1] = heap[n]
    heap.pop()
    sift_down(heap, 1)
    return max_val

def sift_down(heap, i):
    n = len(heap) - 1
    while 2 * i <= n:
        child = 2 * i
        if child + 1 <= n and heap[child + 1] > heap[child]:
            child += 1  # 오른쪽 자식이 더 크면 선택
        if heap[i] >= heap[child]:
            break
        heap[i], heap[child] = heap[child], heap[i]
        i = child
```

- **시간 복잡도: O(log n)**

### 2.6 Heapify — Bottom-Up 힙 구축

임의의 배열을 힙으로 변환한다. **마지막 내부 노드(n/2)부터 루트(1)까지** sift-down을 수행한다.

```python
def heapify(arr):
    # arr[0]은 더미, arr[1..n]이 실제 데이터
    n = len(arr) - 1
    for i in range(n // 2, 0, -1):
        sift_down(arr, i)
```

**왜 O(n)인가? (핵심!)**

직관적으로 n개 원소에 각각 O(log n) sift-down → O(n log n)으로 보이지만, 실제로는 **각 레벨별 작업량이 다르다.**

높이 h인 노드의 sift-down 비용은 O(h)이다. 높이별 노드 수를 합산하면:

```
높이 h인 노드 수: ⌈n / 2^(h+1)⌉

총 작업량 = Σ (h=0 to log n) ⌈n / 2^(h+1)⌉ × h
          = n × Σ (h=0 to ∞) h / 2^(h+1)
          = n × 1    (등비급수의 미분 형태)
          = O(n)
```

리프 노드(높이 0)는 sift-down 비용이 0이고, 이들이 전체의 절반을 차지한다. 비용이 큰 노드(높이가 높은 노드)는 극소수다. 이 불균형이 O(n)을 만든다.

### 2.7 우선순위 큐 ADT (Priority Queue)

우선순위 큐는 **추상 자료형(ADT)** 이고, 힙은 그 **구현체** 중 하나다.

| 연산 | 설명 | 힙 구현 시간 |
|------|------|-------------|
| `insert(item, priority)` | 원소 삽입 | O(log n) |
| `extract_max()` / `extract_min()` | 최우선 원소 제거 및 반환 | O(log n) |
| `peek()` | 최우선 원소 확인 | O(1) |
| `change_priority(item, new_p)` | 우선순위 변경 | O(log n) |
| `is_empty()` | 비어있는지 확인 | O(1) |

다른 구현과의 비교:

| 구현 | insert | extract | peek |
|------|--------|---------|------|
| 정렬된 배열 | O(n) | O(1) | O(1) |
| 비정렬 배열 | O(1) | O(n) | O(n) |
| **이진 힙** | **O(log n)** | **O(log n)** | **O(1)** |
| 피보나치 힙 | O(1)* | O(log n)* | O(1) |

### 2.8 힙 정렬 (Heap Sort)

1. 배열을 최대 힙으로 heapify — O(n)
2. 루트(최댓값)를 배열 끝과 교환, 힙 크기 1 감소, sift-down — 반복

```python
def heap_sort(arr):
    n = len(arr) - 1
    # 1단계: heapify
    for i in range(n // 2, 0, -1):
        sift_down_range(arr, i, n)
    # 2단계: 정렬
    for end in range(n, 1, -1):
        arr[1], arr[end] = arr[end], arr[1]
        sift_down_range(arr, 1, end - 1)
```

| 항목 | 값 |
|------|-----|
| 시간 복잡도 | O(n log n) — 최선/평균/최악 모두 |
| 공간 복잡도 | O(1) — 제자리 정렬 |
| 안정 정렬 | ❌ 아님 |

---

## 3. 예시

### 3.1 힙 삽입 과정 시각화

최대 힙에 **45**를 삽입하는 과정:

```
초기 상태:                삽입 후 (배열 끝에 추가):
        50                        50
       /  \                      /  \
     30    40                  30    40
    / \                       / \   /
  10  20                    10  20 45

45 > 40 (부모) → 교환:
        50
       /  \
     30    45          ← 45가 올라감
    / \   /
  10  20 40

45 < 50 (부모) → 정지. 완료!

배열: [-, 50, 30, 45, 10, 20, 40]
```

### 3.2 힙 삭제 과정 시각화

최대 힙에서 루트(50)를 삭제:

```
1) 루트와 마지막 원소 교환 후 마지막 제거:
        20                   
       /  \                 
     30    45              
    / \                    
  10   (50 제거됨)         

2) sift-down: 20 < max(30, 45) = 45 → 교환:
        45
       /  \
     30    20
    /
  10

3) 20에 자식 없음 → 정지. 완료!

배열: [-, 45, 30, 20, 10]
```

### 3.3 Heapify 과정 시각화

배열 `[-, 4, 10, 3, 5, 1]`을 최대 힙으로 변환:

```
초기 트리:
        4
       / \
     10    3
    / \
   5   1

n=5, n//2=2 → 인덱스 2부터 시작

--- i=2: sift_down(10) ---
10 > max(5, 1) = 5 → 이미 힙 조건 만족. 변화 없음.

        4
       / \
     10    3
    / \
   5   1

--- i=1: sift_down(4) ---
4 < max(10, 3) = 10 → 교환:

       10
       / \
      4    3
    / \
   5   1

4 < max(5, 1) = 5 → 교환:

       10
       / \
      5    3
    / \
   4   1

완료! 최대 힙: [-, 10, 5, 3, 4, 1]
```

### 3.4 힙 정렬 전체 과정

배열 `[-, 3, 1, 4, 1, 5]`를 오름차순 정렬:

```
1단계: Heapify → [-, 5, 3, 4, 1, 1]

        5
       / \
      3    4
     / \
    1   1

2단계: 반복적으로 최댓값을 뒤로 보냄

[5,3,4,1,1] → swap(5,1) → [1,3,4,1|5] → sift_down → [4,3,1,1|5]
[4,3,1,1|5] → swap(4,1) → [1,3,1|4,5] → sift_down → [3,1,1|4,5]
[3,1,1|4,5] → swap(3,1) → [1,1|3,4,5] → sift_down → [1,1|3,4,5]
[1,1|3,4,5] → swap(1,1) → [1|1,3,4,5]

결과: [1, 1, 3, 4, 5] ✓
```

### 3.5 Top-K 문제 풀이

**문제:** n개의 수에서 가장 큰 k개를 구하라.

**전략:** 크기 k의 **최소 힙**을 유지한다.

```python
import heapq

def top_k(nums, k):
    return heapq.nlargest(k, nums)

# 원리: 크기 k의 최소 힙 유지
def top_k_manual(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)       # O(k)
    for num in nums[k:]:       # O(n-k)
        if num > heap[0]:
            heapq.heapreplace(heap, num)  # O(log k)
    return sorted(heap, reverse=True)
```

- **시간 복잡도: O(n log k)** — 전체 정렬 O(n log n)보다 k가 작을 때 효율적
- **공간 복잡도: O(k)**

---

## 4. CS 활용

### 4.1 OS 프로세스 스케줄링

운영체제는 우선순위 큐로 프로세스를 관리한다.

- **우선순위 기반 스케줄링:** 각 프로세스에 우선순위 부여, 가장 높은 우선순위의 프로세스를 먼저 실행
- **다단계 피드백 큐:** 여러 우선순위 레벨의 큐를 힙으로 관리
- 실시간 시스템에서 **데드라인이 가장 가까운 태스크**를 최소 힙으로 선택 (EDF 스케줄링)

### 4.2 다익스트라 알고리즘 (최단 경로)

최소 힙을 사용하여 **현재까지 거리가 가장 짧은 노드**를 효율적으로 선택한다.

```python
import heapq

def dijkstra(graph, start):
    dist = {v: float('inf') for v in graph}
    dist[start] = 0
    pq = [(0, start)]  # (거리, 노드)
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                heapq.heappush(pq, (dist[v], v))
    return dist
```

- 힙 없이: O(V²) → 힙 사용: **O((V + E) log V)**

### 4.3 이벤트 드리븐 시뮬레이션

시뮬레이션에서 이벤트를 **발생 시각 기준 최소 힙**으로 관리한다.

```python
import heapq

event_queue = []
heapq.heappush(event_queue, (0.5, "패킷 도착"))
heapq.heappush(event_queue, (1.2, "타임아웃"))
heapq.heappush(event_queue, (0.8, "ACK 수신"))

while event_queue:
    time, event = heapq.heappop(event_queue)  # 가장 이른 이벤트
    print(f"t={time}: {event}")
# t=0.5: 패킷 도착
# t=0.8: ACK 수신
# t=1.2: 타임아웃
```

### 4.4 중앙값 스트리밍 (두 개의 힙)

데이터가 실시간으로 들어올 때 **중앙값을 O(log n)에 유지**하는 기법.

```
구조:
  max_heap (왼쪽 절반)  |  min_heap (오른쪽 절반)
  작은 값들의 최대힙     |  큰 값들의 최소힙
       ← 중앙값 →

불변 조건:
  1. max_heap의 모든 원소 ≤ min_heap의 모든 원소
  2. |len(max_heap) - len(min_heap)| ≤ 1
```

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.lo = []  # max-heap (부호 반전)
        self.hi = []  # min-heap

    def add(self, num):
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        if len(self.hi) > len(self.lo):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def median(self):
        if len(self.lo) > len(self.hi):
            return -self.lo[0]
        return (-self.lo[0] + self.hi[0]) / 2
```

---

## 5. 면접 질문 & 답변

### Q1. 힙과 이진 탐색 트리(BST)의 차이점은?

**답변:**

| 비교 항목 | 힙 | BST |
|-----------|-----|-----|
| 정렬 조건 | 부모 ≥ 자식 (또는 ≤) | 왼쪽 < 부모 < 오른쪽 |
| 구조 | 완전 이진 트리 | 제약 없음 |
| 최대/최소 조회 | O(1) | O(log n) ~ O(n) |
| 임의 원소 탐색 | O(n) | O(log n) 평균 |
| 구현 | 배열 | 포인터 기반 |
| 용도 | 우선순위 큐, 정렬 | 탐색, 순서 유지 |

핵심: 힙은 **최대/최소만 빠르게** 접근하면 되는 경우에 최적이고, BST는 **임의 원소 탐색과 순서 순회**가 필요할 때 적합하다.

### Q2. 배열이 힙인지 확인하는 방법은?

**답변:**

모든 내부 노드(인덱스 1 ~ n/2)에 대해 힙 속성을 검증한다.

```python
def is_max_heap(arr, n):
    for i in range(1, n // 2 + 1):
        if 2 * i <= n and arr[i] < arr[2 * i]:
            return False
        if 2 * i + 1 <= n and arr[i] < arr[2 * i + 1]:
            return False
    return True
```

- **시간 복잡도: O(n)** — 모든 내부 노드를 한 번씩 확인
- 리프 노드는 검사할 필요 없다 (자식이 없으므로 자동 만족)

### Q3. k개의 정렬된 리스트를 병합하는 최적 방법은?

**답변:**

크기 k의 최소 힙을 사용한다. 각 리스트의 첫 원소를 힙에 넣고, 가장 작은 원소를 꺼낸 뒤 해당 리스트의 다음 원소를 힙에 넣는다.

```python
import heapq

def merge_k_sorted(lists):
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
    return result
```

- **시간 복잡도: O(N log k)** — N은 전체 원소 수, k는 리스트 수
- **공간 복잡도: O(k)** — 힙 크기

---

## 6. 핵심 질문 답변

### 답변 1: 배열로 힙을 구현할 때 부모-자식 인덱스 관계 유도

완전 이진 트리를 레벨 순서(BFS)로 번호를 매기면 (1-based):

```
레벨 0:  노드 1                    → 1개
레벨 1:  노드 2, 3                 → 2개
레벨 2:  노드 4, 5, 6, 7           → 4개
레벨 k:  노드 2^k ~ 2^(k+1)-1     → 2^k개
```

**왼쪽 자식 유도:**
- 레벨 k의 첫 노드: `2^k`
- 레벨 k에서 j번째 노드(0-indexed): `2^k + j`
- 이 노드의 왼쪽 자식은 레벨 k+1의 `2j`번째 노드: `2^(k+1) + 2j`
- `2^(k+1) + 2j = 2(2^k + j) = 2 × (부모 인덱스)`

따라서: **`left(i) = 2i`**, **`right(i) = 2i + 1`**

**부모 유도:**
- `left(i) = 2i` → `parent(2i) = i` → **`parent(j) = j/2`** (j가 짝수)
- `right(i) = 2i+1` → `parent(2i+1) = i` → **`parent(j) = j/2`** (j가 홀수, 정수 나눗셈)
- 두 경우 모두 **`parent(j) = ⌊j/2⌋`**

### 답변 2: Heapify가 O(n)인 수학적 증명

높이 h인 완전 이진 트리에서:

```
트리 전체 높이: H = ⌊log₂ n⌋

높이 h에 있는 노드 수: ≤ ⌈n / 2^(h+1)⌉

sift-down 시 높이 h인 노드의 최대 교환 횟수: h
```

**총 작업량 T(n):**

```
T(n) = Σ (h=0 to H) (높이 h의 노드 수) × h
     ≤ Σ (h=0 to H) ⌈n / 2^(h+1)⌉ × h
     ≤ n × Σ (h=0 to H) h / 2^(h+1)
     = (n/2) × Σ (h=0 to H) h / 2^h
```

**급수 계산:**

```
S = Σ (h=0 to ∞) h × x^h  (x = 1/2)

이것은 등비급수의 미분 형태:
Σ x^h = 1/(1-x)
양변 미분: Σ h × x^(h-1) = 1/(1-x)²
양변에 x 곱: Σ h × x^h = x/(1-x)²

x = 1/2 대입:
S = (1/2) / (1/2)² = (1/2) / (1/4) = 2
```

**따라서:**

```
T(n) ≤ (n/2) × 2 = n

∴ T(n) = O(n)
```

**직관적 이해:**

```
높이 0 (리프):     ~n/2개 노드 × 0번 교환 = 0
높이 1:            ~n/4개 노드 × 1번 교환 = n/4
높이 2:            ~n/8개 노드 × 2번 교환 = n/4
높이 3:            ~n/16개 노드 × 3번 교환 = 3n/16
...
높이 H (루트):     1개 노드 × H번 교환 = log n

합계: n/4 + n/4 + 3n/16 + ... → n에 수렴
```

대부분의 노드(리프)는 작업량이 0이고, 작업량이 큰 노드(루트 근처)는 극소수다. 이 **불균형**이 O(n log n)이 아닌 O(n)을 만드는 핵심이다.

---

## 요약 정리

```
┌─────────────────────────────────────────────────┐
│              힙 / 우선순위 큐 핵심               │
├─────────────────────────────────────────────────┤
│ 구조: 완전 이진 트리 → 배열로 표현              │
│ 인덱스: parent=i/2, left=2i, right=2i+1         │
│ 삽입: sift-up  O(log n)                         │
│ 삭제: sift-down O(log n)                        │
│ heapify: bottom-up O(n)                         │
│ 힙 정렬: O(n log n), in-place, 불안정           │
│ 우선순위 큐: 힙이 가장 균형 잡힌 구현           │
└─────────────────────────────────────────────────┘
```

---

> **다음 학습:** Day 14로 이어집니다.
