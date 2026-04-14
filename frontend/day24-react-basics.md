# Day 24: React — JSX, 컴포넌트, Props, 단방향 데이터 흐름

## 핵심 질문
> **React의 단방향 데이터 흐름이 양방향 바인딩 대비 가지는 장점은?**

---

## 1. JSX

### 1-1. 변환 원리

JSX는 JavaScript 확장 문법으로, 빌드 시 `React.createElement()` 호출로 변환된다.

```jsx
// JSX
const element = <h1 className="title">Hello</h1>;

// 변환 결과 (React 17+ 자동 런타임)
import { jsx as _jsx } from "react/jsx-runtime";
const element = _jsx("h1", { className: "title", children: "Hello" });

// 레거시 변환
const element = React.createElement("h1", { className: "title" }, "Hello");
```

`React.createElement`는 다음과 같은 객체(React Element)를 반환한다:

```js
{
  type: "h1",
  props: { className: "title", children: "Hello" },
  key: null,
  ref: null
}
```

### 1-2. 표현식

JSX 안에서 `{}`로 JavaScript 표현식을 삽입한다.

```jsx
const name = "Kiro";
const element = <p>안녕, {name}! 결과: {1 + 2}</p>;
```

### 1-3. 조건부 렌더링

```jsx
// 삼항 연산자
function Status({ isOnline }) {
  return <span>{isOnline ? "🟢 온라인" : "⚫ 오프라인"}</span>;
}

// 논리 AND (falsy 주의: 0은 렌더링됨)
function Notification({ count }) {
  return <div>{count > 0 && <span>{count}개의 알림</span>}</div>;
}
```

### 1-4. 리스트 렌더링과 key

```jsx
function TodoList({ items }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.text}</li>
      ))}
    </ul>
  );
}
```

**key가 중요한 이유:**
- React는 key로 리스트 항목의 **동일성**을 판단한다
- key가 없거나 index를 사용하면, 항목 순서 변경 시 불필요한 리렌더링과 상태 버그 발생
- **고유하고 안정적인 값**(DB id 등)을 key로 사용해야 한다

```jsx
// ❌ index를 key로 사용 — 순서 변경 시 버그
items.map((item, index) => <li key={index}>{item}</li>);

// ✅ 고유 id를 key로 사용
items.map((item) => <li key={item.id}>{item.text}</li>);
```

---

## 2. 컴포넌트

### 2-1. 함수 컴포넌트

```tsx
function Greeting({ name }: { name: string }) {
  return <p>안녕, {name}!</p>;
}

// 화살표 함수도 가능
const Greeting = ({ name }: { name: string }) => <p>안녕, {name}!</p>;
```

### 2-2. 컴포넌트 분리 기준

| 기준 | 설명 |
|------|------|
| **단일 책임** | 하나의 컴포넌트는 하나의 역할만 담당 |
| **재사용성** | 2번 이상 사용되면 분리 고려 |
| **복잡도** | 100줄 이상이면 분리 고려 |
| **데이터 경계** | 서로 다른 데이터를 다루면 분리 |

```tsx
// ❌ 하나의 컴포넌트에 모든 것
function UserPage() {
  return (
    <div>
      <img src={user.avatar} />
      <h1>{user.name}</h1>
      <ul>{user.posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>
    </div>
  );
}

// ✅ 역할별 분리
function UserPage() {
  return (
    <div>
      <UserProfile user={user} />
      <PostList posts={user.posts} />
    </div>
  );
}
```

---

## 3. Props

### 3-1. 전달

```tsx
// 부모
<UserCard name="Kiro" age={25} isAdmin />

// 자식
function UserCard({ name, age, isAdmin }) {
  return <p>{name}, {age}세 {isAdmin && "(관리자)"}</p>;
}
```

### 3-2. 기본값

```tsx
function Button({ variant = "primary", size = "md" }) {
  return <button className={`btn-${variant} btn-${size}`}>Click</button>;
}
```

### 3-3. children

