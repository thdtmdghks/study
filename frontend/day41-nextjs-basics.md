# Day 41: Next.js 기초 — SSR vs SSG vs ISR, App Router, 서버 컴포넌트

## 핵심 질문
> **서버 컴포넌트와 클라이언트 컴포넌트의 근본적 차이는?**
>
> 서버 컴포넌트는 **서버에서만 실행**되어 JS 번들에 포함되지 않고, 클라이언트 컴포넌트는 **브라우저에서 하이드레이션**되어 인터랙티브 기능을 담당한다. 서버 컴포넌트는 DB/파일시스템에 직접 접근 가능하지만 상태(useState)나 이벤트 핸들러를 사용할 수 없고, 클라이언트 컴포넌트는 그 반대다.

---

## 1. 렌더링 전략 비교

### 1-1. CSR (Client-Side Rendering)
- 브라우저가 빈 HTML을 받고 JS로 전체 UI를 렌더링
- 초기 로딩 느림, SEO 불리

```
[서버] → 빈 HTML + JS 번들 → [브라우저] JS 실행 → 화면 렌더링
```

### 1-2. SSR (Server-Side Rendering)
- **매 요청마다** 서버에서 HTML 생성
- 항상 최신 데이터, 서버 부하 존재

```tsx
// App Router에서 SSR (캐시 비활성화)
async function Page() {
  const data = await fetch('https://api.example.com/posts', {
    cache: 'no-store' // 매 요청마다 새로 fetch
  });
  return <div>{/* 렌더링 */}</div>;
}
```

### 1-3. SSG (Static Site Generation)
- **빌드 시** HTML 생성, CDN에서 서빙
- 가장 빠름, 데이터 변경 시 재빌드 필요

```tsx
// App Router에서 SSG (기본값 — fetch 결과 캐시됨)
async function Page() {
  const data = await fetch('https://api.example.com/posts');
  // Next.js 14: force-cache 기본, Next.js 15+: no-store 기본
  return <div>{/* 렌더링 */}</div>;
}
```

### 1-4. ISR (Incremental Static Regeneration)
- SSG + **주기적 재생성** — 정적 성능과 데이터 신선도의 균형

```tsx
async function Page() {
  const data = await fetch('https://api.example.com/posts', {
    next: { revalidate: 60 } // 60초마다 백그라운드 재생성
  });
  return <div>{/* 렌더링 */}</div>;
}
```

### 비교 요약

| 전략 | 렌더링 시점 | 데이터 신선도 | TTFB | SEO |
|------|-----------|-------------|------|-----|
| CSR | 브라우저 | 실시간 | 빠름 | 불리 |
| SSR | 매 요청 | 실시간 | 느림 | 유리 |
| SSG | 빌드 시 | 빌드 시점 | 매우 빠름 | 유리 |
| ISR | 빌드 + 주기적 | 준실시간 | 매우 빠름 | 유리 |

---

## 2. App Router

### 2-1. 파일 규칙 (File Conventions)

App Router는 `app/` 디렉토리 내 **특수 파일명**으로 라우팅과 UI를 정의한다.

```
app/
├── layout.tsx        # 루트 레이아웃 (필수)
├── page.tsx          # 루트 페이지 (/)
├── loading.tsx       # 로딩 UI (Suspense 경계)
├── error.tsx         # 에러 UI (Error Boundary)
├── not-found.tsx     # 404 UI
├── blog/
│   ├── page.tsx      # /blog
│   └── [slug]/
│       └── page.tsx  # /blog/:slug (동적 라우트)
└── (marketing)/      # 라우트 그룹 (URL에 미반영)
    └── about/
        └── page.tsx  # /about
```

| 파일 | 역할 |
|------|------|
| `page.tsx` | 해당 경로의 UI, 이 파일이 있어야 라우트가 접근 가능 |
| `layout.tsx` | 하위 라우트에 공유되는 레이아웃, 리렌더링 없이 유지 |
| `loading.tsx` | `page.tsx` 로딩 중 표시할 폴백 UI |
| `error.tsx` | 에러 발생 시 표시할 UI (`'use client'` 필수) |
| `template.tsx` | layout과 유사하나 네비게이션마다 새 인스턴스 생성 |

### 2-2. 레이아웃 (Layout)

