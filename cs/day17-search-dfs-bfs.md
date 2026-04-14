# Day 17 - 알고리즘: 탐색 (Binary Search, DFS, BFS)

> 71일 CS 커리큘럼 — Day 17

---

## 1. 핵심 질문

> **DFS와 BFS는 각각 어떤 문제 유형에 적합한가?**

이 질문에 대한 답은 문서 마지막 섹션(6장)에서 상세히 다룬다. 먼저 각 알고리즘의 개념과 구현을 깊이 이해한 뒤, 최종적으로 문제 유형별 적합성을 분석한다.

---

## 2. 개념 설명

### 2.1 Binary Search (이진 탐색)

#### 전제조건

- 탐색 대상이 **정렬(sorted)** 되어 있어야 한다.
- 비교 연산이 가능한 데이터여야 한다.
- 시간 복잡도: **O(log n)** — 매 단계마다 탐색 범위가 절반으로 줄어든다.

#### 구현: 반복(Iterative)

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

#### 구현: 재귀(Recursive)

```python
def binary_search_rec(arr, target, lo, hi):
    if lo > hi:
        return -1
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_rec(arr, target, mid + 1, hi)
    else:
        return binary_search_rec(arr, target, lo, mid - 1)
```

#### lower_bound / upper_bound

| 함수 | 정의 | 반환값 |
|------|------|--------|
| `lower_bound` | `target` **이상**인 첫 번째 위치 | 삽입 가능한 가장 왼쪽 인덱스 |
| `upper_bound` | `target` **초과**인 첫 번째 위치 | 삽입 가능한 가장 오른쪽 인덱스 |

```python
def lower_bound(arr, target):
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo

def upper_bound(arr, target):
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] <= target:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

- `target`의 **개수** = `upper_bound(target) - lower_bound(target)`

#### 변형: Parametric Search (결정 문제로 변환)

"최적값을 구하라" → "값 X가 가능한가?" 라는 **결정 문제(decision problem)** 로 변환한다.

핵심 패턴:
1. 답의 범위 `[lo, hi]`를 설정한다.
2. `mid` 값이 조건을 만족하는지 판별하는 `check(mid)` 함수를 작성한다.
3. 조건 만족 여부에 따라 범위를 좁힌다.

```python
def parametric_search(lo, hi, check):
    while lo < hi:
        mid = (lo + hi) // 2
        if check(mid):  # 조건 만족 → 더 작은 값 시도
            hi = mid
        else:
            lo = mid + 1
    return lo
```

---

### 2.2 DFS (Depth-First Search, 깊이 우선 탐색)

#### 핵심 아이디어

한 경로를 **끝까지** 탐색한 뒤, 더 이상 갈 곳이 없으면 되돌아와서(backtrack) 다른 경로를 탐색한다.

#### 구현: 재귀

```python
def dfs(graph, node, visited):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
```

#### 구현: 스택(명시적)

```python
def dfs_stack(graph, start):
    visited = set()
    stack = [start]
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                stack.append(neighbor)
    return visited
```

#### 방문 처리

- **반드시** 방문 여부를 기록해야 무한 루프를 방지한다.
- 그래프에 사이클이 있으면 방문 체크 없이는 종료되지 않는다.

#### 시간/공간 복잡도

| | 인접 리스트 | 인접 행렬 |
|---|---|---|
| 시간 | O(V + E) | O(V²) |
| 공간 | O(V) (재귀 스택/명시적 스택) | O(V) |

- V: 정점 수, E: 간선 수

#### 역추적(Backtracking)과의 관계

DFS는 백트래킹의 **기반 구조**이다. 백트래킹은 DFS에 **가지치기(pruning)** 를 추가한 것이다.

```python
def backtrack(path, choices):
    if is_solution(path):
        result.append(path[:])
        return
    for choice in choices:
        if is_valid(choice, path):  # 가지치기
            path.append(choice)
            backtrack(path, remaining(choices, choice))
            path.pop()  # 되돌리기
