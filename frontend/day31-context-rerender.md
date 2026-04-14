# Day 31: React Context API, 상태 끌어올리기, 리렌더링 최적화

## 핵심 질문
> Context를 사용할 때 불필요한 리렌더링을 방지하는 방법은?

---

## 개념 설명

### 1. Context API

Context는 prop drilling 없이 컴포넌트 트리 전체에 데이터를 전달하는 메커니즘이다.

```tsx
// 1. Context 생성
interface ThemeContextType {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

// 2. Provider로 값 제공
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const toggleTheme = useCallback(() => setTheme(prev => prev === 'light' ? 'dark' : 'light'), []);

  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

// 3. useContext로 소비
function ThemedButton() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('ThemeProvider 필요');
  return <button className={ctx.theme}>전환</button>;
}
```

### 2. 상태 끌어올리기 (Lifting State Up)

두 컴포넌트가 동일한 데이터를 공유해야 할 때, 가장 가까운 공통 조상으로 상태를 이동시킨다.

```tsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState('');

  return (
    <div>
      <TemperatureInput scale="celsius" value={celsius} onChange={setCelsius} />
      <TemperatureInput
        scale="fahrenheit"
        value={celsius ? String(+celsius * 9/5 + 32) : ''}
        onChange={v => setCelsius(v ? String((+v - 32) * 5/9) : '')}
      />
    </div>
  );
}

function TemperatureInput({ scale, value, onChange }: {
  scale: string; value: string; onChange: (v: string) => void;
}) {
  return (
    <label>
      {scale}: <input value={value} onChange={e => onChange(e.target.value)} />
    </label>
  );
}
```

### 3. Context 리렌더링 문제

**핵심 문제**: Provider의 `value`가 변경되면 해당 Context를 구독하는 **모든 컨슈머**가 리렌더링된다. `React.memo`로도 막을 수 없다.

```tsx
// ❌ 문제: 매 렌더마다 새 객체 생성 → 모든 컨슈머 리렌더링
function AppProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState({ name: 'Kim' });
  const [theme, setTheme] = useState('light');

  return (
    <AppContext.Provider value={{ user, setUser, theme, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}
// theme만 바뀌어도 user만 사용하는 컴포넌트도 리렌더링됨!
```

### 4. 해결법

#### 해결법 1: Context 분리

관심사별로 Context를 나눈다. 가장 효과적인 방법.

```tsx
const UserContext = createContext<{ user: User; setUser: (u: User) => void } | null>(null);
const ThemeContext = createContext<{ theme: string; setTheme: (t: string) => void } | null>(null);

function AppProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User>({ name: 'Kim' });
  const [theme, setTheme] = useState('light');

  const userValue = useMemo(() => ({ user, setUser }), [user]);
  const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <UserContext.Provider value={userValue}>
      <ThemeContext.Provider value={themeValue}>
        {children}
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}
```

#### 해결법 2: 메모이제이션 (useMemo로 value 안정화)

```tsx
function Provider({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);

  // ✅ count가 변할 때만 새 객체 생성
  const value = useMemo(() => ({ count, setCount }), [count]);

  return <CountContext.Provider value={value}>{children}</CountContext.Provider>;
}
```

#### 해결법 3: children 패턴 (상태와 무관한 자식 분리)

```tsx
// ❌ Counter 상태 변경 시 HeavyComponent도 리렌더링
function App() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <HeavyComponent />
    </div>
  );
}

// ✅ children은 부모(Wrapper)에서 생성되므로 Counter 리렌더링과 무관
function Counter({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      {children}
    </div>
  );
}

function App() {
  return (
    <Counter>
      <HeavyComponent /> {/* Counter 리렌더링 시 영향 없음 */}
    </Counter>
  );
}
```

### 5. 리렌더링 최적화 원칙

| 원칙 | 설명 |
|------|------|
| 상태는 가능한 낮은 곳에 | 상태를 사용하는 컴포넌트에 가깝게 배치 |
| Context는 자주 변하지 않는 값에 | 테마, 로케일, 인증 정보 등 |
| 자주 변하는 상태는 Context 대신 | 상태 관리 라이브러리(Zustand 등) 또는 구독 패턴 사용 |
| children 패턴 활용 | 상태 변경과 무관한 서브트리를 children으로 분리 |
| 측정 후 최적화 | React DevTools Profiler로 실제 병목 확인 후 최적화 |

---

## 예시

### Context 분리 전후 리렌더링 비교