```tsx
function Card({ children, title }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div>{children}</div>
    </div>
  );
}

// 사용
<Card title="공지">
  <p>내용이 여기에 들어갑니다.</p>
</Card>
```

### 3-4. TypeScript로 Props 타입 정의

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
}

function Button({ label, onClick, variant = "primary", disabled = false }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled} className={variant}>
      {label}
    </button>
  );
}
```

`children`을 포함하는 경우:

```tsx
interface LayoutProps {
  children: React.ReactNode;
  sidebar?: React.ReactNode;
}

function Layout({ children, sidebar }: LayoutProps) {
  return (
    <div className="layout">
      {sidebar && <aside>{sidebar}</aside>}
      <main>{children}</main>
    </div>
  );
}
```

---

## 4. 단방향 데이터 흐름

### 4-1. 원칙

React에서 데이터는 **부모 → 자식** 방향으로만 흐른다.

```
[부모 컴포넌트]
    │ props
    ▼
[자식 컴포넌트]
    │ props
    ▼
[손자 컴포넌트]
```

- 자식은 props를 **읽기 전용**으로 받는다
- 자식이 부모의 상태를 변경하려면, 부모가 **콜백 함수를 props로 전달**해야 한다

```tsx
function Parent() {
  const [count, setCount] = useState(0);
  return <Child count={count} onIncrement={() => setCount(c => c + 1)} />;
}

function Child({ count, onIncrement }: { count: number; onIncrement: () => void }) {
  return (
    <div>
      <p>{count}</p>
      <button onClick={onIncrement}>+1</button>
    </div>
  );
}
```

### 4-2. 양방향 바인딩 대비 장점

| 관점 | 단방향 (React) | 양방향 (Angular 등) |
|------|---------------|-------------------|
| 데이터 추적 | 데이터 출처가 명확 → 디버깅 용이 | 어디서 변경됐는지 추적 어려움 |
| 예측 가능성 | 상태 변경 → 리렌더링 흐름이 단순 | 연쇄 업데이트로 예측 어려움 |
| 성능 | 변경 감지가 명시적 | 양방향 감시 오버헤드 |
| 복잡도 | 앱이 커져도 데이터 흐름 파악 가능 | 바인딩이 많아지면 복잡도 급증 |

### 4-3. 상태 끌어올리기 (Lifting State Up) 미리보기

형제 컴포넌트 간 데이터 공유가 필요하면, 공통 부모로 상태를 끌어올린다.

```tsx
function Parent() {
  const [text, setText] = useState("");
  return (
    <div>
      <Input value={text} onChange={setText} />
      <Preview text={text} />
    </div>
  );
}

function Input({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input value={value} onChange={(e) => onChange(e.target.value)} />;
}

function Preview({ text }: { text: string }) {
  return <p>미리보기: {text}</p>;
}
```

```
         [Parent] ← 상태 소유
        /         \
  [Input]       [Preview]
  (onChange)    (text 표시)
```

> 💡 상태 끌어올리기가 깊어지면 **Context API**나 **상태 관리 라이브러리**를 고려한다 (이후 학습 예정).

---

## 핵심 정리

| 개념 | 요약 |
|------|------|
| JSX | `React.createElement`로 변환되는 문법적 설탕 |
| key | 리스트 항목의 동일성 판단, 고유 id 사용 필수 |
| 함수 컴포넌트 | props를 받아 JSX를 반환하는 함수 |
| Props | 부모→자식 읽기 전용 데이터, TS로 타입 안전성 확보 |
| 단방향 데이터 흐름 | 데이터 추적 용이, 예측 가능, 디버깅 편리 |
| 상태 끌어올리기 | 형제 간 공유 필요 시 공통 부모로 상태 이동 |

---

## 실습 과제

1. `TodoList` 컴포넌트를 만들고, 항목 추가/삭제를 단방향 데이터 흐름으로 구현하기
2. TypeScript로 Props 타입을 정의한 재사용 가능한 `Button` 컴포넌트 만들기
3. 상태 끌어올리기를 활용해 검색 입력 + 필터링된 리스트를 구현하기
