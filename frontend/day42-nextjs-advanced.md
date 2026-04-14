# Day 42: Next.js 심화 — Server Actions, 데이터 페칭 패턴, 스트리밍, 캐싱 전략

## 핵심 질문
> **Next.js의 캐싱 계층은 어떻게 동작하는가?**
>
> Next.js는 4단계 캐싱을 제공한다:
> 1. **Request Memoization** — 같은 렌더링 내 동일 fetch 중복 제거
> 2. **Data Cache** — fetch 결과를 서버에 영구 저장 (revalidate로 갱신)
> 3. **Full Route Cache** — 정적 라우트의 HTML/RSC Payload를 빌드 시 캐시
> 4. **Router Cache** — 클라이언트에서 방문한 라우트의 RSC Payload를 메모리 캐시
>
> 각 계층은 독립적으로 무효화할 수 있으며, `revalidatePath`/`revalidateTag`로 제어한다.

---

## 1. Server Actions

### 1-1. 기본 개념

Server Actions는 서버에서 실행되는 비동기 함수로, 클라이언트에서 직접 호출할 수 있다. 별도의 API 라우트 없이 폼 제출과 데이터 변경을 처리한다.

```tsx
// app/actions.ts
'use server';

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string;
  await db.post.create({ data: { title } });
  revalidatePath('/posts');
}
```

### 1-2. 폼 통합

```tsx
// app/posts/new/page.tsx
import { createPost } from '../actions';

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <button type="submit">작성</button>
    </form>
  );
}
```

**클라이언트 컴포넌트에서 사용 (useActionState):**

```tsx
'use client';

import { useActionState } from 'react';
import { createPost } from '../actions';

export default function PostForm() {
  const [state, formAction, isPending] = useActionState(createPost, null);

  return (
    <form action={formAction}>
      <input name="title" required />
      <button disabled={isPending}>
        {isPending ? '저장 중...' : '작성'}
      </button>
      {state?.error && <p>{state.error}</p>}
    </form>
  );
}
```

### 1-3. Revalidation과 함께 사용

```tsx
'use server';

import { revalidatePath, revalidateTag } from 'next/cache';

export async function updatePost(id: string, formData: FormData) {
  await db.post.update({
    where: { id },
    data: { title: formData.get('title') as string },
  });

  revalidatePath('/posts');       // 경로 기반 무효화
  revalidateTag('posts');         // 태그 기반 무효화
}
```

---

## 2. 데이터 페칭 패턴

### 2-1. 서버 컴포넌트에서 fetch

```tsx
async function PostList() {
  const res = await fetch('https://api.example.com/posts', {
    next: { tags: ['posts'] } // 태그 기반 캐시
  });
  const posts = await res.json();
  return <ul>{posts.map((p: any) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

### 2-2. 병렬 데이터 페칭

```tsx
async function Dashboard() {
  // ✅ 병렬 — Promise.all로 동시 요청
  const [posts, users] = await Promise.all([
    fetch('/api/posts').then(r => r.json()),
    fetch('/api/users').then(r => r.json()),
  ]);

  return (
    <div>
      <PostList posts={posts} />
      <UserList users={users} />
    </div>
  );
}
```

### 2-3. 순차 데이터 페칭

의존 관계가 있을 때만 순차적으로 fetch한다:

```tsx
async function UserPosts({ userId }: { userId: string }) {
  const user = await fetch(`/api/users/${userId}`).then(r => r.json());
  // user 데이터에 의존
  const posts = await fetch(`/api/users/${user.id}/posts`).then(r => r.json());

  return <div>{/* 렌더링 */}</div>;
}
```

### 2-4. 스트리밍 (Streaming)

스트리밍은 서버에서 준비된 부분부터 점진적으로 클라이언트에 전송한다.

**loading.tsx를 이용한 라우트 레벨 스트리밍:**

```tsx
// app/posts/loading.tsx
export default function Loading() {
  return <PostListSkeleton />;
}
```

**Suspense를 이용한 컴포넌트 레벨 스트리밍:**

```tsx
import { Suspense } from 'react';