```
[분리 전 — 단일 Context]
AppContext value 변경 (theme만 변경)
  → UserProfile 리렌더링 ❌ (user만 사용하는데도)
  → ThemeToggle 리렌더링 ✅
  → Settings 리렌더링 ❌

[분리 후 — UserContext + ThemeContext]
ThemeContext value 변경
  → UserProfile 리렌더링 안 함 ✅ (UserContext만 구독)
  → ThemeToggle 리렌더링 ✅
  → Settings 리렌더링 안 함 ✅ (UserContext만 구독)
```

---

## 실무 활용

1. **Context 설계 기준**: "이 값이 변경될 때 어떤 컴포넌트가 리렌더링되어야 하는가?"를 기준으로 Context를 분리
2. **커스텀 훅으로 Context 캡슐화**: `useTheme()`, `useAuth()` 등으로 감싸서 null 체크와 에러 처리를 중앙화

```tsx
function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('ThemeProvider 내부에서 사용해야 합니다');
  return ctx;
}
```

3. **상태 끌어올리기 vs Context vs 외부 상태 관리 선택 기준**:
   - 2~3단계 prop 전달 → 그냥 props
   - 깊은 prop drilling + 저빈도 변경 → Context
   - 고빈도 변경 + 여러 컴포넌트 구독 → Zustand, Jotai 등

---

## 면접 질문 & 답변

### Q1. Context API와 Redux/Zustand 같은 상태 관리 라이브러리의 차이는?

**A1.** Context API는 의존성 주입(DI) 메커니즘이지 상태 관리 도구가 아니다. Context 자체는 상태를 관리하지 않고, `useState`/`useReducer`와 결합하여 상태를 전달할 뿐이다. 핵심 차이는 리렌더링 최적화에 있다. Context는 value가 변경되면 모든 컨슈머가 리렌더링되지만, Zustand 같은 라이브러리는 셀렉터를 통해 구독한 슬라이스가 변경될 때만 리렌더링된다. 따라서 자주 변경되는 전역 상태에는 외부 라이브러리가 적합하다.

### Q2. 상태 끌어올리기의 한계는 무엇이고 어떻게 극복하는가?

**A2.** 상태를 공통 조상으로 올리면 해당 조상과 그 하위 트리 전체가 리렌더링 대상이 된다. 트리가 깊어지면 prop drilling이 발생하고, 중간 컴포넌트들이 불필요하게 props를 전달해야 한다. 극복 방법으로는 Context로 prop drilling을 해소하거나, 상태를 컴포넌트 트리 외부(Zustand, Jotai)로 이동시키거나, 컴포넌트 합성(children 패턴)으로 리렌더링 범위를 제한할 수 있다.

### Q3. Provider value에 객체를 직접 전달하면 안 되는 이유는?

**A3.** `<Provider value={{ count, name }}>`처럼 인라인 객체를 전달하면, Provider의 부모가 리렌더링될 때마다 새 객체 참조가 생성된다. Context는 `Object.is`로 이전/현재 value를 비교하므로, 내용이 같아도 참조가 다르면 모든 컨슈머가 리렌더링된다. `useMemo`로 value를 메모이제이션하여 실제 데이터가 변경될 때만 새 참조를 생성해야 한다.

---

## 핵심 질문 답변

> **Context를 사용할 때 불필요한 리렌더링을 방지하는 방법은?**

Context의 리렌더링 문제는 Provider의 value가 변경되면 해당 Context를 `useContext`로 구독하는 모든 컴포넌트가 리렌더링되는 것이다. 이를 방지하는 방법:

1. **Context 분리**: 변경 빈도와 관심사에 따라 Context를 나눈다. `UserContext`와 `ThemeContext`를 분리하면 theme 변경 시 user 컨슈머는 리렌더링되지 않는다. 가장 근본적이고 효과적인 해결책이다.

2. **value 메모이제이션**: `useMemo`로 Provider의 value를 감싸서 실제 데이터가 변경될 때만 새 참조를 생성한다. 부모 리렌더링으로 인한 불필요한 value 변경을 방지한다.

3. **children 패턴**: 상태 변경과 무관한 서브트리를 `children`으로 전달하여 리렌더링 범위를 제한한다. children은 부모 스코프에서 생성되므로 Provider 내부 상태 변경에 영향받지 않는다.

4. **컨슈머 레벨 메모이제이션**: Context 값에서 필요한 부분만 추출하고, 해당 값을 `useMemo`로 파생하여 자식에게 전달한다. 단, `useContext` 자체의 리렌더링은 막을 수 없으므로 근본적 해결은 아니다.

5. **자주 변하는 값은 Context 대신 외부 상태 관리**: 초당 여러 번 변하는 값(마우스 위치, 애니메이션 등)은 Context 대신 `useSyncExternalStore`나 Zustand 같은 구독 기반 솔루션을 사용한다.