```tsx
// app/layout.tsx — 루트 레이아웃
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body>
        <nav>공통 네비게이션</nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/blog/layout.tsx — 중첩 레이아웃
export default function BlogLayout({ children }: { children: React.ReactNode }) {
  return (
    <section>
      <aside>블로그 사이드바</aside>
      <main>{children}</main>
    </section>
  );
}
```

- 레이아웃은 **중첩**된다 — 하위 레이아웃이 상위 레이아웃 안에 렌더링
- 네비게이션 시 레이아웃은 **리렌더링되지 않음** (상태 유지)

### 2-3. 로딩 UI와 에러 UI

```tsx
// app/blog/loading.tsx
export default function Loading() {
  return <div>로딩 중...</div>;
}
```

```tsx
// app/blog/error.tsx
'use client'; // 에러 바운더리는 반드시 클라이언트 컴포넌트

export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <p>오류 발생: {error.message}</p>
      <button onClick={reset}>다시 시도</button>
    </div>
  );
}
```

내부적으로 Next.js가 자동으로 `Suspense`와 `ErrorBoundary`로 감싸준다:

```
<Layout>
  <ErrorBoundary fallback={<Error />}>
    <Suspense fallback={<Loading />}>
      <Page />
    </Suspense>
  </ErrorBoundary>
</Layout>
```

---

## 3. 서버 컴포넌트

### 3-1. 기본값

App Router에서 **모든 컴포넌트는 기본적으로 서버 컴포넌트**다.

```tsx
// 서버 컴포넌트 (기본값 — 별도 선언 불필요)
async function PostList() {
  const posts = await db.post.findMany(); // DB 직접 접근 가능
  return (
    <ul>
      {posts.map(p => <li key={p.id}>{p.title}</li>)}
    </ul>
  );
}
```

### 3-2. 서버 컴포넌트의 제약사항

서버 컴포넌트에서 **사용 불가**한 것:
- `useState`, `useReducer` — 상태 관리
- `useEffect`, `useLayoutEffect` — 생명주기
- `onClick`, `onChange` 등 이벤트 핸들러
- 브라우저 전용 API (`window`, `document`, `localStorage`)

### 3-3. 'use client' 경계

클라이언트 컴포넌트가 필요할 때 파일 최상단에 `'use client'`를 선언한다.

```tsx
'use client';

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>카운트: {count}</button>;
}
```

**경계 규칙:**
- `'use client'`가 선언된 파일과 그 파일이 import하는 모든 모듈은 클라이언트 번들에 포함
- 서버 컴포넌트는 클라이언트 컴포넌트를 import할 수 있음
- 클라이언트 컴포넌트는 서버 컴포넌트를 **직접 import할 수 없음** (children으로 전달은 가능)

```tsx
// ✅ 서버 컴포넌트에서 클라이언트 컴포넌트를 children으로 조합
import Counter from './Counter'; // 'use client' 컴포넌트

export default async function Page() {
  const data = await fetchData();
  return (
    <div>
      <h1>{data.title}</h1>
      <Counter /> {/* 클라이언트 컴포넌트 */}
    </div>
  );
}
```

---

## 4. 서버 vs 클라이언트 컴포넌트 선택 기준

| 필요한 기능 | 서버 | 클라이언트 |
|------------|:----:|:--------:|
| 데이터 fetch (DB, API) | ✅ | ⚠️ |
| 민감한 정보 접근 (API 키, 토큰) | ✅ | ❌ |
| 대용량 의존성 사용 | ✅ (번들 미포함) | ❌ (번들 증가) |
| useState / useEffect | ❌ | ✅ |
| 이벤트 핸들러 (onClick 등) | ❌ | ✅ |
| 브라우저 API (localStorage 등) | ❌ | ✅ |
| 폼 입력 / 인터랙션 | ❌ | ✅ |

**원칙:** 가능한 한 서버 컴포넌트를 사용하고, 인터랙티브 기능이 필요한 **최소 단위**만 클라이언트 컴포넌트로 분리한다.

```
Page (서버) ─── DataDisplay (서버) ─── DB 접근
     │
     └── InteractiveWidget (클라이언트) ─── useState, onClick
```

---

## 5. 체크리스트

- [ ] CSR/SSR/SSG/ISR 각각의 렌더링 시점과 장단점을 설명할 수 있는가?
- [ ] App Router의 파일 규칙(page, layout, loading, error)을 이해하는가?
- [ ] 서버 컴포넌트의 기본값 동작과 제약사항을 아는가?
- [ ] `'use client'` 경계의 의미와 규칙을 설명할 수 있는가?
- [ ] 서버/클라이언트 컴포넌트 선택 기준을 적용할 수 있는가?

