# Day 34: React 19 — use hook, Actions, useOptimistic, useFormStatus

## 핵심 질문
> React 19의 Actions가 기존 폼 처리 방식을 어떻게 개선하는가?

**답변:** 기존에는 `onSubmit` 핸들러에서 수동으로 pending/error/success 상태를 관리해야 했지만, Actions는 `<form action={fn}>`으로 비동기 함수를 직접 연결하여 pending 상태 자동 관리, 낙관적 업데이트(`useOptimistic`), 폼 상태 접근(`useFormStatus`)을 선언적으로 처리한다.

---

## 1. use Hook

### 1-1. Promise 읽기

`use`는 렌더링 중 Promise를 읽을 수 있는 새로운 hook이다. Suspense와 함께 동작한다.

```tsx
import { use, Suspense } from 'react';

function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise); // Promise가 resolve될 때까지 suspend
  return <div>{user.name}</div>;
}

function App() {
  const userPromise = fetchUser(1); // 컴포넌트 외부에서 시작

  return (
    <Suspense fallback={<div>로딩 중...</div>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
}
```

### 1-2. Context 읽기

`use`는 `useContext`를 대체할 수 있으며, **조건문 안에서도 호출 가능**하다.

```tsx
import { use } from 'react';
import { ThemeContext } from './ThemeContext';

function Button({ show }: { show: boolean }) {
  if (show) {
    const theme = use(ThemeContext); // 조건부 호출 가능!
    return <button className={theme}>클릭</button>;
  }
  return null;
}
```

### 1-3. use vs useContext 비교

| 항목 | `useContext` | `use` |
|------|-------------|-------|
| 조건부 호출 | ❌ 불가 | ✅ 가능 |
| Promise 지원 | ❌ | ✅ |
| 반복문 내 호출 | ❌ 불가 | ✅ 가능 |

---

## 2. Actions

### 2-1. 기존 방식 vs Actions

```tsx
// ❌ 기존: 수동 상태 관리
function OldForm() {
  const [isPending, setIsPending] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsPending(true);
    setError(null);
    try {
      const formData = new FormData(e.target as HTMLFormElement);
      await submitData(formData);
    } catch (err) {
      setError('제출 실패');
    } finally {
      setIsPending(false);
    }
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

```tsx
// ✅ React 19: Actions
function NewForm() {
  async function createPost(formData: FormData) {
    'use server'; // 서버 액션 (Next.js 등)
    const title = formData.get('title');
    await savePost({ title });
  }

  return (
    <form action={createPost}>
      <input name="title" />
      <SubmitButton />
    </form>
  );
}
```

### 2-2. 클라이언트 액션

서버 액션 없이 클라이언트에서도 사용 가능하다.

```tsx
function TodoForm() {
  async function addTodo(formData: FormData) {
    const title = formData.get('title') as string;
    await fetch('/api/todos', {
      method: 'POST',
      body: JSON.stringify({ title }),
    });
  }

  return (
    <form action={addTodo}>
      <input name="title" required />
      <SubmitButton />
    </form>
  );
}
```

---

## 3. useOptimistic

낙관적 업데이트: 서버 응답을 기다리지 않고 **UI를 먼저 업데이트**한 뒤, 실패 시 롤백하는 패턴.

```tsx
import { useOptimistic } from 'react';

