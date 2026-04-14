# Day 26: React useRef, useReducer, Custom Hooks 설계

## 핵심 질문
> **Custom Hook을 설계할 때 지켜야 할 원칙은?**

1. **`use` 접두사** 필수 — React가 Hook 규칙을 검증할 수 있게 한다.
2. **하나의 관심사**만 담당 — 단일 책임 원칙을 따른다.
3. **상태와 로직만 공유**, UI는 포함하지 않는다.
4. 내부에서 다른 Hook을 자유롭게 호출할 수 있으며, **반환값은 사용처에 맞게** 설계한다 (값, 배열, 객체 등).
5. 컴포넌트에서 **반복되는 상태+이펙트 패턴**이 보이면 추출을 고려한다.

---

## 1. useRef

### 1-1. DOM 접근

```jsx
function TextInput() {
  const inputRef = useRef(null);

  const handleClick = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>포커스</button>
    </>
  );
}
```

### 1-2. 값 저장 (리렌더링 없이)

useRef는 `.current` 프로퍼티에 값을 저장하며, **값이 변경되어도 리렌더링을 트리거하지 않는다.** 렌더링 사이에 값을 유지해야 하지만 화면에 반영할 필요가 없을 때 사용한다.

```jsx
function StopWatch() {
  const [time, setTime] = useState(0);
  const intervalRef = useRef(null);

  const start = () => {
    intervalRef.current = setInterval(() => {
      setTime(prev => prev + 1);
    }, 1000);
  };

  const stop = () => {
    clearInterval(intervalRef.current);
  };

  return (
    <>
      <div>{time}초</div>
      <button onClick={start}>시작</button>
      <button onClick={stop}>정지</button>
    </>
  );
}
```

### 1-3. useState vs useRef 비교

| 특성 | useState | useRef |
|------|----------|--------|
| 값 변경 시 리렌더링 | ✅ 발생 | ❌ 발생 안 함 |
| 렌더링 사이 값 유지 | ✅ | ✅ |
| 주 용도 | 화면에 표시할 데이터 | DOM 접근, 타이머 ID, 이전 값 저장 |

---

## 2. useReducer

### 2-1. 기본 패턴

복잡한 상태 로직을 컴포넌트 외부의 **순수 함수(reducer)** 로 분리한다.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset':     return { count: 0 };
    default: throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <>
      <span>{state.count}</span>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>초기화</button>
    </>
  );
}
```

### 2-2. 실전 예시: Todo 리스트

```jsx
function todoReducer(todos, action) {
  switch (action.type) {
    case 'add':
      return [...todos, { id: Date.now(), text: action.text, done: false }];
    case 'toggle':
      return todos.map(t =>
        t.id === action.id ? { ...t, done: !t.done } : t
      );
    case 'delete':
      return todos.filter(t => t.id !== action.id);
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function TodoApp() {
  const [todos, dispatch] = useReducer(todoReducer, []);
  const [text, setText] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    dispatch({ type: 'add', text });
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={e => setText(e.target.value)} />
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <span
              onClick={() => dispatch({ type: 'toggle', id: todo.id })}
              style={{ textDecoration: todo.done ? 'line-through' : 'none' }}
            >
              {todo.text}
            </span>
            <button onClick={() => dispatch({ type: 'delete', id: todo.id })}>삭제</button>
          </li>
        ))}
      </ul>
    </form>
  );
}
```

### 2-3. useState vs useReducer 선택 기준

| 기준 | useState | useReducer |
|------|----------|------------|
| 상태가 단순 (숫자, 문자열, boolean) | ✅ | 과도함 |
| 상태 전환 로직이 복잡 | 핸들러가 비대해짐 | ✅ reducer로 분리 |
| 여러 상태가 서로 의존 | 동기화 어려움 | ✅ 하나의 action으로 처리 |
| 테스트 용이성 | 컴포넌트 단위 | ✅ reducer는 순수 함수라 단독 테스트 가능 |

---

## 3. Custom Hooks

### 3-1. 추출 기준

- 두 개 이상의 컴포넌트에서 **동일한 상태+이펙트 조합**이 반복될 때
- 컴포넌트의 로직이 복잡해져 **관심사 분리**가 필요할 때
- 로직을 **독립적으로 테스트**하고 싶을 때

### 3-2. 네이밍 규칙

- 반드시 `use`로 시작 (React가 Hook 규칙 위반을 감지하는 기준)
- 동사 또는 명사를 조합: `useToggle`, `useFetch`, `useLocalStorage`

### 3-3. 실전 예시

#### useToggle

```jsx
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(prev => !prev), []);
  return [value, toggle];
}

// 사용
function Modal() {
  const [isOpen, toggleOpen] = useToggle();
  return (
    <>
      <button onClick={toggleOpen}>열기/닫기</button>
      {isOpen && <div>모달 내용</div>}
    </>
  );
}
```

#### useDebounce

```jsx
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// 사용
function Search() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) fetchResults(debouncedQuery);
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

#### useFetch

```jsx
function useFetch(url) {
  const [state, setState] = useState({ data: null, loading: true, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ data: null, loading: true, error: null });

    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(data => setState({ data, loading: false, error: null }))
      .catch(err => {
        if (err.name !== 'AbortError') {
          setState({ data: null, loading: false, error: err });
        }
      });

    return () => controller.abort();
  }, [url]);

  return state;
}

// 사용
function UserList() {
  const { data, loading, error } = useFetch('/api/users');

  if (loading) return <div>로딩중...</div>;
  if (error) return <div>에러: {error.message}</div>;
  return <ul>{data.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

#### useLocalStorage

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored !== null ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// 사용
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      현재: {theme}
    </button>
  );
}
```

---

## 체크리스트

