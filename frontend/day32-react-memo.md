# Day 32: React.memo, useMemo, useCallback — 언제 쓰고 언제 안 쓰는가

## 핵심 질문
> 메모이제이션을 남용하면 오히려 성능이 나빠지는 이유는?

---

## 개념 설명

### 1. React.memo

`React.memo`는 고차 컴포넌트(HOC)로, props가 변경되지 않으면 리렌더링을 건너뛴다. 기본적으로 얕은 비교(shallow comparison)를 수행한다.

```tsx
// 기본 사용 — props가 같으면 리렌더링 스킵
const ExpensiveList = React.memo(function ExpensiveList({ items }: { items: string[] }) {
  return (
    <ul>
      {items.map(item => <li key={item}>{item}</li>)}
    </ul>
  );
});

// 커스텀 비교 함수
const UserCard = React.memo(
  function UserCard({ user }: { user: { id: number; name: string; avatar: string } }) {
    return <div>{user.name}</div>;
  },
  (prev, next) => prev.user.id === next.user.id && prev.user.name === next.user.name
);
```

**React.memo가 적합한 상황**:
- 부모가 자주 리렌더링되지만 자식의 props는 거의 변하지 않을 때
- 렌더링 비용이 큰 컴포넌트 (긴 리스트, 차트, 복잡한 계산)
- 동일한 props로 동일한 결과를 반환하는 순수 컴포넌트

### 2. useMemo

비용이 큰 계산 결과를 캐싱하거나, 객체/배열의 참조 안정성을 유지한다.

```tsx
function ProductList({ products, filter }: { products: Product[]; filter: string }) {
  // ✅ 비용 큰 필터링 결과 캐싱
  const filtered = useMemo(
    () => products.filter(p => p.name.includes(filter)),
    [products, filter]
  );

  // ✅ 참조 안정성 — 자식에 전달되는 객체
  const style = useMemo(() => ({ color: 'red', fontSize: 14 }), []);

  return <FilteredList items={filtered} style={style} />;
}
```

### 3. useCallback

함수의 참조 안정성을 유지한다. `React.memo`된 자식에 콜백을 전달할 때 주로 사용한다.

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  // ✅ MemoChild에 전달 → 참조 안정성 필요
  const handleClick = useCallback(() => {
    setCount(c => c + 1);
  }, []);

  return (
    <div>
      <span>{count}</span>
      <MemoChild onClick={handleClick} />
    </div>
  );
}

const MemoChild = React.memo(function Child({ onClick }: { onClick: () => void }) {
  console.log('Child 렌더링');
  return <button onClick={onClick}>증가</button>;
});
```

**핵심**: `useCallback`은 `React.memo`된 자식과 함께 사용해야 의미가 있다. 단독으로는 효과 없음.

### 4. 남용 문제

#### (1) 메모리 비용

```tsx
// ❌ 모든 값을 메모이제이션 — 불필요한 메모리 사용
function Component({ a, b }: { a: number; b: number }) {
  const sum = useMemo(() => a + b, [a, b]); // 단순 덧셈에 useMemo?
  const handleClick = useCallback(() => console.log('click'), []); // memo된 자식 없음
  return <button onClick={handleClick}>{sum}</button>;
}
```

`useMemo`/`useCallback`은 내부적으로:
- 이전 의존성 배열을 메모리에 저장
- 이전 결과값을 메모리에 저장
- 매 렌더마다 의존성 비교 수행

단순한 계산(덧셈, 문자열 연결 등)은 메모이제이션 오버헤드가 계산 자체보다 클 수 있다.

#### (2) 복잡성 증가

```tsx
// ❌ 의존성 관리가 복잡해짐
const value = useMemo(() => {
  return computeValue(a, b, c);
}, [a, b, c]); // 의존성 누락 시 stale 값 버그

const handler = useCallback(() => {
  doSomething(x, y);
}, [x, y]); // 의존성 변경 시 어차피 새 함수 생성
```

#### (3) 조기 최적화

```
"Premature optimization is the root of all evil" — Donald Knuth

측정 없이 최적화하면:
1. 코드 복잡성만 증가
2. 실제 병목이 아닌 곳에 시간 낭비
3. 의존성 배열 관리로 버그 유발 가능
```

### 5. 메모이제이션 판단 기준

```
메모이제이션이 필요한가?

1. React DevTools Profiler로 리렌더링 확인
2. 실제로 느린가? (체감 가능한 지연)
   → No: 메모이제이션 불필요
   → Yes: 원인 파악
3. 원인이 무엇인가?
   - 비용 큰 계산 → useMemo
   - memo된 자식에 전달하는 콜백 → useCallback
   - 자주 리렌더링되는 순수 컴포넌트 → React.memo
   - Context 리렌더링 → Context 분리 (Day 31)
```

### 6. React Compiler

React 19+에서 도입되는 React Compiler(React Forget)는 빌드 타임에 자동으로 메모이제이션을 적용한다.

```tsx
// React Compiler 이전 — 수동 메모이제이션
function TodoList({ todos, filter }: Props) {
  const filtered = useMemo(() => todos.filter(t => t.status === filter), [todos, filter]);
  const handleClick = useCallback((id: number) => { /* ... */ }, []);
  return <MemoList items={filtered} onClick={handleClick} />;
}

