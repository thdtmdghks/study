# Day 39: TanStack Query — 캐시, 무효화, 낙관적 업데이트

## 핵심 질문

> **TanStack Query의 캐시 무효화 전략은 어떻게 설계하는가?**

queryKey 계층 구조를 활용하여 **세밀한 무효화 범위**를 설정한다. 뮤테이션 성공 시 관련 쿼리만 정확히 무효화하고, 낙관적 업데이트로 UX를 개선하며, 실패 시 롤백하는 전략을 조합한다.

---

## 1. 핵심 개념

### 1.1 queryKey

쿼리를 **고유하게 식별**하는 배열. 캐시 키이자 의존성 배열 역할을 한다.

```typescript
// 계층적 queryKey 설계
useQuery({ queryKey: ['todos'], queryFn: fetchAllTodos });
useQuery({ queryKey: ['todos', 'list', { status: 'done' }], queryFn: ... });
useQuery({ queryKey: ['todos', 'detail', 1], queryFn: ... });
```

queryKey는 **직렬화 가능한 배열**이며, 객체 내부 키 순서는 무관하다:
```typescript
// 동일한 키로 취급됨
['todos', { page: 1, status: 'active' }]
['todos', { status: 'active', page: 1 }]
```

### 1.2 queryFn

데이터를 가져오는 비동기 함수. queryKey를 인자로 받을 수 있다.

```typescript
const fetchTodo = async ({ queryKey }) => {
  const [, , id] = queryKey; // ['todos', 'detail', id]
  const res = await fetch(`/api/todos/${id}`);
  if (!res.ok) throw new Error('Failed to fetch');
  return res.json();
};

useQuery({ queryKey: ['todos', 'detail', id], queryFn: fetchTodo });
```

### 1.3 staleTime vs gcTime

```
[fetch] ──── staleTime ────> [stale] ──── gcTime ────> [GC 제거]
              (fresh 유지)              (캐시 보관)
```

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `staleTime` | 0 | fresh → stale 전환까지의 시간 |
| `gcTime` | 5분 | 비활성 쿼리가 캐시에서 제거되기까지의 시간 |

```typescript
// 전역 기본값 설정
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,    // 1분
      gcTime: 10 * 60 * 1000,  // 10분
    },
  },
});
```

---

## 2. 캐시 동작

### 2.1 상태 흐름: Fresh → Stale → Background Refetch

```
1. 컴포넌트 마운트 → queryKey로 캐시 조회
2. 캐시 없음 → queryFn 실행 → 결과 캐시 저장 (fresh)
3. staleTime 경과 → stale 상태로 전환
4. 트리거 발생 시 → 백그라운드 리페치 → 캐시 갱신 → UI 업데이트
```

**백그라운드 리페치 트리거:**
- 컴포넌트 마운트 (`refetchOnMount`)
- 윈도우 포커스 (`refetchOnWindowFocus`)
- 네트워크 재연결 (`refetchOnReconnect`)

### 2.2 캐시 공유

동일한 queryKey를 사용하는 여러 컴포넌트는 **하나의 캐시를 공유**한다.

```tsx
// 두 컴포넌트가 동시에 마운트되어도 네트워크 요청은 1번만 발생
function TodoCount() {
  const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
  return <span>{data?.length}</span>;
}

function TodoList() {
  const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos });
  return <ul>{data?.map(t => <li key={t.id}>{t.text}</li>)}</ul>;
}
```

### 2.3 쿼리 상태

```typescript
const { data, error, status, fetchStatus } = useQuery({ ... });

// status: 데이터 유무
// - 'pending': 데이터 없음 (최초 로딩)
// - 'error': 에러 발생
// - 'success': 데이터 있음

// fetchStatus: 네트워크 상태
// - 'fetching': 요청 진행 중
// - 'paused': 네트워크 오프라인
// - 'idle': 요청 없음
```

---