export default function Page() {
  return (
    <div>
      <h1>대시보드</h1>
      {/* 빠른 데이터 — 즉시 렌더링 */}
      <Suspense fallback={<p>댓글 로딩...</p>}>
        <SlowComments /> {/* 느린 데이터 — 준비되면 스트리밍 */}
      </Suspense>
    </div>
  );
}
```

스트리밍의 핵심: 느린 데이터가 전체 페이지를 블로킹하지 않는다.

---

## 3. 캐싱 계층 상세

### 3-1. Request Memoization

같은 렌더링 패스 내에서 동일한 URL + 옵션의 fetch를 자동 중복 제거한다.

```tsx
// 같은 렌더링에서 두 컴포넌트가 동일 fetch → 실제 요청은 1번
async function Header() {
  const user = await fetch('/api/user').then(r => r.json()); // 요청 1
  return <h1>{user.name}</h1>;
}

async function Sidebar() {
  const user = await fetch('/api/user').then(r => r.json()); // 중복 제거됨
  return <p>{user.email}</p>;
}
```

- 범위: 단일 서버 렌더링 (요청 완료 시 소멸)
- React의 `cache()` 함수로 fetch 외 함수에도 적용 가능

### 3-2. Data Cache

fetch 결과를 서버에 **영구 저장**한다 (배포 간에도 유지).

```tsx
// 영구 캐시 (기본값)
fetch('/api/data'); // cache: 'force-cache'

// 캐시 비활성화
fetch('/api/data', { cache: 'no-store' });

// 시간 기반 재검증
fetch('/api/data', { next: { revalidate: 3600 } }); // 1시간

// 태그 기반 재검증
fetch('/api/data', { next: { tags: ['posts'] } });
```

### 3-3. Full Route Cache

빌드 시 정적 라우트의 HTML과 RSC Payload를 캐시한다.

- 정적 라우트: 빌드 시 렌더링 → 캐시 → CDN 서빙
- 동적 라우트 (`cookies()`, `headers()`, `searchParams` 사용 시): 캐시 안 됨

### 3-4. Router Cache

클라이언트 측에서 방문한 라우트의 RSC Payload를 **브라우저 메모리**에 캐시한다.

- 뒤로가기/앞으로가기 시 즉시 표시
- `router.refresh()`로 무효화 가능

### 캐싱 계층 요약

| 계층 | 위치 | 범위 | 무효화 방법 |
|------|------|------|-----------|
| Request Memoization | 서버 | 단일 요청 | 자동 소멸 |
| Data Cache | 서버 | 영구 | `revalidatePath`, `revalidateTag` |
| Full Route Cache | 서버 | 영구 (빌드) | 재배포, revalidate |
| Router Cache | 클라이언트 | 세션 | `router.refresh()`, 네비게이션 |

---

## 4. revalidatePath / revalidateTag

### revalidatePath — 경로 기반 무효화

```tsx
'use server';
import { revalidatePath } from 'next/cache';

export async function action() {
  revalidatePath('/posts');          // 특정 경로
  revalidatePath('/posts', 'layout'); // 레이아웃 포함 하위 전체
  revalidatePath('/', 'layout');      // 전체 사이트
}
```

### revalidateTag — 태그 기반 무효화

```tsx
// 데이터 fetch 시 태그 지정
const res = await fetch('/api/posts', { next: { tags: ['posts'] } });

// Server Action에서 태그로 무효화
'use server';
import { revalidateTag } from 'next/cache';

