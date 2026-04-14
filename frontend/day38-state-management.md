# Day 38: 외부 상태 관리 — Zustand, Jotai

## 핵심 질문

> **Zustand와 Jotai의 멘탈 모델 차이는?**

- **Zustand**: 하나의 **스토어(store)** 에 상태를 모아두고, 셀렉터로 필요한 부분만 구독하는 **하향식(top-down)** 모델
- **Jotai**: 독립적인 **아톰(atom)** 단위로 상태를 정의하고, 필요한 아톰만 조합하는 **상향식(bottom-up)** 모델

---

## 1. Zustand

### 1.1 핵심 개념 — 스토어 기반

Zustand는 **하나의 객체(스토어)** 에 관련 상태와 액션을 함께 정의한다.

```typescript
import { create } from 'zustand';

interface CounterStore {
  count: number;
  increment: () => void;
  decrement: () => void;
}

const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
  decrement: () => set((s) => ({ count: s.count - 1 })),
}));
```

**특징:**
- `create`로 스토어 생성 → 반환값이 곧 훅
- `set`은 **얕은 병합(shallow merge)** 이 기본
- React 외부에서도 `useCounterStore.getState()`로 접근 가능

### 1.2 셀렉터 (Selector)

셀렉터를 사용하면 **필요한 상태만 구독**하여 불필요한 리렌더링을 방지한다.

```tsx
// ❌ 스토어 전체 구독 — count 외 상태 변경에도 리렌더링
const { count } = useCounterStore();

// ✅ 셀렉터로 count만 구독
const count = useCounterStore((s) => s.count);
```

여러 값을 선택할 때는 `useShallow`를 사용한다:

```tsx
import { useShallow } from 'zustand/react/shallow';

const { count, increment } = useCounterStore(
  useShallow((s) => ({ count: s.count, increment: s.increment }))
);
```

### 1.3 미들웨어 (Middleware)

```typescript
import { create } from 'zustand';
import { persist, devtools } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

const useTodoStore = create(
  devtools(
    persist(
      immer((set) => ({
        todos: [],
        addTodo: (text) =>
          set((s) => { s.todos.push({ id: Date.now(), text, done: false }); }),
        toggleTodo: (id) =>
          set((s) => {
            const todo = s.todos.find((t) => t.id === id);
            if (todo) todo.done = !todo.done;
          }),
      })),
      { name: 'todo-storage' }
    )
  )
);
```

| 미들웨어 | 역할 |
|----------|------|
| `persist` | localStorage/sessionStorage에 상태 영속화 |
| `devtools` | Redux DevTools 연동 |
| `immer` | 불변성 없이 직접 수정하는 문법 허용 |
| `subscribeWithSelector` | 특정 상태 변경 시 콜백 실행 |

### 1.4 DevTools

```typescript
// devtools 미들웨어 적용 시 액션 이름 지정 가능
increment: () => set((s) => ({ count: s.count + 1 }), false, 'increment'),
```

Redux DevTools에서 상태 변화 히스토리를 추적할 수 있다.

### 1.5 스토어 분리 패턴

관심사별로 스토어를 분리하는 것이 권장된다.

```typescript
// stores/useAuthStore.ts
export const useAuthStore = create((set) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
}));

// stores/useUIStore.ts
export const useUIStore = create((set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
}));
```

---

## 2. Jotai

### 2.1 핵심 개념 — 아토믹 모델

Jotai는 **아톰(atom)** 이라는 최소 단위로 상태를 정의한다.

```typescript
import { atom, useAtom } from 'jotai';

const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

**특징:**
- 아톰은 **설정(config) 객체**일 뿐, 값을 직접 보유하지 않음
- 실제 값은 **Provider 내부의 store**에 저장됨
- 아톰을 구독하는 컴포넌트만 리렌더링 → **자동 최적화**

### 2.2 파생 아톰 (Derived Atom)

다른 아톰으로부터 값을 계산하는 읽기 전용 아톰.

```typescript
const todosAtom = atom([
  { id: 1, text: '공부', done: false },
  { id: 2, text: '운동', done: true },
]);

// 읽기 전용 파생 아톰
const completedCountAtom = atom((get) =>
  get(todosAtom).filter((t) => t.done).length
);