```

- DFS: 모든 노드를 방문
- 백트래킹: 유망하지 않은 경로를 **조기 차단**하여 탐색 공간을 줄임

---

### 2.3 BFS (Breadth-First Search, 너비 우선 탐색)

#### 핵심 아이디어

시작 노드에서 **가까운 노드부터** 레벨 단위로 탐색한다.

#### 구현: 큐 기반

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return visited
```

#### 최단 경로 보장 (무가중치 그래프)

- BFS는 **무가중치 그래프**에서 시작점으로부터 각 노드까지의 **최단 거리**를 보장한다.
- 이유: 레벨 k의 모든 노드를 방문한 후에야 레벨 k+1의 노드를 방문하기 때문이다.

```python
def bfs_shortest(graph, start):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in dist:
                dist[neighbor] = dist[node] + 1
                queue.append(neighbor)
    return dist
```

#### 레벨별 탐색

트리/그래프를 레벨 단위로 처리해야 할 때 유용하다.

```python
def bfs_level(graph, start):
    visited = {start}
    queue = deque([start])
    level = 0
    while queue:
        size = len(queue)  # 현재 레벨의 노드 수
        for _ in range(size):
            node = queue.popleft()
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        level += 1
```

#### 시간/공간 복잡도

| | 인접 리스트 | 인접 행렬 |
|---|---|---|
| 시간 | O(V + E) | O(V²) |
| 공간 | O(V) (큐 + visited) | O(V) |

---

### 2.4 DFS vs BFS 비교표

| 기준 | DFS | BFS |
|------|-----|-----|
| 자료구조 | 스택 (재귀 호출 스택 포함) | 큐 |
| 탐색 순서 | 깊이 우선 (한 경로를 끝까지) | 너비 우선 (레벨 단위) |
| 메모리 | O(깊이) — 깊은 그래프에서 유리 | O(너비) — 넓은 그래프에서 불리 |
| 최단 경로 | **보장 안 됨** | **보장됨** (무가중치) |
| 완전성 | 무한 깊이 시 종료 안 될 수 있음 | **완전** (유한 그래프에서 반드시 해를 찾음) |
| 사이클 처리 | 방문 배열 필수 | 방문 배열 필수 |
| 구현 난이도 | 재귀로 간결 | 큐 사용으로 직관적 |

---

## 3. 예시

### 3.1 Binary Search 변형 문제

#### 문제 1: 회전 정렬 배열에서 target 찾기

`[4,5,6,7,0,1,2]`처럼 정렬 배열이 한 지점에서 회전된 경우:

```python
def search_rotated(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:  # 왼쪽 정렬
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:  # 오른쪽 정렬
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

핵심: 매 단계마다 **정렬된 절반**을 식별하여 target이 그 범위에 있는지 판단한다.

#### 문제 2: 회전 배열의 최소값 찾기

```python
def find_min(nums):
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] > nums[hi]:
            lo = mid + 1
        else:
            hi = mid
    return nums[lo]
```

핵심: `nums[mid] > nums[hi]`이면 최소값은 오른쪽에 있다.

#### 문제 3: Parametric Search — 나무 자르기

> 절단기 높이 H를 설정하면 H 이상인 나무만 잘린다. 필요한 나무 길이 M 이상을 얻을 수 있는 최대 H는?

```python
def max_cut_height(trees, M):
    lo, hi = 0, max(trees)
    while lo < hi:
        mid = (lo + hi + 1) // 2  # 상한 이진탐색
        total = sum(t - mid for t in trees if t > mid)
        if total >= M:
            lo = mid
        else:
            hi = mid - 1
    return lo