## 3. 캐시 무효화 (Invalidation)

### 3.1 invalidateQueries

```typescript
const queryClient = useQueryClient();

// 'todos'로 시작하는 모든 쿼리 무효화
queryClient.invalidateQueries({ queryKey: ['todos'] });

// 정확히 일치하는 쿼리만 무효화
queryClient.invalidateQueries({ queryKey: ['todos', 'list'], exact: true });
```

무효화 시 동작:
1. 해당 쿼리를 **stale로 표시**
2. 현재 화면에 마운트된 쿼리는 **즉시 백그라운드 리페치**
3. 마운트되지 않은 쿼리는 다음 사용 시 리페치

### 3.2 queryKey 계층을 활용한 무효화 전략

```typescript
// queryKey 설계
['todos']                          // 전체
['todos', 'list']                  // 목록
['todos', 'list', { status }]      // 필터된 목록
['todos', 'detail', id]            // 상세

// 무효화 범위
queryClient.invalidateQueries({ queryKey: ['todos'] });
// → 위 4개 쿼리 모두 무효화

queryClient.invalidateQueries({ queryKey: ['todos', 'list'] });
// → 목록 관련 쿼리만 무효화 (detail은 유지)
```

### 3.3 뮤테이션 후 자동 무효화

```typescript
const mutation = useMutation({
  mutationFn: createTodo,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['todos', 'list'] });
  },
});
```

### 3.4 setQueryData로 직접 캐시 업데이트

리페치 없이 캐시를 직접 수정할 수도 있다.

```typescript
const mutation = useMutation({
  mutationFn: updateTodo,
  onSuccess: (updatedTodo) => {
    // 상세 캐시 직접 업데이트
    queryClient.setQueryData(['todos', 'detail', updatedTodo.id], updatedTodo);
    // 목록은 무효화하여 리페치
    queryClient.invalidateQueries({ queryKey: ['todos', 'list'] });
  },
});
```

---

## 4. 낙관적 업데이트 (Optimistic Update)

서버 응답을 기다리지 않고 **UI를 먼저 업데이트**한 뒤, 실패 시 롤백하는 패턴.

### 4.1 onMutate / onError / onSettled

```typescript
const mutation = useMutation({
  mutationFn: updateTodo,

  onMutate: async (newTodo) => {
    // 1. 진행 중인 리페치 취소 (낙관적 업데이트 덮어쓰기 방지)
    await queryClient.cancelQueries({ queryKey: ['todos', 'list'] });

    // 2. 이전 데이터 스냅샷 저장 (롤백용)
    const previous = queryClient.getQueryData(['todos', 'list']);

    // 3. 캐시를 낙관적으로 업데이트
    queryClient.setQueryData(['todos', 'list'], (old) =>
      old.map((t) => (t.id === newTodo.id ? { ...t, ...newTodo } : t))
    );

    return { previous }; // context로 전달
  },

  onError: (err, newTodo, context) => {
    // 4. 실패 시 롤백
    queryClient.setQueryData(['todos', 'list'], context.previous);
  },

  onSettled: () => {
    // 5. 성공/실패 무관하게 최종 동기화
    queryClient.invalidateQueries({ queryKey: ['todos', 'list'] });
  },
});
```

### 4.2 흐름 정리

```
[사용자 액션]
  → onMutate: 캐시 낙관적 업데이트 + 스냅샷 저장
  → mutationFn: 서버 요청
  → 성공 시: onSettled에서 무효화로 최종 동기화
  → 실패 시: onError에서 스냅샷으로 롤백 → onSettled에서 무효화
```

---

## 5. 페이지네이션 / 무한 스크롤

### 5.1 페이지네이션

