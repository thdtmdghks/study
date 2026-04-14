# Day 29: React Fiber 아키텍처, 재조정(Reconciliation), Virtual DOM Diffing

## 핵심 질문
> React의 재조정 알고리즘은 어떻게 O(n)을 달성하는가?

---

## 개념 설명

### 1. Virtual DOM 개념

Virtual DOM은 실제 DOM의 경량 JavaScript 객체 표현이다. React는 상태 변경 시 새로운 Virtual DOM 트리를 생성하고, 이전 트리와 비교(diffing)하여 최소한의 실제 DOM 조작만 수행한다.

```tsx
// JSX가 변환되는 Virtual DOM 객체 구조
const vdom = {
  type: 'div',
  props: {
    className: 'container',
    children: [
      { type: 'h1', props: { children: 'Hello' } },
      { type: 'p', props: { children: 'World' } }
    ]
  }
};
```

일반적인 트리 비교 알고리즘은 O(n³)이지만, React는 두 가지 휴리스틱 가정으로 O(n)을 달성한다:
1. 서로 다른 타입의 엘리먼트는 서로 다른 트리를 생성한다
2. `key` prop으로 자식 엘리먼트의 안정적 식별이 가능하다

### 2. Fiber 노드 구조 (child / sibling / return)

Fiber는 React 16에서 도입된 내부 아키텍처로, 각 컴포넌트 인스턴스를 Fiber 노드로 표현한다. 기존 재귀적 스택 기반 렌더링을 **연결 리스트 기반**으로 전환하여 작업 중단/재개가 가능해졌다.

```
Fiber 노드 구조:
{
  type,          // 컴포넌트 타입 (함수, 클래스, 'div' 등)
  key,           // 식별자
  stateNode,     // 실제 DOM 노드 또는 클래스 인스턴스
  child,         // 첫 번째 자식 Fiber
  sibling,       // 다음 형제 Fiber
  return,        // 부모 Fiber
  pendingProps,  // 새로운 props
  memoizedProps, // 이전 props
  memoizedState, // 이전 state
  effectTag,     // 수행할 작업 (Placement, Update, Deletion)
  alternate,     // 이전 트리의 대응 Fiber (더블 버퍼링)
}
```

트리 순회 예시 — CS Day 14(Tree) 연결:

```
        App
       /
     div
    /
   h1 → p → ul
              /
            li → li → li
```

Fiber는 트리를 child/sibling/return 포인터로 연결 리스트화한다. 이는 Day 14에서 학습한 트리 순회(DFS)를 반복문으로 구현할 수 있게 해준다:

```
순회 순서: App → div → h1 → p → ul → li → li → li
(child로 내려가고, sibling으로 이동하고, return으로 올라간다)
```

### 3. Fiber 트리 — 더블 버퍼링

React는 두 개의 Fiber 트리를 유지한다:
- **current 트리**: 현재 화면에 렌더링된 상태
- **workInProgress 트리**: 다음 렌더링을 위해 작업 중인 트리

커밋 완료 시 workInProgress가 current가 된다 (포인터 교체). 이 더블 버퍼링 기법으로 화면 깜빡임 없이 업데이트한다.

### 4. 재조정 알고리즘 — Diffing 규칙 3가지

#### 규칙 1: 타입 비교
```tsx
// 타입이 다르면 → 서브트리 전체 파괴 후 재생성
// Before
<div><Counter /></div>
// After
<span><Counter /></span>
// → div 서브트리 전체 언마운트, span 서브트리 새로 마운트
```

#### 규칙 2: key를 통한 식별
```tsx
// key가 없으면 인덱스 기반 비교 → 비효율적 업데이트
// key가 있으면 동일 key끼리 매칭 → 최소 변경
<ul>
  {items.map(item => (
    <li key={item.id}>{item.name}</li>
  ))}
</ul>
```

#### 규칙 3: 같은 타입의 속성 비교
```tsx
// 같은 타입이면 → 속성만 비교하여 변경된 부분만 업데이트
// Before
<div className="old" title="x" />
// After
<div className="new" title="x" />
// → className만 업데이트, title은 유지
```

### 5. 렌더 단계 (Render Phase / Commit Phase)

| 단계 | 설명 | 중단 가능 |
|------|------|-----------|
| **Render Phase** | Fiber 트리 순회, diffing, effect 목록 생성 | ✅ 가능 |
| **Commit Phase** | 실제 DOM 조작, ref 연결, 생명주기 호출 | ❌ 불가 (동기) |

Render Phase는 순수하게 계산만 수행하므로 부작용이 없고, 중단/재개가 가능하다.

### 6. Concurrent Mode와 Time Slicing

Concurrent Mode는 Render Phase의 작업을 작은 단위(Fiber 노드)로 쪼개어 브라우저의 메인 스레드를 양보할 수 있게 한다.

```
[기존 동기 렌더링]
|====== 긴 렌더링 작업 ======| → 사용자 입력 블로킹

[Concurrent Mode + Time Slicing]
|== 작업 ==|유휴|== 작업 ==|유휴|== 작업 ==|
            ↑ 사용자 입력 처리 가능
```

React 18의 `startTransition`으로 우선순위를 지정할 수 있다:

