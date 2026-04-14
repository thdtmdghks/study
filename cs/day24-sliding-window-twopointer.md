# Day 24 - 알고리즘: 슬라이딩 윈도우, 투 포인터, 비트마스킹

## 1. 핵심 질문

> **슬라이딩 윈도우를 적용할 수 있는 문제의 특징은 무엇인가?**

이 질문에 대한 답을 마지막 섹션에서 수학적으로 정리한다. 먼저 각 기법의 개념부터 깊이 있게 살펴보자.

---

## 2. 개념 설명

### 2.1 슬라이딩 윈도우 (Sliding Window)

배열이나 문자열에서 **연속된 부분 구간**을 효율적으로 탐색하는 기법이다. 윈도우(구간)를 한 칸씩 밀면서 이전 계산 결과를 재활용하여 중복 연산을 제거한다.

#### 고정 크기 윈도우 (Fixed-size Window)

윈도우 크기 `k`가 미리 정해져 있다. 윈도우를 오른쪽으로 한 칸 이동할 때마다 왼쪽 원소를 빼고 오른쪽 원소를 더한다.

- **적용 조건**: 크기 k인 연속 부분 배열/문자열에 대한 집계(합, 최대, 평균 등)
- **시간복잡도**: O(n) — 각 원소를 최대 한 번씩만 처리

**템플릿:**

```python
def fixed_window(arr, k):
    window_sum = sum(arr[:k])
    result = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        result = max(result, window_sum)
    return result
```

#### 가변 크기 윈도우 (Variable-size Window)

윈도우 크기가 조건에 따라 동적으로 변한다. `left`, `right` 두 포인터로 윈도우 경계를 관리한다.

- **적용 조건**: "조건을 만족하는 최소/최대 길이의 연속 부분 배열" 유형
- **핵심 원리**: `right`를 확장하며 조건을 만족시키고, 조건이 깨지거나 최적화할 여지가 있으면 `left`를 수축

**템플릿:**

```python
def variable_window(arr, condition):
    left = 0
    state = 0  # 윈도우 상태 (합, 카운트 등)
    result = float('inf')  # 또는 0 (최대 길이 문제)
    for right in range(len(arr)):
        state += arr[right]  # 윈도우 확장
        while condition(state):  # 조건 만족 시 수축 시도
            result = min(result, right - left + 1)
            state -= arr[left]
            left += 1
    return result
```

---

### 2.2 투 포인터 (Two Pointers)

두 개의 포인터를 사용하여 탐색 범위를 좁혀가는 기법이다.

#### 같은 방향 (동방향 투 포인터)

두 포인터가 같은 방향으로 이동한다. 슬라이딩 윈도우도 이 범주에 속한다.

- **정렬 전제**: 불필요한 경우가 많음
- **대표 문제**: 중복 제거, 부분 배열 조건 탐색

#### 반대 방향 (양방향 투 포인터)

`left`는 시작점, `right`는 끝점에서 출발하여 서로 다가간다.

- **정렬 전제**: 대부분 **정렬이 필수** (정렬된 상태에서 합의 크기를 판단하여 포인터 이동 방향 결정)
- **대표 문제**: Two Sum (정렬 배열), Three Sum, 물 담기(Container With Most Water)

**시간복잡도 개선 원리**: 브루트포스 O(n²)를 O(n)으로 줄인다. 정렬이 필요하면 O(n log n).

**템플릿 — 양방향:**

```python
def two_pointer_opposite(arr, target):
    arr.sort()
    left, right = 0, len(arr) - 1
    while left < right:
        s = arr[left] + arr[right]
        if s == target:
            return [arr[left], arr[right]]
        elif s < target:
            left += 1
        else:
            right -= 1
    return []
```

---

### 2.3 비트마스킹 (Bitmasking)

정수의 각 비트를 **독립적인 상태 플래그**로 활용하는 기법이다.

#### 기본 비트 연산

| 연산 | 기호 | 설명 | 예시 |
|------|------|------|------|
| AND | `&` | 두 비트 모두 1이면 1 | `0b1010 & 0b1100 = 0b1000` |
| OR | `\|` | 하나라도 1이면 1 | `0b1010 \| 0b1100 = 0b1110` |
| XOR | `^` | 서로 다르면 1 | `0b1010 ^ 0b1100 = 0b0110` |
| NOT | `~` | 비트 반전 | `~0b1010 = ...0101` |
| LEFT SHIFT | `<<` | 비트를 왼쪽으로 이동 (×2) | `1 << 3 = 8` |
| RIGHT SHIFT | `>>` | 비트를 오른쪽으로 이동 (÷2) | `8 >> 2 = 2` |

