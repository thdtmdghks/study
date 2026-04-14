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