---

## 면접 질문 & 답변

### Q1. SSR, SSG, ISR의 차이점과 각각 어떤 상황에서 사용하나요?

**SSR(Server-Side Rendering)**은 매 요청마다 서버에서 HTML을 생성합니다. 항상 최신 데이터를 보여줘야 하는 페이지(예: 검색 결과, 사용자별 대시보드)에 적합합니다. 단점은 매 요청마다 서버 연산이 필요해 TTFB가 느릴 수 있다는 것입니다.

**SSG(Static Site Generation)**는 빌드 시점에 HTML을 미리 생성하여 CDN에서 서빙합니다. 데이터가 거의 변하지 않는 페이지(예: 블로그 글, 문서 사이트)에 적합하며, TTFB가 가장 빠릅니다.

**ISR(Incremental Static Regeneration)**은 SSG의 장점을 유지하면서 `revalidate` 시간을 설정해 백그라운드에서 주기적으로 페이지를 재생성합니다. 정적 성능과 데이터 신선도의 균형이 필요한 경우(예: 상품 목록, 뉴스 피드)에 적합합니다.

### Q2. App Router에서 layout.tsx와 template.tsx의 차이는 무엇인가요?

`layout.tsx`는 하위 라우트 간 네비게이션 시 **리렌더링되지 않고 상태가 유지**됩니다. 공통 네비게이션, 사이드바 등 지속적으로 유지해야 하는 UI에 사용합니다.

`template.tsx`는 layout과 동일한 위치에서 동작하지만, 네비게이션마다 **새로운 인스턴스가 생성**됩니다. 즉, 매번 마운트/언마운트가 발생하여 상태가 초기화됩니다. 페이지 진입 애니메이션이나 페이지별 로깅처럼 매 네비게이션마다 초기화가 필요한 경우에 사용합니다.

### Q3. 'use client' 선언 시 해당 컴포넌트 하위의 모든 컴포넌트도 클라이언트 컴포넌트가 되나요?

`'use client'`는 **경계(boundary)**를 설정합니다. 해당 파일과 그 파일이 `import`하는 모든 모듈은 클라이언트 번들에 포함됩니다. 하지만 `children` prop으로 전달되는 서버 컴포넌트는 여전히 서버에서 렌더링됩니다. 따라서 클라이언트 컴포넌트가 서버 컴포넌트를 직접 import하는 것은 불가능하지만, 부모 서버 컴포넌트에서 서버 컴포넌트를 children으로 전달하는 **컴포지션 패턴**을 사용하면 클라이언트 컴포넌트 내부에서도 서버 컴포넌트를 활용할 수 있습니다.

---

## 핵심 질문에 대한 답변

### 서버 컴포넌트와 클라이언트 컴포넌트의 근본적 차이

서버 컴포넌트와 클라이언트 컴포넌트의 근본적 차이는 **실행 환경과 번들 포함 여부**에 있습니다.

**서버 컴포넌트**는 서버에서만 실행되며, 그 결과물(RSC Payload)만 클라이언트로 전송됩니다. JavaScript 번들에 포함되지 않으므로 번들 크기에 영향을 주지 않습니다. 서버 환경이므로 DB, 파일시스템, 환경변수 등에 직접 접근할 수 있고, 대용량 라이브러리를 사용해도 클라이언트 성능에 영향이 없습니다. 반면 `useState`, `useEffect` 같은 React 훅이나 `onClick` 같은 이벤트 핸들러, 브라우저 API는 사용할 수 없습니다.

**클라이언트 컴포넌트**는 서버에서 프리렌더링된 후 브라우저에서 **하이드레이션**되어 인터랙티브하게 동작합니다. JS 번들에 포함되므로 번들 크기에 직접 영향을 줍니다. 상태 관리, 이벤트 처리, 브라우저 API 접근 등 사용자 인터랙션을 담당합니다.

설계 원칙은 **서버 컴포넌트를 기본으로 사용하고, 인터랙티브 기능이 필요한 최소 단위만 클라이언트 컴포넌트로 분리**하는 것입니다. 이렇게 하면 JS 번들 크기를 최소화하면서도 풍부한 인터랙션을 제공할 수 있습니다.