#### 상태 표현

n개의 원소 각각의 선택/비선택을 하나의 정수로 표현한다. n개 원소의 모든 부분집합 = `0`부터 `2^n - 1`까지의 정수.

```
집합 {a, b, c}에서:
  0b101 = 5 → {a, c} 선택
  0b011 = 3 → {b, c} 선택
```

#### 핵심 비트 트릭

```python
# 1) n & (n - 1): 가장 낮은 1비트를 제거
#    용도: 1의 개수 세기 (Brian Kernighan), 2의 거듭제곱 판별
n & (n - 1)  # 12(1100) → 8(1000)

# 2) n & (-n): 가장 낮은 1비트만 추출 (Lowest Set Bit)
#    용도: 펜윅 트리, 비트 분리
n & (-n)     # 12(1100) → 4(0100)

# 3) i번째 비트 확인/설정/해제
mask |  (1 << i)   # i번째 비트 설정 (SET)
mask &  (1 << i)   # i번째 비트 확인 (CHECK)
mask & ~(1 << i)   # i번째 비트 해제 (CLEAR)
mask ^  (1 << i)   # i번째 비트 토글 (TOGGLE)
```

#### 권한 관리 예시

리눅스 파일 권한과 동일한 원리:

```python
READ    = 0b100  # 4
WRITE   = 0b010  # 2
EXECUTE = 0b001  # 1

user_perm = READ | WRITE        # 0b110 = 6 (rw-)
has_read  = bool(user_perm & READ)   # True
has_exec  = bool(user_perm & EXECUTE) # False
```

---

### 2.4 각 기법의 시간복잡도 개선 원리

| 기법 | 브루트포스 | 최적화 후 | 핵심 원리 |
|------|-----------|----------|----------|
| 고정 슬라이딩 윈도우 | O(n·k) | O(n) | 이전 윈도우 결과 재활용 (증분 갱신) |
| 가변 슬라이딩 윈도우 | O(n²) | O(n) | 각 원소가 left/right에 의해 최대 2번 처리 |
| 투 포인터 (양방향) | O(n²) | O(n) | 정렬 + 합의 대소 비교로 탐색 범위 절반씩 제거 |
| 비트마스킹 부분집합 | O(n·2ⁿ) | O(2ⁿ) | 비트 연산으로 집합 연산을 O(1)에 수행 |

공통 원리: **불필요한 탐색을 구조적으로 제거**한다.

---

## 3. 예시

### 3.1 최대 합 부분배열 — 고정 크기 윈도우

> 크기 k인 연속 부분 배열의 최대 합을 구하라.

```python
def max_sum_subarray(arr, k):
    w = sum(arr[:k])
    res = w
    for i in range(k, len(arr)):
        w += arr[i] - arr[i - k]
        res = max(res, w)
    return res

# 예시: arr = [2, 1, 5, 1, 3, 2], k = 3 → 9 (5+1+3)
```

---

### 3.2 최소 길이 부분배열 — 가변 크기 윈도우

> 합이 target 이상인 연속 부분 배열의 최소 길이를 구하라. (LeetCode 209)

```python
def min_subarray_len(target, nums):
    left = total = 0
    res = float('inf')
    for right in range(len(nums)):
        total += nums[right]
        while total >= target:
            res = min(res, right - left + 1)
            total -= nums[left]
            left += 1
    return res if res != float('inf') else 0

# 예시: target=7, nums=[2,3,1,2,4,3] → 2 (4+3)
```

---

### 3.3 두 수의 합 (Two Sum — 정렬 + 투 포인터)

> 정렬된 배열에서 합이 target인 두 수의 인덱스를 구하라. (LeetCode 167)

```python
def two_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target: return [l + 1, r + 1]
        elif s < target: l += 1
        else: r -= 1
```

---

### 3.4 세 수의 합 (Three Sum)

> 합이 0인 세 수의 조합을 모두 구하라. (LeetCode 15)

```python
def three_sum(nums):
    nums.sort()
    res = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]: continue
        l, r = i + 1, len(nums) - 1
        while l < r:
            s = nums[i] + nums[l] + nums[r]
            if s == 0:
                res.append([nums[i], nums[l], nums[r]])
                while l < r and nums[l] == nums[l + 1]: l += 1
                while l < r and nums[r] == nums[r - 1]: r -= 1
                l += 1; r -= 1
            elif s < 0: l += 1
            else: r -= 1
    return res

# 시간복잡도: O(n²) — 정렬 O(n log n) + 외부 루프 O(n) × 투 포인터 O(n)
```

---

### 3.5 비트마스킹으로 부분집합 열거

