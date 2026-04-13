# Day 15 - 알고리즘: 시간/공간 복잡도 분석 (Big-O, 상각 분석)

> **71일 CS 커리큘럼 | 알고리즘 섹션 첫째 날**
> 지금까지 배운 자료구조를 분석하는 도구를 먼저 익혀, 이후 알고리즘을 배울 때 즉시 적용한다.

---

## 1. 핵심 질문

> **동적 배열(Dynamic Array)의 `append` 연산이 상각(amortized) O(1)인 이유를 세 가지 분석 방법으로 설명할 수 있는가?**

이 질문에 답하려면 점근 표기법, 최악 케이스 분석, 그리고 상각 분석 세 가지 기법을 모두 이해해야 한다. 이 가이드를 끝까지 학습한 뒤 [섹션 6](#6-핵심-질문-답변-동적-배열-append의-상각-o1-증명)에서 완전한 증명을 확인하자.

---

## 2. 개념 설명

### 2.1 점근 표기법 (Asymptotic Notation)

입력 크기 `n`이 충분히 클 때 함수의 **성장률(growth rate)**만을 비교하는 수학적 도구다.

#### Big-O (상한, Upper Bound)

> **정의:** f(n) = O(g(n)) ⟺ ∃ c > 0, n₀ > 0 such that ∀ n ≥ n₀: f(n) ≤ c · g(n)

- "f(n)은 **최대** g(n) 정도의 속도로 증가한다"
- 상수 배를 무시하고 **최고차항**만 남긴다.
- 예: 3n² + 5n + 100 = O(n²)

#### Big-Ω (하한, Lower Bound)

> **정의:** f(n) = Ω(g(n)) ⟺ ∃ c > 0, n₀ > 0 such that ∀ n ≥ n₀: f(n) ≥ c · g(n)

- "f(n)은 **최소** g(n) 정도의 속도로 증가한다"
- 예: 3n² + 5n = Ω(n²), 동시에 Ω(n)도 성립

#### Big-Θ (동일 차수, Tight Bound)

> **정의:** f(n) = Θ(g(n)) ⟺ f(n) = O(g(n)) **이고** f(n) = Ω(g(n))

- "f(n)은 **정확히** g(n)과 같은 차수로 증가한다"
- 예: 3n² + 5n = Θ(n²)

#### 세 표기법 비교표

| 표기법 | 의미 | 비유 |
|--------|------|------|
| O(g(n)) | f(n) ≤ c·g(n) | ≤ (이하) |
| Ω(g(n)) | f(n) ≥ c·g(n) | ≥ (이상) |
| Θ(g(n)) | c₁·g(n) ≤ f(n) ≤ c₂·g(n) | = (동일 차수) |

---

### 2.2 주요 복잡도 클래스

n = 1,000,000 일 때 연산 횟수 비교:

| 복잡도 | 이름 | n=10⁶ 일 때 | 대표 예시 |
|--------|------|-------------|-----------|
| O(1) | 상수 | 1 | 배열 인덱스 접근 |
| O(log n) | 로그 | ~20 | 이진 탐색 |
| O(n) | 선형 | 10⁶ | 선형 탐색 |
| O(n log n) | 선형 로그 | ~2×10⁷ | 병합 정렬 |
| O(n²) | 이차 | 10¹² | 버블 정렬 |
| O(2ⁿ) | 지수 | 10³⁰¹⁰³⁰ | 부분집합 열거 |
| O(n!) | 팩토리얼 | 천문학적 | 순열 열거 |

> **실무 감각:** n ≤ 10⁶이면 O(n log n)까지 1초 내 가능. n ≤ 20이면 O(2ⁿ)도 가능.

```
성장률 그래프 (개념적):

연산수
  ↑     n!  /
  |        / 2ⁿ
  |       /
  |      /  n²
  |     / ___--- n log n
  |    /--        n
  |  /     ___--- log n
  | / ___--       1
  +------------------→ n
```

---

### 2.3 복잡도 분석 기법

#### (1) 반복문 분석

**규칙:**
- 단일 루프 O(n): 루프 변수가 1씩 증가하며 n번 반복
- 중첩 루프: 각 루프의 반복 횟수를 **곱한다**
- 루프 변수가 2배씩 증가/감소: O(log n)

```python
# O(n) - 단순 반복
for i in range(n):
    process(i)

# O(n²) - 이중 중첩
for i in range(n):
    for j in range(n):
        process(i, j)

# O(n log n) - 외부 O(n) × 내부 O(log n)
for i in range(n):
    j = 1
    while j < n:
        process(i, j)
        j *= 2
```

#### (2) 재귀 분석 — 마스터 정리 (Master Theorem)

형태: **T(n) = aT(n/b) + O(nᵈ)**

- `a`: 재귀 호출 횟수
- `b`: 문제 분할 비율
- `d`: 분할/병합 비용의 차수

**판정:**

| 조건 | 결과 |
|------|------|
| d > log_b(a) | T(n) = O(nᵈ) |
| d = log_b(a) | T(n) = O(nᵈ log n) |
| d < log_b(a) | T(n) = O(n^(log_b(a))) |

#### (3) 다중 변수 분석

입력이 여러 개일 때 각각을 별도 변수로 표현한다.

```python
# O(n * m) — n과 m은 독립 변수
def search_matrix(matrix, target):
    for row in matrix:       # n행
        for val in row:      # m열
            if val == target:
                return True
    return False
```

---

### 2.4 공간 복잡도

#### 보조 공간 (Auxiliary Space)

입력을 제외하고 알고리즘이 **추가로** 사용하는 메모리.

```python
# 공간 O(1) — 보조 공간 상수
def find_max(arr):
    m = arr[0]
    for x in arr:
        if x > m:
            m = x
    return m

# 공간 O(n) — 새 배열 생성
def reverse_copy(arr):
    return arr[::-1]
```

#### 재귀 호출 스택

재귀 깊이 = 호출 스택에 쌓이는 프레임 수 → 공간 복잡도에 포함.

```python
# 공간 O(n) — 재귀 깊이 n
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# 공간 O(log n) — 재귀 깊이 log n
def binary_search(arr, target, lo, hi):
    if lo > hi:
        return -1
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search(arr, target, mid + 1, hi)
    else:
        return binary_search(arr, target, lo, mid - 1)
```

---

### 2.5 상각 분석 (Amortized Analysis)

개별 연산의 최악 비용이 아닌, **n번 연산의 총 비용을 n으로 나눈 평균 비용**을 구한다.
확률적 평균이 아니라 **최악의 경우에도 보장되는** 연산당 비용이다.

#### 방법 1: Aggregate Method (총합법)

> n번 연산의 **총 비용 T(n)**을 구한 뒤, 상각 비용 = T(n) / n

#### 방법 2: Accounting Method (회계법)

> 각 연산에 **상각 비용(amortized cost)**을 부과한다.
> 실제 비용보다 많이 부과하면 **크레딧(credit)**이 쌓이고, 비싼 연산 시 크레딧을 소비한다.
> **불변식:** 크레딧 잔액은 항상 ≥ 0

#### 방법 3: Potential Method (퍼텐셜법)

> 자료구조의 상태에 **퍼텐셜 함수 Φ**를 정의한다.
>
> 상각 비용 ĉᵢ = cᵢ + Φ(Dᵢ) - Φ(Dᵢ₋₁)
>
> - cᵢ: i번째 연산의 실제 비용
> - Dᵢ: i번째 연산 후 자료구조 상태
> - 조건: Φ(D₀) = 0, Φ(Dᵢ) ≥ 0 (∀ i)

세 방법 모두 동일한 결과를 주지만, 문제에 따라 적용 편의성이 다르다.

---

### 2.6 최선/평균/최악 vs Big-O의 관계 — 흔한 오해 정리

#### ❌ 오해: "Big-O = 최악 케이스"

이것은 **틀렸다.** Big-O는 함수의 **상한**을 나타내는 수학적 표기법이지, 특정 케이스를 의미하지 않는다.

#### ✅ 올바른 이해

| 개념 | 의미 | 차원 |
|------|------|------|
| 최선/평균/최악 | **입력**에 따른 케이스 분류 | 입력의 종류 |
| Big-O / Ω / Θ | **함수 성장률**의 상한/하한/동일차수 | 수학적 바운드 |

- 최악 케이스의 시간 복잡도가 O(n²)이다 → 올바른 표현
- 최선 케이스의 시간 복잡도가 O(n)이다 → 올바른 표현
- "Big-O는 항상 최악을 의미한다" → **틀린 표현**

#### 예시: 퀵소트

| 케이스 | 시간 복잡도 |
|--------|------------|
| 최선 | Θ(n log n) |
| 평균 | Θ(n log n) |
| 최악 | Θ(n²) |

"퀵소트는 O(n²)이다"는 맞지만, "퀵소트는 Θ(n²)이다"는 **최악 케이스에서만** 맞다.

---

## 3. 예시

### 3.1 코드 보고 복잡도 판단 연습

#### 연습 1

```python
def example1(n):
    count = 0
    i = 1
    while i < n:
        count += 1
        i *= 2
    return count
```

> **답: O(log n)** — `i`가 매 반복마다 2배 → log₂n번 반복

#### 연습 2

```python
def example2(n):
    count = 0
    for i in range(n):
        j = i
        while j > 0:
            count += 1
            j //= 2
    return count
```

> **답: O(n log n)** — 외부 루프 n번, 내부 루프는 각 i에 대해 O(log i). 총합 = Σ log(i) for i=1..n = O(n log n)

#### 연습 3

```python
def example3(n):
    count = 0
    for i in range(n):
        for j in range(i, n):
            count += 1
    return count
```

> **답: O(n²)** — 반복 횟수 = n + (n-1) + ... + 1 = n(n+1)/2 = O(n²)

#### 연습 4

```python
def example4(n):
    count = 0
    i = n
    while i > 0:
        for j in range(i):
            count += 1
        i //= 2
    return count
```

> **답: O(n)** — 내부 루프 총 반복: n + n/2 + n/4 + ... + 1 = 2n - 1 = O(n). 등비급수의 합.

#### 연습 5

```python
def example5(n):
    if n <= 1:
        return 1
    return example5(n - 1) + example5(n - 1)
```

> **답: 시간 O(2ⁿ), 공간 O(n)** — 호출 트리가 완전 이진 트리(노드 2ⁿ-1개). 공간은 재귀 깊이 n.

---

### 3.2 마스터 정리 적용 예시

#### 예시 1: 병합 정렬

```
T(n) = 2T(n/2) + O(n)
a = 2, b = 2, d = 1
log_b(a) = log₂2 = 1 = d
→ Case 2: T(n) = O(n log n)
```

#### 예시 2: 이진 탐색

```
T(n) = 1·T(n/2) + O(1)
a = 1, b = 2, d = 0
log_b(a) = log₂1 = 0 = d
→ Case 2: T(n) = O(log n)
```

#### 예시 3: 카라츠바 곱셈

```
T(n) = 3T(n/2) + O(n)
a = 3, b = 2, d = 1
log_b(a) = log₂3 ≈ 1.585 > d = 1
→ Case 3: T(n) = O(n^(log₂3)) ≈ O(n^1.585)
```

---

### 3.3 동적 배열 상각 분석 — 세 가지 방법 모두 적용

배경: 동적 배열은 용량이 가득 차면 **2배 크기**의 새 배열을 할당하고 기존 원소를 복사한다.

```python
class DynamicArray:
    def __init__(self):
        self.capacity = 1
        self.size = 0
        self.data = [None]

    def append(self, val):
        if self.size == self.capacity:
            self._resize(2 * self.capacity)
        self.data[self.size] = val
        self.size += 1

    def _resize(self, new_cap):
        new_data = [None] * new_cap
        for i in range(self.size):
            new_data[i] = self.data[i]
        self.data = new_data
        self.capacity = new_cap
```

#### 방법 1: Aggregate Method

n번의 append 총 비용을 계산한다.

- 대부분의 append: 비용 1 (단순 삽입)
- 리사이즈가 발생하는 append: 비용 = 현재 크기 (복사) + 1 (삽입)
- 리사이즈는 크기가 1, 2, 4, 8, ..., 2^k 일 때 발생 (2^k ≤ n)

```
총 비용 = n (모든 삽입) + (1 + 2 + 4 + ... + 2^⌊log₂n⌋)
        = n + (2^(⌊log₂n⌋+1) - 1)
        ≤ n + 2n
        = 3n
```

> **상각 비용 = 3n / n = 3 = O(1)**

#### 방법 2: Accounting Method

각 append에 **상각 비용 3**을 부과한다.

- 실제 비용 1 (삽입 자체)
- 크레딧 2를 저축:
  - 1은 자기 자신이 나중에 복사될 때를 위해
  - 1은 이전에 이미 있던 원소 하나의 복사 비용을 위해

리사이즈 시: 크기 k → 2k로 확장. k개 원소를 복사해야 한다.
- 마지막 k/2개의 원소가 각각 크레딧 2를 가지고 있음
- 총 크레딧 = k/2 × 2 = k ≥ 복사 비용 k ✓

> **크레딧 잔액은 항상 ≥ 0 → 상각 비용 O(1) 증명 완료**

#### 방법 3: Potential Method

퍼텐셜 함수: **Φ(D) = 2 × size - capacity**

검증:
- 초기: Φ(D₀) = 2(0) - 1 = -1 → 조건 완화를 위해 Φ(D) = max(0, 2·size - capacity) 사용
- 또는 더 간단히: **Φ(D) = 2·size - capacity** (초기 capacity=1, size=0이면 Φ=-1이므로, 첫 삽입 후 Φ=1로 양수)

**Case A: 리사이즈 없는 append (size < capacity)**

```
cᵢ = 1 (삽입만)
Φ(Dᵢ) - Φ(Dᵢ₋₁) = (2(s+1) - cap) - (2s - cap) = 2
ĉᵢ = 1 + 2 = 3
```

**Case B: 리사이즈 있는 append (size = capacity = k)**

```
cᵢ = k + 1 (k개 복사 + 1개 삽입)
새 capacity = 2k, 새 size = k + 1
Φ(Dᵢ) - Φ(Dᵢ₋₁) = (2(k+1) - 2k) - (2k - k) = 2 - k
ĉᵢ = (k + 1) + (2 - k) = 3
```

> **모든 경우 상각 비용 ĉᵢ = 3 = O(1) ✓**

---

### 3.4 HashMap 평균 vs 최악 분석

#### 평균 케이스: O(1)

- 좋은 해시 함수 가정 → 키가 버킷에 **균등 분포**
- 적재율(load factor) α = n/m (n: 원소 수, m: 버킷 수)
- α를 상수로 유지하면 (예: α ≤ 0.75에서 리사이즈) 체이닝 평균 탐색 길이 = O(1 + α) = O(1)

#### 최악 케이스: O(n)

- 모든 키가 같은 버킷에 해시 → 하나의 연결 리스트에 n개 원소
- 탐색/삽입/삭제 모두 O(n)

```python
# 최악 케이스를 유발하는 예시 (의도적으로 같은 해시)
class BadHash:
    def __init__(self, val):
        self.val = val
    def __hash__(self):
        return 0  # 모든 객체가 같은 해시값
```

#### 리사이즈의 상각 분석

HashMap도 동적 배열과 유사하게, 적재율 초과 시 버킷 배열을 2배로 확장하고 모든 원소를 재해시한다.
→ 동적 배열과 동일한 논리로 **삽입의 상각 비용 = O(1)**

---

## 4. CS 활용

### 4.1 알고리즘 선택 기준

복잡도만으로 알고리즘을 선택하면 안 된다. 고려 사항:

| 기준 | 설명 |
|------|------|
| 입력 크기 n | n ≤ 50이면 O(n²)과 O(n log n) 차이 미미 |
| 상수 인자 | O(n)이라도 상수가 크면 O(n log n)보다 느릴 수 있음 |
| 캐시 친화성 | 배열 순회(O(n))가 연결 리스트 순회(O(n))보다 실제로 빠름 |
| 공간 제약 | 공간 O(1)이 필요하면 병합 정렬 대신 힙 정렬 |
| 입력 특성 | 거의 정렬된 데이터 → 삽입 정렬 O(n) |

### 4.2 면접에서의 복잡도 분석

면접에서 기대하는 것:

1. **코드 작성 후 즉시** 시간/공간 복잡도를 말할 수 있어야 한다
2. "더 나은 복잡도가 가능한가?"라는 후속 질문에 대비
3. 트레이드오프 설명: "시간 O(n)으로 줄이려면 공간 O(n)이 필요합니다"

```
면접관: "이 풀이의 복잡도는?"
좋은 답변: "시간 O(n log n), 공간 O(n)입니다.
           정렬에 O(n log n), 순회에 O(n)이므로 시간은 O(n log n)이 지배합니다.
           공간은 정렬을 위한 보조 배열 O(n)입니다."
```

### 4.3 실무에서 Big-O와 실제 성능의 괴리

Big-O는 **이론적 도구**다. 실무에서는 다음이 성능을 좌우한다:

| 이론 | 현실 |
|------|------|
| O(1) 해시 테이블 접근 | 캐시 미스 시 메모리 레이턴시 ~100ns |
| O(n) 배열 순회 | CPU 캐시 라인 프리페치로 매우 빠름 |
| O(n log n) 정렬 | Timsort는 실제 데이터에서 거의 O(n) |
| O(log n) B-Tree 탐색 | 디스크 I/O 한 번 = 수백만 CPU 연산 |

**교훈:**
- Big-O로 **알고리즘 설계**를 하고
- 프로파일링으로 **실제 병목**을 찾는다
- "측정하지 않은 최적화는 추측이다" — 항상 벤치마크

---

## 5. 면접 질문 & 답변

### Q1. "O(n)과 O(2n)의 차이는 무엇인가?"

**A:** Big-O 표기법에서 **상수 배는 무시**하므로 O(n) = O(2n)이다. 둘은 동일한 복잡도 클래스다.

수학적으로: f(n) = 2n이면, c = 2, n₀ = 1로 놓으면 2n ≤ 2·n (∀ n ≥ 1)이므로 O(n)이다.

단, 실무에서는 상수 인자가 중요할 수 있다. 같은 O(n)이라도 배열을 2번 순회하는 것보다 1번 순회가 빠르다. 면접에서는 "Big-O 관점에서는 동일하지만, 실제 성능에서는 상수 인자 차이가 있다"고 답하면 좋다.

---

### Q2. "재귀 함수의 공간 복잡도를 어떻게 분석하는가?"

**A:** 재귀 함수의 공간 복잡도 = **재귀 깊이 × 프레임당 공간**.

1. **재귀 깊이**: 호출 스택에 동시에 존재하는 최대 프레임 수
2. **프레임당 공간**: 각 호출에서 사용하는 지역 변수 크기

```python
# 공간 O(n) — 깊이 n, 프레임당 O(1)
def sum_recursive(n):
    if n == 0:
        return 0
    return n + sum_recursive(n - 1)

# 공간 O(log n) — 깊이 log n, 프레임당 O(1)
def power(x, n):
    if n == 0:
        return 1
    half = power(x, n // 2)
    return half * half if n % 2 == 0 else half * half * x
```

주의: 트리 재귀(예: 피보나치)에서 동시 깊이는 최대 깊이와 같다. 호출 총 수(O(2ⁿ))와 동시 스택 깊이(O(n))를 혼동하지 말 것.

---

### Q3. "정렬된 배열에서 중복 제거의 최적 복잡도는?"

**A:** 시간 O(n), 공간 O(1) (in-place).

```python
def remove_duplicates(arr):
    if not arr:
        return 0
    write = 1
    for read in range(1, len(arr)):
        if arr[read] != arr[read - 1]:
            arr[write] = arr[read]
            write += 1
    return write  # 고유 원소 개수
```

- 이미 정렬되어 있으므로 중복은 연속으로 나타남
- 투 포인터로 한 번 순회하면 충분 → O(n)
- 추가 배열 없이 원본을 덮어씀 → 공간 O(1)
- 정렬되지 않은 배열이라면: HashSet으로 O(n) 시간, O(n) 공간. 또는 정렬 후 O(n log n) 시간, O(1) 공간.

---

## 6. 핵심 질문 답변: 동적 배열 append의 상각 O(1) 증명

> 동적 배열: 용량(capacity)이 가득 차면 2배 크기로 확장 후 기존 원소를 복사한다.
> 개별 append의 최악 비용은 O(n)이지만, 상각 비용은 O(1)이다.

### 증명 1: Aggregate Method (총합법)

n번의 append를 수행한다고 하자.

- 모든 append는 최소 비용 1 (원소 삽입)
- 리사이즈는 크기가 정확히 2의 거듭제곱일 때 발생: 1, 2, 4, 8, ..., 2^⌊log₂(n-1)⌋

```
T(n) = n + Σ(k=0 to ⌊log₂(n-1)⌋) 2^k
     = n + (2^(⌊log₂(n-1)⌋+1) - 1)
     < n + 2n
     = 3n
```

**상각 비용 = T(n)/n < 3n/n = 3 = O(1)** ∎

---

### 증명 2: Accounting Method (회계법)

각 append에 상각 비용 **ĉ = 3**을 부과한다.

각 append 시 비용 배분:
- **1**: 현재 원소를 삽입하는 실제 비용
- **1**: 현재 원소가 미래에 복사될 때를 위한 크레딧 저축
- **1**: 이전 리사이즈 이후 이미 존재하던 원소 하나의 복사 비용을 위한 크레딧

**불변식 증명:**

리사이즈 직후 상태: capacity = 2k, size = k (k개 원소, k개 빈 슬롯)
- 이 시점에서 크레딧 잔액 = 0 (리사이즈로 모두 소비)

다음 리사이즈까지 k번의 append가 필요:
- 각 append가 크레딧 2를 저축 → 총 크레딧 = 2k
- 다음 리사이즈 비용 = 2k개 원소 복사 = 2k... 가 아니라,
  리사이즈 시점의 size = 2k이므로 복사 비용 = 2k
  
수정: 리사이즈 직후 size=k, capacity=2k. k번 append 후 size=2k=capacity. 리사이즈 비용 = 2k.
저축된 크레딧 = k번 × 2 = 2k ≥ 2k ✓

**크레딧 잔액은 항상 ≥ 0이므로, 상각 비용 3 = O(1)** ∎

---

### 증명 3: Potential Method (퍼텐셜법)

**퍼텐셜 함수:** Φ(D) = 2 · size(D) - capacity(D)

**초기 조건 검증:**
- Φ(D₀) = 2(0) - 1 = -1 (capacity 초기값 1)
- 첫 삽입 후 Φ(D₁) = 2(1) - 2 = 0 (리사이즈 발생, capacity=2)
- 이후 Φ는 항상 ≥ 0 (리사이즈 직후 Φ = 2k - 2k = 0, 이후 삽입마다 +2)

**Case A: 리사이즈 없음 (size < capacity)**

```
실제 비용:  cᵢ = 1
퍼텐셜 변화: ΔΦ = [2(s+1) - cap] - [2s - cap] = 2
상각 비용:  ĉᵢ = cᵢ + ΔΦ = 1 + 2 = 3
```

**Case B: 리사이즈 발생 (size = capacity = k)**

```
실제 비용:  cᵢ = k + 1  (k개 복사 + 1개 삽입)
새 상태:    size = k+1, capacity = 2k
퍼텐셜 변화: ΔΦ = [2(k+1) - 2k] - [2k - k]
                = 2 - k
상각 비용:  ĉᵢ = (k+1) + (2-k) = 3
```

**모든 연산에서 ĉᵢ = 3 = O(1)** ∎

---

### 요약

| 방법 | 핵심 아이디어 | 결과 |
|------|-------------|------|
| Aggregate | n번 총 비용 < 3n | 3n/n = O(1) |
| Accounting | 매번 3 부과, 크레딧 ≥ 0 유지 | ĉ = 3 = O(1) |
| Potential | Φ = 2·size - capacity | ĉᵢ = 3 = O(1) |

세 방법 모두 동적 배열 append의 상각 비용이 **O(1)**임을 증명한다.
비싼 리사이즈 연산(O(n))이 가끔 발생하지만, 그 비용은 이전의 저렴한 연산들에 **분산**되어 연산당 평균 상수 비용만 든다.
