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