// React Compiler 이후 — 그냥 작성하면 컴파일러가 최적화
function TodoList({ todos, filter }: Props) {
  const filtered = todos.filter(t => t.status === filter);
  const handleClick = (id: number) => { /* ... */ };
  return <List items={filtered} onClick={handleClick} />;
}
// → 컴파일러가 자동으로 필요한 곳에 메모이제이션 삽입
```

### 7. React DevTools Profiler

실제 성능 측정 도구:
- **Flamegraph**: 각 컴포넌트의 렌더링 시간 시각화
- **Ranked**: 렌더링 시간 순으로 정렬
- **"Why did this render?"**: 리렌더링 원인 표시 (설정에서 활성화)
- **Highlight updates**: 리렌더링되는 컴포넌트를 시각적으로 표시

---

## 예시

### 메모이제이션 적용 전후 비교

```tsx
// ❌ 최적화 전: 입력할 때마다 ExpensiveChart 리렌더링
function Dashboard() {
  const [search, setSearch] = useState('');
  const [data] = useState(generateLargeData());

  return (
    <div>
      <input value={search} onChange={e => setSearch(e.target.value)} />
      <ExpensiveChart data={data} />
    </div>
  );
}

// ✅ 최적화 후: ExpensiveChart는 data가 변할 때만 리렌더링
const MemoChart = React.memo(ExpensiveChart);

function Dashboard() {
  const [search, setSearch] = useState('');
  const [data] = useState(generateLargeData());

  return (
    <div>
      <input value={search} onChange={e => setSearch(e.target.value)} />
      <MemoChart data={data} />
    </div>
  );
}
```

---

## 실무 활용

1. **측정 먼저**: React DevTools Profiler로 실제 병목을 확인한 후 최적화
2. **구조적 해결 우선**: 메모이제이션 전에 컴포넌트 분리, 상태 하강, children 패턴 시도
3. **React.memo + useCallback 세트**: `useCallback` 단독 사용은 의미 없음. 반드시 `React.memo`된 자식과 함께
4. **useMemo 기준**: "이 계산이 매 렌더마다 실행되면 문제인가?" — 대부분 아니다
5. **React Compiler 대비**: 수동 메모이제이션을 줄이고 순수 컴포넌트 작성에 집중

---

## 면접 질문 & 답변

### Q1. useCallback을 React.memo 없이 사용하면 어떻게 되는가?

**A1.** 사실상 아무 효과가 없다. `useCallback`은 함수의 참조를 안정화할 뿐, 그 자체로 리렌더링을 방지하지 않는다. 자식 컴포넌트가 `React.memo`로 감싸져 있어야 안정된 함수 참조가 props 비교에서 "변경 없음"으로 판단되어 리렌더링을 건너뛸 수 있다. `React.memo` 없이 `useCallback`만 사용하면 매 렌더마다 의존성 비교 비용만 추가되는 셈이다. 예외적으로 `useEffect`의 의존성 배열에 함수를 넣어야 할 때는 `useCallback`이 단독으로 유용하다.

### Q2. React.memo의 얕은 비교(shallow comparison)란 무엇이고 한계는?

**A2.** 얕은 비교는 `Object.is`로 각 prop의 최상위 값만 비교한다. 원시값(string, number, boolean)은 값 자체를 비교하고, 객체/배열/함수는 참조(메모리 주소)를 비교한다. 따라서 `{ a: 1 }`과 `{ a: 1 }`은 내용이 같아도 다른 참조이므로 "변경됨"으로 판단된다. 한계는 중첩 객체의 내부 변경을 감지하지 못하는 것이다. 이를 해결하려면 커스텀 비교 함수를 두 번째 인자로 전달하거나, 부모에서 `useMemo`로 객체 참조를 안정화해야 한다.

### Q3. React Compiler가 도입되면 useMemo/useCallback이 불필요해지는가?

**A3.** 대부분의 경우 그렇다. React Compiler는 컴포넌트를 정적 분석하여 빌드 타임에 자동으로 메모이제이션 코드를 삽입한다. 개발자가 수동으로 `useMemo`, `useCallback`, `React.memo`를 작성할 필요가 줄어든다. 다만 컴파일러가 최적화할 수 없는 패턴(동적 의존성, 부수 효과가 있는 계산 등)에서는 여전히 수동 최적화가 필요할 수 있다. 현재 권장 방향은 순수 컴포넌트를 작성하는 데 집중하고, 컴파일러가 최적화를 담당하게 하는 것이다.

---

## 핵심 질문 답변

> **메모이제이션을 남용하면 오히려 성능이 나빠지는 이유는?**

메모이제이션은 "시간-공간 트레이드오프"다. 계산 결과를 메모리에 저장하여 재계산을 피하는 기법이므로, 남용하면 다음과 같은 비용이 발생한다:

1. **메모리 오버헤드**: `useMemo`와 `useCallback`은 이전 의존성 배열과 결과값을 메모리에 유지한다. 모든 값에 적용하면 가비지 컬렉션 대상이 줄어들어 메모리 사용량이 증가한다.

2. **비교 비용**: 매 렌더마다 의존성 배열의 각 요소를 `Object.is`로 비교한다. 단순한 계산(숫자 덧셈, 짧은 문자열 연결)은 이 비교 비용이 계산 자체보다 클 수 있다.

3. **GC 압박 감소의 역효과**: 메모이제이션된 값은 컴포넌트가 마운트되어 있는 동안 해제되지 않는다. 대량의 메모이제이션은 메모리 풋프린트를 키운다.

4. **코드 복잡성**: 의존성 배열 관리가 필요하고, 누락 시 stale closure 버그가 발생한다. 코드 가독성이 떨어지고 유지보수 비용이 증가한다.

5. **조기 최적화의 함정**: 실제 병목이 아닌 곳을 최적화하면 개발 시간만 낭비된다. React는 이미 충분히 빠르며, 대부분의 리렌더링은 사용자가 체감하지 못한다.

올바른 접근: React DevTools Profiler로 실제 성능 병목을 측정하고, 구조적 해결(컴포넌트 분리, 상태 하강, children 패턴)을 먼저 시도한 후, 그래도 부족할 때만 메모이제이션을 적용한다.