```typescript
function TodoList({ page }: { page: number }) {
  const { data, isPlaceholderData } = useQuery({
    queryKey: ['todos', 'list', { page }],
    queryFn: () => fetchTodos(page),
    placeholderData: keepPreviousData, // 페이지 전환 시 이전 데이터 유지
  });

  return (
    <div style={{ opacity: isPlaceholderData ? 0.5 : 1 }}>
      {data?.items.map((t) => <TodoItem key={t.id} todo={t} />)}
    </div>
  );
}
```

`keepPreviousData`는 새 페이지 데이터를 가져오는 동안 **이전 페이지 데이터를 표시**하여 깜빡임을 방지한다.

### 5.2 무한 스크롤

```typescript
const {
  data,
  fetchNextPage,
  hasNextPage,
  isFetchingNextPage,
} = useInfiniteQuery({
  queryKey: ['todos', 'infinite'],
  queryFn: ({ pageParam }) => fetchTodos(pageParam),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
});

// 전체 아이템 평탄화
const allTodos = data?.pages.flatMap((page) => page.items) ?? [];
```

```tsx
// Intersection Observer로 자동 로드
const observerRef = useRef(null);

useEffect(() => {
  const observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting && hasNextPage) fetchNextPage();
  });
  if (observerRef.current) observer.observe(observerRef.current);
  return () => observer.disconnect();
}, [hasNextPage, fetchNextPage]);

return (
  <>
    {allTodos.map((t) => <TodoItem key={t.id} todo={t} />)}
    <div ref={observerRef} />
    {isFetchingNextPage && <Spinner />}
  </>
);
```

---

## 6. Suspense 통합

### 6.1 useSuspenseQuery

```tsx
import { useSuspenseQuery } from '@tanstack/react-query';

function TodoList() {
  // data가 항상 존재함이 보장됨 (undefined 체크 불필요)
  const { data } = useSuspenseQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  });

  return <ul>{data.map((t) => <li key={t.id}>{t.text}</li>)}</ul>;
}

// 상위에서 Suspense + ErrorBoundary로 감싸기
<ErrorBoundary fallback={<ErrorUI />}>
  <Suspense fallback={<Skeleton />}>
    <TodoList />
  </Suspense>
</ErrorBoundary>
```

### 6.2 useSuspenseQueries (병렬 요청)

```tsx
const [todosQuery, userQuery] = useSuspenseQueries({
  queries: [
    { queryKey: ['todos'], queryFn: fetchTodos },
    { queryKey: ['user'], queryFn: fetchUser },
  ],
});
// 두 요청이 병렬로 실행되고, 모두 완료되면 렌더링
```

### 6.3 Suspense 사용 시 주의점

- `useSuspenseQuery`는 `enabled` 옵션을 지원하지 않음
- 워터폴 방지: 한 컴포넌트에서 여러 `useSuspenseQuery`를 순차 호출하면 직렬 요청 발생 → `useSuspenseQueries` 사용

---

## 7. 실전 설정 예시