// 읽기+쓰기 파생 아톰
const toggleTodoAtom = atom(
  null,
  (get, set, id: number) => {
    set(todosAtom, get(todosAtom).map((t) =>
      t.id === id ? { ...t, done: !t.done } : t
    ));
  }
);
```

파생 아톰의 의존성은 **자동 추적**된다. `get(someAtom)`을 호출하면 해당 아톰이 변경될 때 파생 아톰도 재계산된다.

### 2.3 비동기 아톰 (Async Atom)

```typescript
const userAtom = atom(async () => {
  const res = await fetch('/api/user');
  return res.json();
});

function UserProfile() {
  const [user] = useAtom(userAtom);
  return <div>{user.name}</div>;
}

// Suspense와 함께 사용
<Suspense fallback={<Loading />}>
  <UserProfile />
</Suspense>
```

> 단, 서버 데이터 관리에는 TanStack Query가 더 적합하다. 비동기 아톰은 간단한 경우에만 사용.

### 2.4 유틸리티 아톰

```typescript
import { atomWithStorage } from 'jotai/utils';

// localStorage 연동
const themeAtom = atomWithStorage('theme', 'light');

// 리듀서 패턴
import { atomWithReducer } from 'jotai/utils';
const countReducerAtom = atomWithReducer(0, (prev, action: 'inc' | 'dec') =>
  action === 'inc' ? prev + 1 : prev - 1
);
```

### 2.5 읽기 전용 / 쓰기 전용 훅

```tsx
import { useAtomValue, useSetAtom } from 'jotai';

const count = useAtomValue(countAtom);   // 값만 읽기
const setCount = useSetAtom(countAtom);  // 세터만 (이 컴포넌트는 값 변경 시 리렌더링 안 됨)
```

---

## 3. Zustand vs Jotai 비교표

| 기준 | Zustand | Jotai |
|------|---------|-------|
| **멘탈 모델** | 스토어 (하향식) | 아톰 (상향식) |
| **상태 단위** | 하나의 객체에 여러 상태 | 개별 아톰 |
| **구독 최적화** | 셀렉터 수동 지정 | 아톰 단위 자동 최적화 |
| **React 외부 사용** | ✅ `getState()` / `subscribe()` | ⚠️ 별도 store 생성 필요 |
| **미들웨어** | persist, devtools, immer 등 내장 | jotai/utils로 확장 |
| **DevTools** | Redux DevTools 연동 | jotai-devtools 패키지 |
| **번들 크기** | ~1.1KB | ~2.4KB (core) |
| **적합한 상황** | 관련 상태를 묶어 관리할 때 | 독립적 상태가 많을 때 |

### 선택 가이드

```
├── 관련 상태끼리 묶어서 관리하고 싶다 → Zustand
│   예: auth 스토어 (user, token, login, logout)
├── 독립적인 상태가 많고 조합이 필요하다 → Jotai
│   예: 대시보드의 여러 필터, 설정값
└── React 외부에서 상태 접근이 필요하다 → Zustand
```

---

## 4. RTK (Redux Toolkit) — 레거시 참고

Redux Toolkit은 여전히 많은 프로젝트에서 사용되지만, 새 프로젝트에서는 Zustand/Jotai가 더 간결한 대안이다.

```typescript
// RTK — slice + store + Provider + useSelector + useDispatch
const count = useSelector((s) => s.counter.value);
const dispatch = useDispatch();
dispatch(increment());

// Zustand — create 하나로 끝
const count = useCounterStore((s) => s.count);
useCounterStore.getState().increment();
```

> RTK는 대규모 팀에서 **엄격한 패턴 강제**가 필요할 때 여전히 유효하다. 하지만 대부분의 경우 Zustand가 더 적은 코드로 동일한 결과를 낸다.

---

## 5. 실전 조합 패턴

### Zustand + TanStack Query

```typescript
const { data: todos } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
const filter = useFilterStore((s) => s.filter);

const filtered = useMemo(
  () => todos?.filter((t) => filter === 'all' || t.status === filter),
  [todos, filter]
);
```

### Jotai + TanStack Query

```typescript
import { atomWithQuery } from 'jotai-tanstack-query';

const todosAtom = atomWithQuery(() => ({
  queryKey: ['todos'],
  queryFn: fetchTodos,
}));

const filterAtom = atom('all');

