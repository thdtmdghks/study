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

---

## 면접 질문 & 답변

### Q1. JSX는 무엇이고, 브라우저에서 어떻게 실행되나요?

JSX는 JavaScript의 확장 문법으로, HTML과 유사한 구문으로 UI를 선언적으로 작성할 수 있게 합니다. 브라우저는 JSX를 직접 이해하지 못하므로, 빌드 시 Babel 등의 트랜스파일러가 `React.createElement()` 호출(React 17+에서는 `jsx-runtime`)로 변환합니다. 이 호출은 `{ type, props, key, ref }` 형태의 **React Element 객체**를 반환하며, React는 이 객체 트리를 기반으로 Virtual DOM을 구성하고 실제 DOM을 업데이트합니다. JSX 안에서 `{}`를 사용해 JavaScript 표현식을 삽입할 수 있고, `className`, `htmlFor` 등 HTML 속성명 대신 camelCase 속성명을 사용합니다.

### Q2. React에서 리스트 렌더링 시 key prop이 왜 중요한가요?

React는 리스트를 리렌더링할 때 **key를 기준으로 각 항목의 동일성을 판단**합니다. key가 없으면 React는 순서(index)로 비교하는데, 항목이 추가·삭제·재정렬되면 잘못된 DOM 노드를 재사용하여 상태 버그와 불필요한 리렌더링이 발생합니다. 예를 들어 입력 필드가 있는 리스트에서 index를 key로 사용하면, 첫 번째 항목을 삭제했을 때 두 번째 항목의 입력값이 첫 번째 위치에 남는 버그가 생깁니다. 따라서 DB의 id처럼 **고유하고 안정적인 값**을 key로 사용해야 합니다. index를 key로 사용해도 되는 경우는 리스트가 정적이고 재정렬되지 않을 때뿐입니다.

### Q3. 컴포넌트를 분리하는 기준은 무엇인가요?

네 가지 기준을 적용합니다. (1) **단일 책임 원칙**: 하나의 컴포넌트가 여러 역할을 담당하면 분리합니다. 예를 들어 사용자 프로필과 게시글 목록을 하나의 컴포넌트에서 렌더링하고 있다면 `UserProfile`과 `PostList`로 분리합니다. (2) **재사용성**: 동일한 UI 패턴이 2번 이상 반복되면 공통 컴포넌트로 추출합니다. (3) **복잡도**: 컴포넌트가 100줄 이상이거나 상태와 이펙트가 많아지면 분리를 고려합니다. (4) **데이터 경계**: 서로 다른 데이터 소스를 다루는 부분은 별도 컴포넌트로 분리하여 관심사를 명확히 합니다.

---

## 핵심 질문에 대한 답변

> **단방향 데이터 흐름의 장점**

React의 단방향 데이터 흐름은 데이터가 항상 **부모 → 자식** 방향으로만 흐르는 아키텍처입니다. 자식 컴포넌트는 props를 읽기 전용으로 받으며, 부모의 상태를 변경하려면 부모가 전달한 콜백 함수를 호출해야 합니다.

**데이터 추적 용이성**: 모든 상태에는 명확한 소유자(부모 컴포넌트)가 있고, 데이터가 한 방향으로만 흐르기 때문에 "이 데이터가 어디서 왔는지, 누가 변경했는지"를 쉽게 추적할 수 있습니다. 양방향 바인딩에서는 뷰와 모델이 서로를 업데이트하므로 변경의 출처를 파악하기 어렵습니다.

**예측 가능성**: 상태가 변경되면 해당 컴포넌트와 하위 컴포넌트만 리렌더링됩니다. 이 흐름이 단순하고 일관적이어서 앱의 동작을 예측하기 쉽습니다. 양방향 바인딩에서는 하나의 변경이 연쇄적인 업데이트를 유발할 수 있어 예측이 어렵습니다.

**디버깅 편의성**: React DevTools에서 컴포넌트 트리를 따라 내려가면서 각 컴포넌트가 어떤 props를 받고 어떤 상태를 가지는지 확인할 수 있습니다. 데이터 흐름이 단방향이므로 버그의 원인을 상위 컴포넌트에서 하위로 추적하면 됩니다.

**확장성**: 앱이 커져도 데이터 흐름 패턴이 동일하게 유지됩니다. 형제 컴포넌트 간 데이터 공유가 필요하면 공통 부모로 상태를 끌어올리고(Lifting State Up), 이것이 깊어지면 Context API나 상태 관리 라이브러리를 도입합니다. 양방향 바인딩에서는 바인딩 수가 늘어날수록 복잡도가 기하급수적으로 증가합니다.

**성능 최적화**: 변경 감지가 명시적(`setState` 호출)이므로 React가 정확히 어떤 부분을 리렌더링해야 하는지 알 수 있습니다. 양방향 바인딩 프레임워크에서는 모든 바인딩을 감시(watch)해야 하므로 오버헤드가 발생합니다.