> n개 원소의 모든 부분집합을 열거하라.

```python
def subsets(arr):
    n = len(arr)
    result = []
    for mask in range(1 << n):  # 0 ~ 2^n - 1
        subset = [arr[i] for i in range(n) if mask & (1 << i)]
        result.append(subset)
    return result

# subsets([1,2,3]) → [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
```

---

### 3.6 비트 연산으로 2의 거듭제곱 판별

```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0

# 원리: 2의 거듭제곱은 이진수에서 1이 정확히 하나
#   8 = 1000, 8-1 = 0111 → 1000 & 0111 = 0000 ✓
#   6 = 0110, 6-1 = 0101 → 0110 & 0101 = 0100 ✗
```

---

## 4. CS 활용

### 4.1 네트워크 — TCP 슬라이딩 윈도우

TCP는 **흐름 제어(Flow Control)**를 위해 슬라이딩 윈도우 프로토콜을 사용한다.

```
송신자 버퍼:
[전송완료 | ACK 대기 | 전송 가능 | 전송 불가]
           ←── 윈도우 크기 ──→

- 윈도우 크기: 수신자가 광고(advertise)하는 버퍼 여유 공간
- ACK를 받으면 윈도우가 오른쪽으로 슬라이드
- 혼잡 제어(Congestion Control)에서는 cwnd(congestion window)로 가변 윈도우 적용
```

**알고리즘의 슬라이딩 윈도우와의 대응:**
- 고정 윈도우 → 초기 cwnd 또는 수신 윈도우 고정 시
- 가변 윈도우 → Slow Start, Congestion Avoidance 단계에서 cwnd 동적 조절

---

### 4.2 리눅스 파일 권한 — 비트마스킹

```bash
# chmod 754 file.txt
#   소유자: 7 = 111 (rwx)
#   그룹:   5 = 101 (r-x)
#   기타:   4 = 100 (r--)
```

커널 내부에서 권한 검사:

```c
// 간략화된 권한 검사 로직
#define S_IRUSR 0400  // 소유자 읽기
#define S_IWUSR 0200  // 소유자 쓰기
#define S_IXUSR 0100  // 소유자 실행

// 읽기 권한 확인
if (inode->mode & S_IRUSR) {
    // 읽기 허용
}
```

비트마스킹을 사용하는 이유:
- **공간 효율**: 9개 권한을 12비트(특수 권한 포함)로 표현
- **연산 효율**: AND 한 번으로 권한 확인 → O(1)
- **조합 용이**: OR로 권한 부여, AND+NOT으로 권한 제거

---

### 4.3 스트리밍 데이터 처리

실시간 데이터 스트림에서 슬라이딩 윈도우는 핵심 패턴이다.

```
[실시간 활용 사례]

1. 이동 평균 (Moving Average)
   - 최근 k개 데이터의 평균 → 고정 윈도우
   - 주가 분석, 센서 데이터 스무딩

2. Rate Limiting
   - 최근 T초 내 요청 수 카운트 → 시간 기반 가변 윈도우
   - API 게이트웨이, DDoS 방어

3. Apache Kafka / Flink
   - Tumbling Window: 겹치지 않는 고정 크기 윈도우
   - Sliding Window: 겹치는 고정 크기 윈도우
   - Session Window: 활동 기반 가변 크기 윈도우
```

---

## 5. 면접 질문 & 답변

### Q1. 슬라이딩 윈도우와 투 포인터의 차이점은?

**A:** 슬라이딩 윈도우는 투 포인터의 **특수한 형태**이다. 둘 다 두 개의 포인터를 사용하지만 목적과 구조가 다르다.

| 구분 | 슬라이딩 윈도우 | 투 포인터 |
|------|---------------|----------|
| 포인터 방향 | 같은 방향 (→→) | 같은 방향 또는 반대 방향 (→←) |
| 관심 대상 | 두 포인터 **사이의 구간** (윈도우) | 두 포인터가 **가리키는 원소** |
| 정렬 필요 | 불필요 | 양방향일 때 대부분 필요 |
| 대표 문제 | 연속 부분 배열의 합/길이 | Two Sum, 회문 검사, 물 담기 |

핵심: 슬라이딩 윈도우는 "구간의 상태"를 관리하고, 투 포인터는 "두 위치의 관계"를 활용한다.

---

### Q2. 비트마스킹 DP에서 시간복잡도가 O(n²·2ⁿ)이 되는 이유는?

**A:** 대표적인 예가 **외판원 문제(TSP)**이다.

