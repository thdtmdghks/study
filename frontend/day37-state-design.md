# Day 37: 상태 관리 — 서버 상태 vs 클라이언트 상태, 상태 설계 원칙

## 핵심 질문

> **서버 상태와 클라이언트 상태를 구분해야 하는 이유는?**

두 상태는 **소유권**, **생명주기**, **동기화 전략**이 근본적으로 다르다. 서버 상태는 원본이 서버에 있어 캐싱·재검증·동기화가 필요하고, 클라이언트 상태는 브라우저에서만 존재하므로 즉각적인 UI 반영이 핵심이다. 이를 혼합하면 불필요한 리렌더링, 데이터 불일치, 복잡한 동기화 로직이 발생한다.

---

## 1. 서버 상태 (Server State)

서버 상태란 **원본 데이터가 서버에 존재**하며, 클라이언트는 그 스냅샷을 빌려 쓰는 상태를 말한다.

### 1.1 특성

| 특성 | 설명 |
|------|------|
| **비동기적** | 네트워크 요청을 통해서만 접근 가능 |
| **공유 소유권** | 다른 사용자가 언제든 변경 가능 |
| **시간에 따라 진부화** | 가져온 순간부터 stale 될 수 있음 |
| **캐싱 필요** | 동일 요청 반복 방지를 위해 캐시 관리 필수 |

### 1.2 캐싱 (Caching)

서버 상태를 효율적으로 다루려면 캐싱 전략이 필수다.

```typescript
// TanStack Query 예시 — 캐시 설정
const { data } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  staleTime: 5 * 60 * 1000, // 5분간 fresh 유지
  gcTime: 30 * 60 * 1000,   // 30분간 캐시 보관
});
```

- **staleTime**: 데이터를 fresh로 간주하는 시간. 이 시간 내에는 리페치하지 않음
- **gcTime**: 캐시에서 완전히 제거되기까지의 시간

### 1.3 동기화 (Synchronization)

서버 데이터는 시간이 지나면 진부해지므로 동기화 전략이 필요하다.

```
[사용자 액션] → 뮤테이션 → 서버 업데이트 → 캐시 무효화 → 리페치 → UI 갱신
```

동기화 트리거 시점:
- **윈도우 포커스 시** (`refetchOnWindowFocus`)
- **네트워크 재연결 시** (`refetchOnReconnect`)
- **주기적 폴링** (`refetchInterval`)
- **뮤테이션 후 수동 무효화** (`invalidateQueries`)

### 1.4 실시간성 (Realtime)

실시간 데이터가 필요한 경우 WebSocket이나 SSE와 결합한다.

```typescript
useEffect(() => {
  const ws = new WebSocket('wss://api.example.com/notifications');
  ws.onmessage = (event) => {
    const newData = JSON.parse(event.data);
    queryClient.setQueryData(['notifications'], (old) => [...old, newData]);
  };
  return () => ws.close();
}, [queryClient]);
```

---

## 2. 클라이언트 상태 (Client State)

클라이언트 상태란 **브라우저에서만 존재**하며, 서버와 무관하게 UI를 제어하는 상태다.

### 2.1 UI 상태

모달, 사이드바, 탭 선택 등 순수 인터페이스 상태.

```tsx
const [isOpen, setIsOpen] = useState(false);

return (
  <>
    <button onClick={() => setIsOpen(true)}>열기</button>
    {isOpen && <Modal onClose={() => setIsOpen(false)} />}
  </>
);
```

### 2.2 폼 상태

사용자 입력값, 유효성 검사 결과, 제출 상태 등.

```tsx
const { register, handleSubmit, formState: { errors } } = useForm();
const onSubmit = (data) => mutation.mutate(data);
```

폼 상태는 **제출 전까지 서버와 무관**하므로 클라이언트 상태로 관리한다.

### 2.3 라우팅 상태

현재 URL, 쿼리 파라미터, 히스토리 스택 등.

```tsx
const [searchParams, setSearchParams] = useSearchParams();
const page = Number(searchParams.get('page')) || 1;
```

> URL은 **공유 가능한 상태 저장소**다. 필터, 정렬, 페이지 등은 URL에 저장하는 것이 좋다.

---

## 3. 서버 상태 vs 클라이언트 상태 비교