const filteredTodosAtom = atom((get) => {
  const { data } = get(todosAtom);
  const filter = get(filterAtom);
  return data?.filter((t) => filter === 'all' || t.status === filter);
});
```

---

## 핵심 요약

1. **Zustand** = 스토어 기반, 셀렉터로 구독 최적화, 미들웨어 생태계 풍부
2. **Jotai** = 아톰 기반, 자동 구독 최적화, 파생 아톰으로 상태 조합
3. 두 라이브러리 모두 **보일러플레이트가 극히 적고** 학습 곡선이 낮음
4. **서버 상태는 TanStack Query**, 클라이언트 상태만 Zustand/Jotai로 관리
5. RTK는 레거시 코드 유지보수 시 참고

---

## 면접 질문 & 답변

### Q1. Zustand에서 스토어 전체를 구독하면 어떤 문제가 생기고, 어떻게 해결하나요?

**A.** `const { count } = useCounterStore()`처럼 스토어 전체를 구독하면, count 외의 상태가 변경되어도 해당 컴포넌트가 리렌더링됩니다. 해결 방법은 **셀렉터**를 사용하는 것입니다. `const count = useCounterStore((s) => s.count)`로 필요한 값만 구독하면 count가 변경될 때만 리렌더링됩니다. 여러 값을 선택할 때는 `useShallow`로 감싸서 얕은 비교를 적용합니다.

### Q2. Jotai의 아톰(atom)과 Zustand의 스토어(store)는 멘탈 모델이 어떻게 다른가요?

**A.** Zustand는 **하향식(top-down)** 모델로, 관련 상태와 액션을 하나의 스토어 객체에 모아두고 셀렉터로 필요한 부분만 꺼내 씁니다. Jotai는 **상향식(bottom-up)** 모델로, 각 상태를 독립적인 아톰으로 정의하고 필요에 따라 조합합니다. Zustand는 auth 스토어처럼 관련 상태를 묶을 때 적합하고, Jotai는 대시보드의 여러 독립적 필터처럼 개별 상태가 많고 조합이 필요할 때 적합합니다. Jotai는 아톰 단위로 자동 구독 최적화가 되지만, Zustand는 셀렉터를 수동으로 지정해야 합니다.

### Q3. Zustand의 미들웨어(persist, devtools, immer)는 각각 어떤 역할을 하나요?

**A.** `persist`는 상태를 localStorage/sessionStorage에 자동 저장하여 새로고침 후에도 상태를 유지합니다. `devtools`는 Redux DevTools와 연동하여 상태 변화 히스토리를 시각적으로 추적할 수 있게 합니다. `immer`는 불변성을 직접 관리하지 않고 `s.todos.push(newTodo)`처럼 직접 수정하는 문법을 허용합니다. 이 미들웨어들은 `create(devtools(persist(immer(fn))))`처럼 중첩하여 조합할 수 있습니다.

---

## 핵심 질문에 대한 답변

### Zustand vs Jotai 멘탈 모델 차이

Zustand와 Jotai는 같은 문제(React 전역 상태 관리)를 해결하지만, 상태를 바라보는 관점이 근본적으로 다릅니다.

**Zustand — 스토어 중심의 하향식 모델**
Zustand는 Redux의 단일 스토어 개념을 극도로 간소화한 것입니다. 관련 상태와 액션을 하나의 객체에 정의하고, 컴포넌트에서 셀렉터로 필요한 부분만 구독합니다. "전체 상태를 정의하고 → 필요한 부분을 꺼내 쓴다"는 하향식 사고입니다. React 외부에서도 `getState()`/`subscribe()`로 접근 가능하여 미들웨어, 이벤트 핸들러 등에서 유연하게 사용할 수 있습니다. persist, devtools, immer 등 풍부한 미들웨어 생태계가 장점입니다.

**Jotai — 아톰 중심의 상향식 모델**
Jotai는 Recoil에서 영감을 받은 아토믹 모델입니다. 각 상태를 독립적인 아톰으로 정의하고, 파생 아톰으로 조합합니다. "작은 단위를 정의하고 → 필요에 따라 조합한다"는 상향식 사고입니다. 아톰을 구독하는 컴포넌트만 자동으로 리렌더링되므로 셀렉터를 수동으로 작성할 필요가 없습니다. 파생 아톰의 의존성도 `get()` 호출로 자동 추적됩니다.

**선택 기준**
- 관련 상태를 묶어 관리하고 싶다면(auth, cart 등) → Zustand
- 독립적 상태가 많고 세밀한 구독 최적화가 필요하다면 → Jotai
- React 외부에서 상태 접근이 필요하다면 → Zustand
- 두 라이브러리 모두 보일러플레이트가 극히 적고, 서버 상태는 TanStack Query에 위임하여 클라이언트 상태만 관리하는 것이 권장됩니다.