function TodoList({ todos }: { todos: Todo[] }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state, newTodo: string) => [
      ...state,
      { id: crypto.randomUUID(), title: newTodo, pending: true },
    ]
  );

  async function addTodo(formData: FormData) {
    const title = formData.get('title') as string;
    addOptimisticTodo(title); // 즉시 UI 반영
    await fetch('/api/todos', {
      method: 'POST',
      body: JSON.stringify({ title }),
    });
  }

  return (
    <div>
      <form action={addTodo}>
        <input name="title" />
        <button type="submit">추가</button>
      </form>
      <ul>
        {optimisticTodos.map((todo) => (
          <li key={todo.id} style={{ opacity: todo.pending ? 0.5 : 1 }}>
            {todo.title}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

**동작 흐름:**
1. 폼 제출 → `addOptimisticTodo`로 UI 즉시 업데이트 (pending 표시)
2. 서버 요청 완료 → 실제 데이터로 교체 (pending 해제)
3. 실패 시 → 자동으로 이전 상태로 롤백

---

## 4. useFormStatus

폼 내부 컴포넌트에서 **부모 `<form>`의 제출 상태**에 접근한다.

```tsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending, data, method, action } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? '제출 중...' : '제출'}
    </button>
  );
}
```

**주의:** `useFormStatus`는 반드시 `<form>` 내부의 자식 컴포넌트에서 호출해야 한다. 같은 컴포넌트의 `<form>`에서는 동작하지 않는다.

```tsx
// ❌ 동작 안 함
function Form() {
  const { pending } = useFormStatus(); // 이 form의 상태를 읽지 못함
  return <form action={action}><button disabled={pending}>제출</button></form>;
}

// ✅ 올바른 사용
function Form() {
  return (
    <form action={action}>
      <SubmitButton /> {/* 별도 컴포넌트에서 호출 */}
    </form>
  );
}
```

### useFormStatus 반환값

| 속성 | 타입 | 설명 |
|------|------|------|
| `pending` | `boolean` | 폼 제출 진행 중 여부 |
| `data` | `FormData \| null` | 제출된 폼 데이터 |
| `method` | `string` | HTTP 메서드 (get/post) |
| `action` | `function \| string` | 폼의 action 속성 참조 |

---

## 5. useActionState

`useActionState`는 액션의 결과 상태를 관리한다 (이전 이름: `useFormState`).

```tsx
import { useActionState } from 'react';

function LoginForm() {
  const [state, formAction, isPending] = useActionState(
    async (prevState: { error: string | null }, formData: FormData) => {
      try {
        await login(formData.get('email'), formData.get('password'));
        return { error: null };
      } catch {
        return { error: '로그인 실패' };
      }
    },
    { error: null } // 초기 상태
  );

  return (
    <form action={formAction}>
      <input name="email" type="email" />
      <input name="password" type="password" />
      {state.error && <p style={{ color: 'red' }}>{state.error}</p>}
      <button disabled={isPending}>
        {isPending ? '로그인 중...' : '로그인'}
      </button>
    </form>
  );
}
```

**useActionState 시그니처:**
```
const [state, action, isPending] = useActionState(fn, initialState);
```
- `fn`: `(prevState, formData) => newState` 형태의 액션 함수
- `initialState`: 초기 상태값
- 반환: `[현재 상태, 래핑된 액션, 진행 중 여부]`

---

## 6. React 19 마이그레이션 고려사항

### 6-1. 주요 변경점

| 항목 | React 18 | React 19 |
|------|----------|----------|
| ref 전달 | `forwardRef` 필요 | props로 직접 전달 |
| Context 사용 | `<Context.Provider>` | `<Context>` 직접 사용 |
| 정리 함수 | `useEffect` return | ref 콜백에서도 정리 함수 반환 가능 |
| 메타데이터 | react-helmet 등 | `<title>`, `<meta>` 컴포넌트 내 직접 사용 |

### 6-2. forwardRef 제거

```tsx
// React 18
const Input = forwardRef<HTMLInputElement, Props>((props, ref) => (
  <input ref={ref} {...props} />
));

// React 19
function Input({ ref, ...props }: Props & { ref?: React.Ref<HTMLInputElement> }) {
  return <input ref={ref} {...props} />;
}
```

### 6-3. 문서 메타데이터

```tsx
// React 19: 컴포넌트 내에서 직접 메타데이터 관리
function BlogPost({ post }: { post: Post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="description" content={post.summary} />
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

---

## 체크리스트

- [ ] `use` hook이 `useContext`와 다른 점을 설명할 수 있다
- [ ] Actions가 기존 폼 처리를 어떻게 개선하는지 비교할 수 있다
- [ ] `useOptimistic`의 낙관적 업데이트 흐름을 설명할 수 있다
- [ ] `useFormStatus`의 사용 조건(자식 컴포넌트)을 알고 있다
- [ ] `useActionState`로 폼 상태를 관리할 수 있다
- [ ] React 19 마이그레이션 시 주요 변경점을 파악하고 있다

---

## 면접 질문 & 답변

### Q1. use hook이 기존 useContext와 다른 점은 무엇인가요?

**A.** `use`는 두 가지 핵심 차이가 있습니다. 첫째, **조건문과 반복문 안에서 호출 가능**합니다. 기존 useContext는 Hook 규칙에 따라 컴포넌트 최상위에서만 호출해야 했지만, use는 이 제약이 없습니다. 둘째, **Promise를 읽을 수 있습니다**. use에 Promise를 전달하면 Suspense와 연동되어 resolve될 때까지 컴포넌트가 suspend됩니다. 이를 통해 비동기 데이터를 동기적 코드처럼 읽을 수 있습니다.

### Q2. useOptimistic의 낙관적 업데이트 흐름과 롤백 메커니즘을 설명해주세요.

**A.** `useOptimistic(currentState, updateFn)`은 현재 상태와 업데이트 함수를 받아 낙관적 상태와 디스패치 함수를 반환합니다. 폼 제출 시 디스패치를 호출하면 UI가 즉시 업데이트되고(pending 표시), 서버 요청이 완료되면 실제 데이터로 교체됩니다. **롤백은 자동**으로 처리됩니다 — Action이 완료(성공 또는 실패)되면 낙관적 상태가 제거되고 원래의 currentState로 돌아갑니다. 성공 시에는 서버에서 받은 새 데이터가 currentState를 갱신하므로 자연스럽게 반영됩니다.

### Q3. React 18에서 19로 마이그레이션할 때 주의할 주요 변경점은?

**A.** 가장 큰 변경점은 네 가지입니다. (1) **forwardRef 제거** — ref를 일반 props로 직접 전달합니다. (2) **Context.Provider 불필요** — `<Context>` 자체를 Provider로 사용합니다. (3) **ref 콜백 정리 함수** — ref 콜백에서 정리 함수를 반환할 수 있어 useEffect 없이 ref 정리가 가능합니다. (4) **문서 메타데이터** — `<title>`, `<meta>` 등을 컴포넌트 내에서 직접 렌더링할 수 있어 react-helmet 같은 라이브러리가 불필요해집니다. 마이그레이션 시 기존 forwardRef 사용처와 Context.Provider 패턴을 점진적으로 교체하는 것이 권장됩니다.

---

## 핵심 질문에 대한 답변

### React 19 Actions가 기존 폼 처리를 개선하는 방법

기존 React에서 폼을 처리하려면 `onSubmit` 핸들러 안에서 `e.preventDefault()`, pending 상태 관리(`useState`), 에러 처리(`try/catch`), 성공 후 리셋 등을 모두 수동으로 구현해야 했습니다. 이는 반복적인 보일러플레이트를 만들고, 상태 관리 실수(pending 해제 누락 등)의 여지가 있었습니다.

**Actions의 개선점:**

**1. 선언적 폼 연결** — `<form action={asyncFn}>`으로 비동기 함수를 직접 연결합니다. `e.preventDefault()`가 불필요하고, FormData가 자동으로 함수 인자로 전달됩니다.

**2. 자동 pending 상태 관리** — `useFormStatus`를 통해 폼 내부 어디서든 제출 진행 상태에 접근할 수 있습니다. 별도의 `isPending` state를 만들 필요가 없습니다.

**3. 내장 낙관적 업데이트** — `useOptimistic`으로 서버 응답 전에 UI를 먼저 반영하고, 실패 시 자동 롤백됩니다. 기존에는 이를 위해 이전 상태 스냅샷 저장, 수동 롤백 로직 등 복잡한 코드가 필요했습니다.

**4. 액션 결과 상태 관리** — `useActionState`가 이전 상태와 FormData를 받아 새 상태를 반환하는 리듀서 패턴을 제공합니다. 폼 유효성 검사 에러, 서버 응답 메시지 등을 깔끔하게 관리할 수 있습니다.

**5. 서버 액션 통합** — `'use server'` 지시어와 결합하면 클라이언트 폼에서 서버 함수를 직접 호출할 수 있어, API 엔드포인트를 별도로 만들지 않아도 됩니다(Next.js 등 프레임워크 환경).

결과적으로 Actions는 폼 처리의 **보일러플레이트를 제거**하고, pending/error/optimistic 상태를 **프레임워크 레벨에서 관리**하여 개발자가 비즈니스 로직에만 집중할 수 있게 합니다.