| 기준 | 서버 상태 | 클라이언트 상태 |
|------|-----------|----------------|
| 데이터 원본 | 서버 (DB, API) | 브라우저 메모리 |
| 접근 방식 | 비동기 (네트워크) | 동기 (즉시) |
| 공유 여부 | 다수 클라이언트가 공유 | 현재 세션에만 존재 |
| 진부화 | 시간이 지나면 stale | 항상 최신 |
| 관리 도구 | TanStack Query, SWR | useState, Zustand, Jotai |
| 핵심 과제 | 캐싱, 동기화, 에러 처리 | 리렌더링 최적화, 상태 최소화 |

---

## 4. 상태 설계 원칙

### 4.1 최소화 원칙 (Minimize State)

상태는 **꼭 필요한 것만** 저장한다. 계산 가능한 값은 상태로 만들지 않는다.

```tsx
// ❌ 파생 가능한 값을 상태로 관리
const [items, setItems] = useState([]);
const [count, setCount] = useState(0); // items.length로 계산 가능

// ✅ 파생 값은 계산으로 처리
const [items, setItems] = useState([]);
const count = items.length;
```

### 4.2 정규화 원칙 (Normalize State)

중첩된 데이터를 평탄화하여 **업데이트와 조회를 단순화**한다.

```typescript
// ❌ 중첩 구조 — 특정 댓글 수정이 어려움
type State = { posts: { id: number; comments: Comment[] }[] };

// ✅ 정규화 구조 — ID 기반 조회/수정 용이
type State = {
  posts: Record<number, Post>;
  comments: Record<number, Comment>;
};
```

### 4.3 파생 상태 회피 (Avoid Derived State)

다른 상태에서 계산 가능한 값은 별도 상태로 두지 않는다.

```tsx
// ❌ 필터 결과를 별도 상태로 관리 → 동기화 버그 위험
const [todos, setTodos] = useState([]);
const [filteredTodos, setFilteredTodos] = useState([]);

// ✅ useMemo로 파생
const [todos, setTodos] = useState([]);
const [filter, setFilter] = useState('all');
const filteredTodos = useMemo(
  () => todos.filter(t => filter === 'all' || t.status === filter),
  [todos, filter]
);
```

### 4.4 콜로케이션 원칙 (Colocation)

상태는 **그것을 사용하는 컴포넌트에 최대한 가까이** 배치한다.

```
전역 상태 (Zustand/Jotai)     ← 여러 페이지에서 공유하는 상태만
  └─ 페이지 레벨 상태          ← 해당 페이지 내 공유 상태
      └─ 컴포넌트 로컬 상태    ← useState로 충분한 상태
```

**판단 기준:**
1. 이 상태를 사용하는 컴포넌트가 하나뿐인가? → `useState`
2. 부모-자식 간 1~2단계만 전달하는가? → props drilling (문제 없음)
3. 멀리 떨어진 여러 컴포넌트가 공유하는가? → 전역 상태 관리 도구

---

## 5. 상태 관리 도구 선택 기준

```
상태 종류 판별
├── 서버 데이터인가?
│   └── YES → TanStack Query / SWR
├── 여러 컴포넌트가 공유하는가?
│   ├── YES + 단순한 구조 → Zustand
│   ├── YES + 세밀한 구독 필요 → Jotai
│   └── NO → useState / useReducer
└── 폼 상태인가?
    └── YES → React Hook Form / 네이티브 폼
```

| 도구 | 적합한 상황 |
|------|------------|
| `useState` | 컴포넌트 로컬 UI 상태 |
| `useReducer` | 복잡한 로컬 상태 로직 |
| Zustand | 전역 클라이언트 상태 (간결한 API) |
| Jotai | 세밀한 구독이 필요한 전역 상태 |
| TanStack Query | 서버 상태 캐싱·동기화 |
| URL (searchParams) | 공유 가능해야 하는 UI 상태 |

---

## 6. 실전 아키텍처 예시

```
src/
├── stores/          # 클라이언트 전역 상태 (Zustand)
│   └── useThemeStore.ts
├── hooks/queries/   # 서버 상태 (TanStack Query)
│   ├── useTodos.ts
│   └── useUser.ts
└── components/
    └── TodoList.tsx  # 로컬 상태는 컴포넌트 내부
```

```typescript
// stores/useThemeStore.ts — 클라이언트 전역 상태
import { create } from 'zustand';

export const useThemeStore = create((set) => ({
  theme: 'light',
  toggle: () => set((s) => ({ theme: s.theme === 'light' ? 'dark' : 'light' })),
}));

// hooks/queries/useTodos.ts — 서버 상태
export const useTodos = () =>
  useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
```

---

## 핵심 요약