- [ ] useRef가 리렌더링을 트리거하지 않는 이유를 설명할 수 있는가?
- [ ] useRef로 DOM에 접근하는 패턴과 값을 저장하는 패턴을 구분하는가?
- [ ] useReducer의 reducer 함수가 순수 함수여야 하는 이유를 아는가?
- [ ] useState와 useReducer의 선택 기준을 설명할 수 있는가?
- [ ] Custom Hook의 네이밍 규칙과 추출 기준을 알고 있는가?
- [ ] useDebounce, useFetch 등의 구현 원리를 이해하는가?

---

## 면접 질문 & 답변

### Q1. useRef와 useState의 차이점은 무엇이고, 각각 언제 사용하나요?

핵심 차이는 **값 변경 시 리렌더링 발생 여부**입니다. `useState`는 값이 변경되면 컴포넌트가 리렌더링되지만, `useRef`는 `.current` 값을 변경해도 리렌더링이 발생하지 않습니다. 둘 다 렌더링 사이에 값을 유지합니다. `useState`는 화면에 표시해야 하는 데이터(카운터, 입력값, 로딩 상태 등)에 사용하고, `useRef`는 화면에 반영할 필요 없는 값(타이머 ID, 이전 값 저장, DOM 요소 접근)에 사용합니다. 예를 들어 `setInterval`의 ID를 저장할 때 `useState`를 쓰면 불필요한 리렌더링이 발생하므로 `useRef`가 적합합니다.

### Q2. useReducer는 언제 useState 대신 사용하나요?

세 가지 상황에서 `useReducer`가 적합합니다. (1) **상태 전환 로직이 복잡할 때**: 여러 action 타입에 따라 상태가 다르게 변하는 경우, reducer 함수로 로직을 컴포넌트 외부에 분리하면 가독성이 좋아집니다. (2) **여러 상태가 서로 의존할 때**: 하나의 action으로 여러 상태를 동시에 업데이트해야 하는 경우, `useState`를 여러 개 쓰면 동기화가 어렵지만 `useReducer`는 하나의 dispatch로 처리합니다. (3) **테스트가 중요할 때**: reducer는 순수 함수이므로 컴포넌트와 독립적으로 단위 테스트할 수 있습니다. 반면 단순한 boolean, 숫자, 문자열 상태에는 `useState`가 더 간결합니다.

### Q3. Custom Hook을 만들 때 주의할 점은 무엇인가요?

첫째, 반드시 **`use` 접두사**로 시작해야 합니다. React가 Hook 규칙(조건문/반복문 안에서 호출 금지 등) 위반을 감지하는 기준이기 때문입니다. 둘째, **하나의 관심사만 담당**해야 합니다. `useFetch`가 데이터 fetching과 폼 검증을 동시에 처리하면 안 됩니다. 셋째, **UI를 포함하지 않고 상태와 로직만 공유**합니다. JSX를 반환하면 그것은 컴포넌트이지 Hook이 아닙니다. 넷째, 반환값은 사용처에 맞게 설계합니다. 값이 하나면 직접 반환, 순서가 중요하면 배열(`[value, setValue]`), 여러 값이면 객체(`{ data, loading, error }`)를 반환합니다.

---

## 핵심 질문에 대한 답변

> **Custom Hook 설계 원칙**

Custom Hook은 컴포넌트에서 반복되는 상태 로직을 재사용 가능한 함수로 추출한 것입니다. 잘 설계된 Custom Hook은 코드 중복을 줄이고, 관심사를 분리하며, 테스트를 용이하게 합니다.

**1. `use` 접두사 필수**: React는 `use`로 시작하는 함수를 Hook으로 인식하여 Hook 규칙(최상위에서만 호출, 조건문/반복문 안에서 호출 금지)을 린트 도구가 검증할 수 있게 합니다. `useToggle`, `useFetch`, `useLocalStorage`처럼 동사나 명사를 조합하여 역할이 명확한 이름을 짓습니다.

**2. 단일 책임 원칙**: 하나의 Custom Hook은 하나의 관심사만 담당합니다. `useFetch`는 데이터 fetching만, `useDebounce`는 디바운싱만 처리합니다. 여러 관심사를 합치면 재사용성이 떨어지고 테스트가 어려워집니다. 필요하다면 여러 Custom Hook을 조합하여 사용합니다.

**3. 상태와 로직만 공유, UI는 포함하지 않음**: Custom Hook은 `useState`, `useEffect`, `useRef` 등을 조합한 로직을 캡슐화하고, 상태 값과 핸들러를 반환합니다. JSX를 반환하면 그것은 컴포넌트이므로 Hook과 구분해야 합니다.

**4. 반환값 설계**: 사용처의 편의를 고려합니다. `useToggle`처럼 값과 토글 함수 두 개만 반환하면 배열 `[value, toggle]`이 적합하고(구조 분해 시 이름 변경 용이), `useFetch`처럼 여러 값을 반환하면 객체 `{ data, loading, error }`가 적합합니다(필요한 값만 선택적으로 사용 가능).

**5. 추출 시점 판단**: 두 개 이상의 컴포넌트에서 동일한 `useState` + `useEffect` 조합이 반복될 때, 또는 하나의 컴포넌트가 너무 복잡해져 관심사 분리가 필요할 때 추출합니다. 처음부터 Custom Hook을 만들기보다, 반복 패턴이 보일 때 리팩토링하는 것이 실용적입니다.

**6. 내부 Hook 자유 호출**: Custom Hook 내부에서 `useState`, `useEffect`, `useRef`는 물론 다른 Custom Hook도 자유롭게 호출할 수 있습니다. 이를 통해 작은 Hook을 조합하여 복잡한 로직을 구성하는 **합성(composition)** 패턴이 가능합니다.