```tsx
import { startTransition } from 'react';

function handleSearch(input: string) {
  // 긴급: 입력 필드 즉시 업데이트
  setInputValue(input);

  // 비긴급: 검색 결과는 나중에
  startTransition(() => {
    setSearchResults(filterResults(input));
  });
}
```

---

## 예시

### Diffing 과정 시각화

```tsx
// State 변경 전
<ul>
  <li key="a">Apple</li>
  <li key="b">Banana</li>
</ul>

// State 변경 후 (앞에 추가)
<ul>
  <li key="c">Cherry</li>
  <li key="a">Apple</li>
  <li key="b">Banana</li>
</ul>
```

key가 있는 경우:
- `key="a"`, `key="b"` → 기존 노드 재사용 (이동만)
- `key="c"` → 새 노드 생성
- DOM 조작: 1회 삽입

key가 없는 경우 (인덱스 기반):
- index 0: `Apple` → `Cherry` (텍스트 변경)
- index 1: `Banana` → `Apple` (텍스트 변경)
- index 2: 없음 → `Banana` (새로 생성)
- DOM 조작: 3회 변경 — 비효율적

---

## 실무 활용

1. **key 선택**: 배열 인덱스 대신 고유 ID 사용. 정렬/필터 시 인덱스 key는 버그 유발
2. **컴포넌트 타입 안정성**: 렌더 함수 내부에서 컴포넌트를 정의하면 매 렌더마다 새 타입 → 서브트리 전체 재생성
3. **key를 이용한 강제 리셋**: `key` 변경으로 컴포넌트 상태를 의도적으로 초기화

```tsx
// 잘못된 패턴: 렌더 내부 컴포넌트 정의
function Parent() {
  const Child = () => <div>매번 새 타입!</div>; // ❌
  return <Child />;
}

// key를 이용한 상태 리셋
<UserProfile key={userId} userId={userId} />
```

4. **React DevTools Profiler**: Render Phase에서 어떤 컴포넌트가 리렌더링되는지 확인

---

## 면접 질문 & 답변

### Q1. Virtual DOM이 실제 DOM보다 빠른가?

**A1.** Virtual DOM 자체가 실제 DOM보다 빠른 것은 아니다. Virtual DOM의 핵심 가치는 **선언적 프로그래밍 모델을 유지하면서도 충분히 효율적인 DOM 업데이트**를 가능하게 하는 것이다. 직접 DOM을 최적으로 조작하면 더 빠를 수 있지만, 복잡한 UI에서 그런 코드를 유지보수하기는 매우 어렵다. Virtual DOM은 "충분히 빠른" 성능과 개발 생산성 사이의 트레이드오프다.

### Q2. React Fiber가 도입된 이유와 기존 Stack Reconciler의 문제점은?

**A2.** 기존 Stack Reconciler는 재귀적으로 트리를 순회하여 한번 시작하면 중단할 수 없었다. 대규모 트리 업데이트 시 메인 스레드를 장시간 점유하여 사용자 입력이 블로킹되고 프레임 드롭이 발생했다. Fiber는 각 작업 단위를 Fiber 노드로 분리하고 연결 리스트로 순회하여, 작업을 중단/재개/우선순위 지정할 수 있게 했다. 이를 통해 Concurrent Mode, Suspense, Time Slicing 같은 기능이 가능해졌다.

### Q3. key prop에 배열 인덱스를 사용하면 안 되는 구체적 상황은?

**A3.** 리스트가 **재정렬, 필터링, 중간 삽입/삭제**되는 경우 인덱스 key는 문제를 일으킨다. 예를 들어 리스트 맨 앞에 항목을 추가하면, 모든 항목의 인덱스가 밀려 React는 모든 항목이 변경되었다고 판단한다. 또한 각 항목이 내부 상태(input 값 등)를 가지면, 인덱스 key로 인해 상태가 잘못된 항목에 매핑되는 버그가 발생한다. 리스트가 정적이고 재정렬되지 않는 경우에만 인덱스 key가 안전하다.

---

## 핵심 질문 답변

> **React의 재조정 알고리즘은 어떻게 O(n)을 달성하는가?**

일반적인 트리 diff 알고리즘은 O(n³)이지만, React는 두 가지 휴리스틱 가정을 적용하여 O(n)을 달성한다:

1. **다른 타입의 엘리먼트는 다른 트리를 생성한다**: 루트 엘리먼트의 타입이 다르면 하위 트리를 비교하지 않고 전체를 교체한다. 이로써 깊이 우선 탐색 시 불필요한 서브트리 비교를 건너뛴다.

2. **key를 통한 자식 식별**: 같은 레벨의 자식 리스트에서 key를 사용해 이전/이후 노드를 O(1)에 매칭한다 (해시맵 활용). key가 같으면 동일 노드로 간주하고 속성만 비교한다.

이 두 가정 덕분에 React는 트리를 한 번만 순회(O(n))하면서 각 노드에서 상수 시간 비교를 수행한다. 실제로는 대부분의 UI 업데이트에서 트리 구조가 크게 변하지 않으므로, 이 휴리스틱은 실용적으로 매우 효과적이다.