1. **서버 상태**는 캐싱·동기화·에러 처리가 핵심 → TanStack Query 사용
2. **클라이언트 상태**는 최소화·콜로케이션이 핵심 → useState 우선, 필요 시 Zustand/Jotai
3. 상태 설계 4원칙: **최소화, 정규화, 파생 회피, 콜로케이션**
4. 두 상태를 하나의 스토어에 섞지 말 것 — 관심사 분리가 유지보수의 핵심

---

## 면접 질문 & 답변

### Q1. 상태 설계에서 "최소화 원칙"과 "파생 상태 회피"란 무엇인가요?

**A.** 최소화 원칙은 **계산 가능한 값을 상태로 만들지 않는 것**입니다. 예를 들어 `items` 배열이 있으면 `count`를 별도 상태로 두지 않고 `items.length`로 계산합니다. 파생 상태 회피도 같은 맥락으로, 다른 상태에서 도출 가능한 값(예: 필터된 목록)을 별도 상태로 관리하면 원본과 파생 상태 간 동기화 버그가 발생합니다. 대신 `useMemo`로 렌더링 시 계산하면 항상 원본과 일치하는 값을 보장할 수 있습니다.

### Q2. 콜로케이션(Colocation) 원칙이란 무엇이고, 왜 중요한가요?

**A.** 콜로케이션은 **상태를 그것을 사용하는 컴포넌트에 최대한 가까이 배치**하는 원칙입니다. 모달의 open/close 상태처럼 한 컴포넌트에서만 쓰는 상태를 전역 스토어에 올리면 불필요한 의존성과 리렌더링이 발생합니다. 판단 기준은: 하나의 컴포넌트만 사용하면 `useState`, 부모-자식 1~2단계면 props, 멀리 떨어진 여러 컴포넌트가 공유하면 전역 상태 도구를 사용합니다. 이렇게 하면 상태 변경의 영향 범위가 최소화되어 디버깅과 유지보수가 쉬워집니다.

### Q3. 상태 정규화(Normalize)는 어떤 문제를 해결하나요?

**A.** 중첩된 데이터 구조에서 **깊은 곳의 데이터를 수정하기 어려운 문제**를 해결합니다. 예를 들어 `posts[].comments[]` 구조에서 특정 댓글을 수정하려면 post를 찾고, comments를 순회하고, 불변성을 유지하며 교체해야 합니다. 정규화하면 `comments: Record<number, Comment>` 형태로 평탄화되어 `comments[id]`로 직접 접근·수정이 가능합니다. 또한 동일 데이터의 중복 저장을 방지하여 한 곳만 수정하면 모든 참조에 반영됩니다.

---

## 핵심 질문에 대한 답변

### 서버 상태와 클라이언트 상태를 구분해야 하는 이유

서버 상태와 클라이언트 상태는 **소유권**, **생명주기**, **동기화 요구사항**이 근본적으로 다르기 때문에 반드시 구분해야 합니다.

**소유권의 차이**
서버 상태의 원본은 서버(DB, API)에 있고 클라이언트는 그 스냅샷을 빌려 쓰는 것입니다. 다른 사용자가 언제든 데이터를 변경할 수 있으므로 가져온 순간부터 진부화(stale)될 수 있습니다. 반면 클라이언트 상태(모달 열림, 테마 설정 등)는 현재 브라우저 세션에서만 존재하며 항상 최신입니다.

**관리 전략의 차이**
서버 상태는 캐싱(동일 요청 반복 방지), 재검증(staleTime 기반 리페치), 동기화(윈도우 포커스·네트워크 재연결 시 갱신), 에러 처리(재시도, 폴백)가 핵심 과제입니다. 클라이언트 상태는 리렌더링 최적화, 상태 최소화, 콜로케이션이 핵심입니다.

**혼합 시 발생하는 문제**
두 상태를 하나의 스토어(예: Redux)에 섞으면 서버 데이터의 캐싱·무효화 로직을 수동으로 구현해야 하고, 서버 데이터 변경이 무관한 UI 상태의 리렌더링을 유발하며, 데이터 동기화 시점을 관리하는 복잡한 코드가 필요합니다.

**올바른 분리 전략**
서버 상태는 TanStack Query나 SWR처럼 캐싱·동기화에 특화된 도구로 관리하고, 클라이언트 상태는 `useState`(로컬), Zustand/Jotai(전역), URL searchParams(공유 가능한 UI 상태)로 관리합니다. 이렇게 분리하면 각 상태의 특성에 맞는 최적의 전략을 적용할 수 있고, 코드의 관심사가 명확히 분리되어 유지보수성이 크게 향상됩니다.