- 상태: `dp[mask][i]` = 방문한 도시 집합이 `mask`이고 현재 도시가 `i`일 때의 최소 비용
- `mask`의 가능한 값: `2^n`개 (n개 도시의 모든 부분집합)
- 각 상태에서 다음 도시 선택: `n`개 후보
- 전체 상태 수: `n × 2^n`, 각 상태에서 전이: `O(n)`

따라서 총 시간복잡도 = O(n² · 2ⁿ). 브루트포스 O(n!)에 비해 n이 20 정도일 때 극적으로 빠르다.

```
n=20일 때:
  n! = 2.4 × 10^18 (불가능)
  n² · 2^n = 400 × 1,048,576 ≈ 4.2 × 10^8 (가능)
```

---

### Q3. 가변 슬라이딩 윈도우의 시간복잡도가 O(n)인 이유를 증명하라.

**A:** **상각 분석(Amortized Analysis)**으로 증명한다.

```
관찰:
- right 포인터: 0에서 n-1까지 총 n번 이동
- left 포인터: 0에서 시작하여 최대 n-1까지 이동 가능
- left는 절대 감소하지 않음 (단조 증가)

따라서:
- right의 총 이동 횟수: n
- left의 총 이동 횟수: ≤ n
- 전체 연산 횟수: ≤ 2n = O(n)
```

각 원소는 `right`에 의해 최대 1번 윈도우에 추가되고, `left`에 의해 최대 1번 윈도우에서 제거된다. 따라서 while 루프가 중첩되어 있어도 전체적으로 O(n)이다. 이것이 **이중 루프인데 O(n)인 이유**이다.

---

## 6. 핵심 질문 답변: 슬라이딩 윈도우 적용 가능 조건

### 수학적 정리

슬라이딩 윈도우가 적용 가능하려면 다음 조건을 만족해야 한다:

#### 조건 1: 연속성 (Contiguity)

탐색 대상이 **연속된 부분 배열/부분 문자열**이어야 한다. 부분 수열(subsequence)에는 적용 불가.

#### 조건 2: 단조성 (Monotonicity)

윈도우를 확장/수축할 때 조건 함수가 **단조적**이어야 한다.

```
함수 f(window)가 윈도우의 "비용"이라 하자.

고정 윈도우: 단조성 불필요 (크기가 고정이므로)

가변 윈도우: 다음 중 하나를 만족해야 함
  - 윈도우 확장 시 f 단조 증가 (또는 비감소)
  - 윈도우 수축 시 f 단조 감소 (또는 비증가)
```

구체적으로, 배열의 원소가 모두 양수일 때 부분 배열의 합은 윈도우 확장 시 단조 증가한다. 이 성질 덕분에:
- `right` 확장 → 합 증가 → 목표 초과 시 `left` 수축이 유효
- `left` 수축 → 합 감소 → 목표 미달 시 `right` 확장이 유효

**반례**: 음수가 포함된 배열에서 "합이 k인 부분 배열"은 단조성이 깨져 슬라이딩 윈도우 적용 불가 → 대신 **Prefix Sum + HashMap** 사용.

#### 조건 3: 증분 갱신 가능성 (Incremental Update)

윈도우 상태를 O(1) 또는 O(log n)에 갱신할 수 있어야 한다.

```
✅ 적용 가능:
  - 합/곱 → O(1) 증분 갱신
  - 최대/최소 → O(log n) (deque 또는 힙 사용)
  - 문자 빈도 → O(1) (해시맵 갱신)

❌ 적용 불가:
  - 중앙값 → 단순 증분 갱신 어려움 (별도 자료구조 필요)
  - 정렬 상태 유지 → O(n) 소요
```

#### 판별 체크리스트

```
문제를 만났을 때:
  1. "연속 부분 배열/문자열"을 다루는가?        → No → 슬라이딩 윈도우 ✗
  2. 윈도우 크기가 고정인가?                    → Yes → 고정 슬라이딩 윈도우
  3. 확장/수축 시 조건의 단조성이 보장되는가?     → No → Prefix Sum 등 대안
  4. 윈도우 상태를 효율적으로 갱신할 수 있는가?   → No → 세그먼트 트리 등 보조 구조 검토
  5. 모두 Yes → 가변 슬라이딩 윈도우 적용 ✓
```

---

> **요약**: 슬라이딩 윈도우는 "연속성 + 단조성 + 증분 갱신"이라는 세 가지 조건이 충족될 때 적용 가능하며, 이 조건들이 O(n²)을 O(n)으로 줄이는 수학적 근거가 된다. 투 포인터는 정렬된 구조에서 탐색 범위를 절반씩 제거하는 원리이고, 비트마스킹은 집합 연산을 비트 단위 O(1) 연산으로 치환하여 상태 공간 탐색을 최적화한다.