export async function createPost() {
  await db.post.create({ /* ... */ });
  revalidateTag('posts'); // 'posts' 태그가 붙은 모든 캐시 무효화
}
```

**태그 vs 경로:**
- `revalidateTag`: 여러 경로에 걸친 특정 데이터를 정밀하게 무효화
- `revalidatePath`: 특정 페이지의 모든 데이터를 한번에 무효화

---

## 5. 체크리스트

- [ ] Server Actions의 `'use server'` 선언과 폼 통합 방법을 아는가?
- [ ] 병렬/순차 데이터 페칭의 차이와 사용 시점을 구분할 수 있는가?
- [ ] Suspense를 이용한 스트리밍의 원리를 설명할 수 있는가?
- [ ] 4가지 캐싱 계층의 위치, 범위, 무효화 방법을 설명할 수 있는가?
- [ ] `revalidatePath`와 `revalidateTag`의 차이를 이해하는가?

---

## 면접 질문 & 답변

### Q1. Server Actions는 기존 API 라우트와 어떻게 다르고, 어떤 장점이 있나요?

Server Actions는 `'use server'`로 선언된 비동기 함수로, 클라이언트에서 직접 호출할 수 있습니다. 기존 API 라우트(`/api/...`)는 별도의 엔드포인트를 만들고 `fetch`로 호출해야 했지만, Server Actions는 폼의 `action` 속성에 직접 바인딩하거나 클라이언트 컴포넌트에서 함수처럼 호출할 수 있습니다. 이를 통해 보일러플레이트가 줄고, 타입 안전성이 보장되며, Progressive Enhancement(JS 비활성화 시에도 폼 동작)를 자연스럽게 지원합니다. 또한 `revalidatePath`/`revalidateTag`와 결합하여 데이터 변경 후 캐시 무효화를 한 곳에서 처리할 수 있습니다.

### Q2. Suspense를 이용한 스트리밍이 사용자 경험을 어떻게 개선하나요?

전통적인 SSR에서는 모든 데이터가 준비될 때까지 전체 페이지 렌더링이 블로킹됩니다. 스트리밍은 `Suspense` 경계를 기준으로 준비된 부분부터 점진적으로 HTML을 클라이언트에 전송합니다. 빠르게 준비되는 UI(헤더, 네비게이션)는 즉시 표시되고, 느린 데이터(댓글, 추천 목록)는 로딩 폴백을 보여준 후 준비되면 스트리밍으로 교체됩니다. 이를 통해 TTFB와 FCP가 개선되고, 사용자는 전체 데이터 로딩을 기다리지 않고 페이지와 상호작용할 수 있습니다.

### Q3. revalidatePath와 revalidateTag는 각각 언제 사용하나요?

`revalidatePath`는 **특정 경로의 모든 캐시 데이터**를 한번에 무효화합니다. 해당 페이지에서 사용하는 모든 fetch 캐시가 갱신되므로, 페이지 전체를 새로고침해야 할 때 적합합니다.

`revalidateTag`는 fetch 시 지정한 **태그에 해당하는 캐시만 정밀하게 무효화**합니다. 예를 들어 게시글 목록에 `'posts'` 태그를 붙이면, 게시글이 변경될 때 여러 페이지에 걸쳐 있는 게시글 관련 캐시만 선택적으로 갱신할 수 있습니다. 여러 경로에서 동일한 데이터를 사용하는 경우 태그 기반이 더 효율적입니다.

---

## 핵심 질문에 대한 답변

### Next.js 캐싱 계층 동작

Next.js는 4단계 캐싱 계층을 통해 성능을 최적화합니다.

**1단계: Request Memoization**은 단일 서버 렌더링 내에서 동일한 URL과 옵션을 가진 `fetch` 호출을 자동으로 중복 제거합니다. 예를 들어 Header와 Sidebar 컴포넌트가 같은 사용자 API를 호출하면 실제 네트워크 요청은 1번만 발생합니다. 이 캐시는 렌더링이 완료되면 자동으로 소멸합니다.

**2단계: Data Cache**는 fetch 결과를 서버에 영구적으로 저장합니다. 기본값은 `force-cache`로 한번 가져온 데이터는 명시적으로 무효화하기 전까지 유지됩니다. `cache: 'no-store'`로 비활성화하거나, `next: { revalidate: 60 }`으로 시간 기반 갱신, `revalidateTag`로 태그 기반 갱신이 가능합니다.

**3단계: Full Route Cache**는 빌드 시 정적 라우트의 HTML과 RSC Payload를 캐시합니다. `cookies()`, `headers()`, `searchParams` 등 동적 함수를 사용하면 이 캐시가 비활성화되어 매 요청마다 렌더링됩니다.

**4단계: Router Cache**는 클라이언트 측 브라우저 메모리에 방문한 라우트의 RSC Payload를 저장합니다. 뒤로가기/앞으로가기 시 즉시 표시되며, `router.refresh()`로 무효화할 수 있습니다.

각 계층은 독립적으로 동작하며, 데이터 변경 시 `revalidatePath`(경로 기반)나 `revalidateTag`(태그 기반)로 Data Cache와 Full Route Cache를 무효화하고, `router.refresh()`로 Router Cache를 갱신하는 방식으로 제어합니다.