```

핵심: "높이 H로 잘랐을 때 M 이상 얻을 수 있는가?" → 결정 문제로 변환.

---

### 3.2 DFS로 연결 요소(Connected Components) 찾기

```python
def count_components(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    count = 0
    for node in range(n):
        if node not in visited:
            dfs(graph, node, visited)
            count += 1
    return count

# n=5, edges=[(0,1),(1,2),(3,4)] → 2개의 연결 요소
```

---

### 3.3 BFS로 최단 경로

```python
from collections import deque

def shortest_path(graph, start, end):
    queue = deque([(start, [start])])
    visited = {start}
    while queue:
        node, path = queue.popleft()
        if node == end:
            return path
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    return []  # 경로 없음
```

---

### 3.4 미로 탐색 (BFS 최단 경로)

```python
from collections import deque

def solve_maze(maze, start, end):
    rows, cols = len(maze), len(maze[0])
    dx, dy = [-1, 1, 0, 0], [0, 0, -1, 1]
    queue = deque([(start[0], start[1], 0)])
    visited = {(start[0], start[1])}

    while queue:
        x, y, dist = queue.popleft()
        if (x, y) == end:
            return dist
        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < rows and 0 <= ny < cols and maze[nx][ny] == 0 and (nx, ny) not in visited:
                visited.add((nx, ny))
                queue.append((nx, ny, dist + 1))
    return -1  # 도달 불가

# 0: 통로, 1: 벽
maze = [
    [0, 0, 1, 0],
    [1, 0, 0, 0],
    [0, 0, 1, 0],
    [0, 0, 0, 0]
]
print(solve_maze(maze, (0, 0), (3, 3)))  # 최단 거리 출력
```

---

## 4. CS 활용

### 4.1 DB 인덱스 검색 — Binary Search

- 데이터베이스의 **B-Tree / B+Tree 인덱스**는 이진 탐색의 확장이다.
- `SELECT * FROM users WHERE id = 42` → 인덱스를 통해 O(log n)에 레코드를 찾는다.
- `lower_bound`/`upper_bound` 개념은 **범위 쿼리**(`WHERE age BETWEEN 20 AND 30`)에 직접 대응된다.

### 4.2 웹 크롤러 — BFS

- 시작 URL에서 링크를 따라가며 **레벨 단위**로 페이지를 수집한다.
- BFS를 사용하면 시작 페이지에서 **가까운 페이지부터** 크롤링하여 중요도 높은 페이지를 우선 처리한다.
- `visited` 집합 = 이미 크롤링한 URL 목록 (중복 방문 방지).

### 4.3 파일 시스템 탐색 — DFS

- `find` 명령어, `os.walk()` 등은 DFS 방식으로 디렉토리 트리를 탐색한다.
- 한 디렉토리를 끝까지 파고든 뒤 형제 디렉토리로 이동한다.
- 재귀적 구조가 파일 시스템의 트리 구조와 자연스럽게 대응된다.

### 4.4 네트워크 브로드캐스트 — BFS

- 네트워크에서 패킷을 **홉(hop) 단위**로 전파하는 것은 BFS와 동일한 구조이다.
- 라우팅 프로토콜(OSPF 등)에서 최단 경로 계산에 BFS 변형(Dijkstra)을 사용한다.
- 소셜 네트워크의 "n촌 관계" 탐색도 BFS 레벨 탐색과 같다.

---

## 5. 면접 질문 & 답변

### Q1. 이진 탐색에서 `(lo + hi) / 2` 대신 `lo + (hi - lo) / 2`를 쓰는 이유는?

**A:** 정수 오버플로우 방지. `lo + hi`가 정수 최대값을 초과할 수 있다. `lo + (hi - lo) / 2`는 수학적으로 동일하지만 중간 계산에서 오버플로우가 발생하지 않는다. Python은 임의 정밀도 정수를 지원하므로 문제가 없지만, C/C++/Java에서는 반드시 이 방식을 사용해야 한다.

### Q2. DFS로 최단 경로를 구할 수 없는 이유는?

**A:** DFS는 한 경로를 끝까지 탐색하므로, 먼저 발견한 경로가 최단이라는 보장이 없다. 예를 들어:

```
A → B → C → D  (거리 3)
A → D           (거리 1)
```

DFS가 A→B→C→D를 먼저 탐색하면 거리 3을 반환한다. 반면 BFS는 레벨 1에서 A→D를 발견하므로 거리 1을 정확히 반환한다. 단, **모든 경로를 탐색하고 최소값을 취하면** DFS로도 최단 경로를 구할 수 있지만, 이는 BFS보다 비효율적이다.

### Q3. 가중치 그래프에서 BFS 대신 무엇을 사용해야 하는가?

**A:** 가중치가 있는 그래프에서는 BFS가 최단 경로를 보장하지 않는다. 대안:

| 조건 | 알고리즘 | 시간 복잡도 |
|------|----------|-------------|
| 양의 가중치만 존재 | **Dijkstra** | O((V+E) log V) |
| 음의 가중치 존재 | **Bellman-Ford** | O(VE) |
| 모든 쌍 최단 경로 | **Floyd-Warshall** | O(V³) |
| 가중치가 0 또는 1 | **0-1 BFS** (deque 사용) | O(V+E) |

---

## 6. 핵심 질문 답변: DFS/BFS 문제 유형별 적합성 상세 분석

### DFS가 적합한 문제 유형

| 유형 | 이유 | 대표 문제 |
|------|------|-----------|
| **경로 존재 여부** | 하나의 경로만 찾으면 되므로 깊이 탐색이 효율적 | 미로에서 출구 존재 여부 |
| **연결 요소 탐색** | 모든 노드를 방문하면 되므로 DFS/BFS 모두 가능하나, 재귀 DFS가 구현이 간결 | 섬의 개수, 연결 요소 수 |
| **사이클 탐지** | 방문 중인 노드를 다시 만나면 사이클 — DFS의 재귀 스택으로 자연스럽게 판별 | 방향 그래프 사이클 탐지 |
| **위상 정렬** | DFS 후위 순회의 역순이 위상 정렬 결과 | 작업 스케줄링, 빌드 의존성 |
| **백트래킹** | 모든 가능한 조합/순열 탐색 후 되돌리기 — DFS 구조가 필수 | N-Queen, 스도쿠, 부분집합 |
| **트리 순회** | 전위/중위/후위 순회는 DFS 기반 | 이진 트리 순회 |

### BFS가 적합한 문제 유형

| 유형 | 이유 | 대표 문제 |
|------|------|-----------|
| **최단 경로 (무가중치)** | 레벨 단위 탐색이 최단 거리를 보장 | 미로 최단 거리, 단어 변환 |
| **레벨별 처리** | 같은 깊이의 노드를 한꺼번에 처리 | 트리 레벨 순회, 이진 트리 우측 뷰 |
| **최소 횟수/단계** | "최소 몇 번 만에 도달?" 유형은 BFS의 레벨 = 단계 수 | 나이트 이동, 퍼즐 최소 이동 |
| **다중 시작점 탐색** | 여러 시작점을 큐에 동시에 넣고 탐색 | 토마토 익히기, 불 번지기 |
| **n촌 관계** | 특정 거리 이내의 노드 탐색 | 소셜 네트워크 친구 추천 |

### 판단 기준 요약

```
문제를 읽었을 때:
├── "최단", "최소 횟수", "가장 빠른" → BFS
├── "모든 경우", "가능한 조합", "경로 출력" → DFS (백트래킹)
├── "연결 여부", "도달 가능?" → DFS 또는 BFS (둘 다 가능)
├── "레벨별", "단계별" → BFS
├── "위상 정렬", "사이클" → DFS
└── "정렬된 배열에서 탐색" → Binary Search
```

> **핵심 원칙:** "최단"이 보이면 BFS, "모든 경우"가 보이면 DFS. 확신이 없으면 문제의 **요구 사항**(최적해 vs 존재 여부 vs 전수 탐색)을 먼저 파악하라.

---

> 📅 Day 17 완료. Day 18에서는 **그래프 심화 (Dijkstra, 위상 정렬, Union-Find)** 를 다룬다.