```typescript
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,
      gcTime: 10 * 60 * 1000,
      retry: 1,
      refetchOnWindowFocus: false,
    },
    mutations: {
      onError: (error) => toast.error(error.message),
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Router />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

---

## 핵심 요약

1. **queryKey 계층 설계**가 캐시 무효화 전략의 핵심
2. **staleTime**으로 불필요한 리페치 방지, **gcTime**으로 메모리 관리
3. 뮤테이션 후 **invalidateQueries**로 관련 캐시 무효화
4. **낙관적 업데이트**: onMutate(낙관적 반영) → onError(롤백) → onSettled(최종 동기화)
5. **무한 스크롤**: useInfiniteQuery + IntersectionObserver
6. **Suspense 통합**: useSuspenseQuery로 로딩 상태를 선언적으로 처리

---

## 면접 질문 & 답변

### Q1. staleTime과 gcTime의 차이를 설명하고, 각각 어떤 기준으로 설정하나요?

**A.** `staleTime`은 데이터를 fresh로 간주하는 시간으로, 이 시간 내에는 컴포넌트가 마운트되거나 윈도우가 포커스되어도 리페치하지 않습니다. `gcTime`은 비활성(언마운트된) 쿼리가 캐시에서 제거되기까지의 시간입니다. 설정 기준은 데이터 특성에 따릅니다 — 사용자 프로필처럼 자주 변하지 않는 데이터는 staleTime을 5~10분으로, 실시간 알림은 0으로 설정합니다. gcTime은 사용자가 페이지를 왔다갔다할 때 캐시 히트를 위해 staleTime보다 길게(보통 10~30분) 설정합니다.

### Q2. 낙관적 업데이트(Optimistic Update)의 구현 흐름과 롤백 메커니즘을 설명해주세요.

**A.** `onMutate`에서 세 가지를 수행합니다: (1) `cancelQueries`로 진행 중인 리페치를 취소하여 낙관적 데이터가 덮어쓰이는 것을 방지, (2) `getQueryData`로 이전 데이터 스냅샷을 저장, (3) `setQueryData`로 캐시를 낙관적으로 업데이트. 서버 요청이 실패하면 `onError`에서 저장해둔 스냅샷으로 캐시를 롤백합니다. 성공/실패 무관하게 `onSettled`에서 `invalidateQueries`를 호출하여 서버와 최종 동기화합니다.

### Q3. useInfiniteQuery로 무한 스크롤을 구현할 때 핵심 설정과 주의점은?

**A.** `getNextPageParam`에서 마지막 페이지의 커서/오프셋을 반환하여 다음 페이지 존재 여부를 결정합니다. `undefined`를 반환하면 `hasNextPage`가 false가 됩니다. 데이터는 `data.pages` 배열에 페이지별로 저장되므로 `pages.flatMap(p => p.items)`로 평탄화합니다. IntersectionObserver로 하단 감지 시 `fetchNextPage`를 호출합니다. 주의점은 `isFetchingNextPage`로 중복 요청을 방지하고, 캐시 무효화 시 모든 페이지가 리페치되므로 데이터 양이 많으면 성능에 주의해야 합니다.

---

## 핵심 질문에 대한 답변

### TanStack Query 캐시 무효화 전략 설계

캐시 무효화 전략의 핵심은 **queryKey 계층 구조 설계**입니다. 이를 통해 뮤테이션 후 정확한 범위의 캐시만 무효화할 수 있습니다.

**queryKey 계층 설계**
queryKey를 `['entity', 'scope', identifier]` 패턴으로 설계합니다. 예: `['todos']`(전체), `['todos', 'list', { status }]`(필터된 목록), `['todos', 'detail', id]`(상세). `invalidateQueries({ queryKey: ['todos'] })`는 todos로 시작하는 모든 쿼리를 무효화하고, `['todos', 'list']`는 목록만 무효화하여 상세 캐시는 유지합니다.

**뮤테이션별 무효화 범위**
- 생성(create): 목록 쿼리만 무효화 (`['todos', 'list']`)
- 수정(update): 해당 상세 캐시를 `setQueryData`로 직접 갱신 + 목록 무효화
- 삭제(delete): 해당 상세 캐시 제거(`removeQueries`) + 목록 무효화

**직접 캐시 업데이트 vs 무효화**
서버 응답에 갱신된 전체 데이터가 포함되면 `setQueryData`로 리페치 없이 즉시 반영합니다. 응답이 부분적이거나 다른 쿼리에 영향을 줄 수 있으면 `invalidateQueries`로 리페치합니다. 두 방법을 조합하는 것이 일반적입니다.

**낙관적 업데이트와의 결합**
사용자 경험이 중요한 액션(좋아요, 토글 등)에는 낙관적 업데이트를 적용합니다. `onMutate`에서 캐시를 즉시 반영하고, `onSettled`에서 무효화로 최종 동기화합니다. 실패 시 `onError`에서 스냅샷으로 롤백하여 데이터 정합성을 보장합니다.
