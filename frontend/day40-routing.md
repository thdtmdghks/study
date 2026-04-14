# Day 40: SPA 라우팅 원리, History API, React Router, View Transitions API

## 핵심 질문

> **SPA에서 페이지 전환 없이 URL이 변경되는 원리는?**

브라우저의 **History API**(`pushState`/`replaceState`)를 사용하면 서버에 요청을 보내지 않고 URL만 변경할 수 있다. SPA 라우터는 이 API로 URL을 조작하고, URL 변경을 감지하여 해당하는 컴포넌트를 렌더링한다.

---

## 1. History API

### 1.1 pushState / replaceState

```javascript
// pushState: 히스토리 스택에 새 항목 추가 (뒤로가기 가능)
history.pushState(
  { page: 'about' },  // state 객체 (popstate에서 접근 가능)
  '',                  // title (대부분 브라우저에서 무시)
  '/about'             // 새 URL
);

// replaceState: 현재 항목을 교체 (뒤로가기 스택에 추가되지 않음)
history.replaceState({ page: 'home' }, '', '/home');
```

**핵심:** 두 메서드 모두 **페이지 리로드 없이** URL을 변경한다. 서버 요청이 발생하지 않는다.

### 1.2 popstate 이벤트

사용자가 **뒤로가기/앞으로가기** 버튼을 누를 때 발생한다.

```javascript
window.addEventListener('popstate', (event) => {
  console.log('현재 state:', event.state);
  console.log('현재 URL:', location.pathname);
  // URL에 맞는 컴포넌트 렌더링 로직
});
```

> `pushState`/`replaceState` 호출 시에는 popstate가 발생하지 않는다. 오직 브라우저 네비게이션(뒤로/앞으로)에서만 발생.

### 1.3 간단한 SPA 라우터 구현

```javascript
function navigate(path) {
  history.pushState(null, '', path);
  render(path);
}

function render(path) {
  const routes = {
    '/': () => '<h1>홈</h1>',
    '/about': () => '<h1>소개</h1>',
    '/contact': () => '<h1>연락처</h1>',
  };
  const content = (routes[path] || routes['/'])();
  document.getElementById('app').innerHTML = content;
}

// 뒤로가기/앞으로가기 처리
window.addEventListener('popstate', () => render(location.pathname));

// 링크 클릭 가로채기
document.addEventListener('click', (e) => {
  if (e.target.matches('a[data-link]')) {
    e.preventDefault();
    navigate(e.target.getAttribute('href'));
  }
});

// 초기 렌더링
render(location.pathname);
```

---

## 2. 해시 라우팅 vs 히스토리 라우팅

| 기준 | 해시 라우팅 | 히스토리 라우팅 |
|------|------------|----------------|
| URL 형태 | `example.com/#/about` | `example.com/about` |
| 서버 설정 | 불필요 | 모든 경로 → index.html 필요 |
| SEO | ❌ 해시 이후는 서버에 전송 안 됨 | ✅ 깔끔한 URL |
| API | `hashchange` 이벤트 | `pushState` + `popstate` |
| 사용 시점 | 서버 설정 불가능한 환경 | 대부분의 현대 SPA |

```javascript
// 해시 라우팅
window.addEventListener('hashchange', () => {
  const path = location.hash.slice(1); // '#/about' → '/about'
  render(path);
});

// 히스토리 라우팅 (서버 설정 필요)
// nginx 예시
// location / { try_files $uri /index.html; }
```

> 현대 SPA에서는 **히스토리 라우팅**이 표준이다. 서버에서 모든 경로를 index.html로 리다이렉트하는 설정만 추가하면 된다.

---

## 3. React Router v6

### 3.1 기본 사용

```tsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">홈</Link>
        <Link to="/about">소개</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 3.2 중첩 라우트 (Nested Routes)

```tsx
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="dashboard" element={<Dashboard />}>
            <Route index element={<DashboardHome />} />
            <Route path="settings" element={<Settings />} />
          </Route>
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

function Layout() {
  return (
    <div>
      <Header />
      <Outlet /> {/* 자식 라우트가 여기에 렌더링 */}
      <Footer />
    </div>
  );
}
```

`<Outlet />`은 **자식 라우트의 렌더링 위치**를 지정한다.

### 3.3 동적 라우트 (Dynamic Routes)

```tsx
<Route path="/users/:userId" element={<UserProfile />} />

function UserProfile() {
  const { userId } = useParams();
  const { data } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  });
  return <div>{data?.name}</div>;
}
```

### 3.4 loader / action (Data Router)

React Router v6.4+의 데이터 라우터를 사용하면 **라우트 레벨에서 데이터 로딩과 뮤테이션**을 처리할 수 있다.

```tsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/todos',
    element: <TodoList />,
    loader: async () => {
      const res = await fetch('/api/todos');
      return res.json();
    },
    action: async ({ request }) => {
      const formData = await request.formData();
      await fetch('/api/todos', {
        method: 'POST',
        body: JSON.stringify({ text: formData.get('text') }),
      });
      return null; // loader가 자동으로 재실행됨
    },
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

```tsx
import { useLoaderData, Form } from 'react-router-dom';

function TodoList() {
  const todos = useLoaderData(); // loader의 반환값

  return (
    <>
      <ul>{todos.map((t) => <li key={t.id}>{t.text}</li>)}</ul>
      <Form method="post">
        <input name="text" />
        <button type="submit">추가</button>
      </Form>
    </>
  );
}
```

> loader/action 패턴은 Remix에서 영감을 받았다. TanStack Query와 함께 사용할 때는 loader에서 `queryClient.ensureQueryData()`를 호출하는 패턴이 일반적이다.

### 3.5 보호된 라우트 (Protected Routes)

```tsx
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  return children;
}

// 사용
<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

로그인 후 원래 페이지로 돌아가기:

```tsx
function LoginPage() {
  const location = useLocation();
  const navigate = useNavigate();
  const from = location.state?.from?.pathname || '/';

  const handleLogin = async () => {
    await login();
    navigate(from, { replace: true });
  };
  // ...
}
```

### 3.6 유용한 훅 정리

| 훅 | 용도 |
|----|------|
| `useNavigate()` | 프로그래밍 방식 네비게이션 |
| `useParams()` | URL 파라미터 접근 |
| `useSearchParams()` | 쿼리스트링 읽기/쓰기 |
| `useLocation()` | 현재 location 객체 |
| `useMatch(pattern)` | 현재 URL이 패턴과 일치하는지 확인 |

---

## 4. View Transitions API

### 4.1 개념

View Transitions API는 **DOM 변경 시 부드러운 전환 애니메이션**을 브라우저 네이티브로 제공한다. 기존에는 복잡한 CSS/JS 애니메이션이 필요했던 페이지 전환 효과를 간단하게 구현할 수 있다.

### 4.2 기본 사용법

```javascript
// 기본 사용: DOM 변경을 콜백으로 감싸기
document.startViewTransition(() => {
  // DOM 변경 로직
  document.getElementById('app').innerHTML = newContent;
});
```

동작 원리:
1. 현재 화면의 **스냅샷(old)** 캡처
2. 콜백 실행하여 DOM 변경
3. 새 화면의 **스냅샷(new)** 캡처
4. old → new로 **크로스페이드 애니메이션** 실행

### 4.3 CSS로 전환 커스터마이징

```css
/* 기본 크로스페이드 커스터마이징 */
::view-transition-old(root) {
  animation: fade-out 0.3s ease-out;
}

::view-transition-new(root) {
  animation: fade-in 0.3s ease-in;
}

/* 슬라이드 전환 */
@keyframes slide-out { to { transform: translateX(-100%); } }
@keyframes slide-in { from { transform: translateX(100%); } }

::view-transition-old(root) { animation: slide-out 0.3s ease; }
::view-transition-new(root) { animation: slide-in 0.3s ease; }
```

### 4.4 개별 요소 전환 (view-transition-name)

특정 요소에 이름을 부여하면 **해당 요소만 독립적으로 전환**된다.

```css
.hero-image {
  view-transition-name: hero;
}

/* hero 요소의 전환 애니메이션 커스터마이징 */
::view-transition-old(hero) {
  animation: scale-down 0.3s ease;
}
::view-transition-new(hero) {
  animation: scale-up 0.3s ease;
}
```

> `view-transition-name`은 페이지 내에서 **고유해야** 한다. 동일한 이름이 두 개 이상 있으면 전환이 실패한다.

### 4.5 React 통합

React 18에서는 `flushSync`와 함께 사용한다:

```tsx
import { flushSync } from 'react-dom';
import { useNavigate } from 'react-router-dom';

function useViewTransitionNavigate() {
  const navigate = useNavigate();

  return (to: string) => {
    if (!document.startViewTransition) {
      navigate(to);
      return;
    }
    document.startViewTransition(() => {
      flushSync(() => navigate(to));
    });
  };
}

// 사용
function NavLink({ to, children }) {
  const navigateWithTransition = useViewTransitionNavigate();
  return <button onClick={() => navigateWithTransition(to)}>{children}</button>;
}
```

React Router v6.10+에서는 내장 지원:

```tsx
import { Link, useNavigate } from 'react-router-dom';

// Link에 viewTransition prop 추가
<Link to="/about" viewTransition>소개</Link>

// useNavigate에서도 사용 가능
const navigate = useNavigate();
navigate('/about', { viewTransition: true });
```

```tsx
// NavLink에서 전환 상태 감지
import { NavLink } from 'react-router-dom';

<NavLink to="/about" viewTransition>
  {({ isTransitioning }) => (
    <span style={{ viewTransitionName: isTransitioning ? 'nav-link' : '' }}>
      소개
    </span>
  )}
</NavLink>
```

### 4.6 브라우저 지원 및 폴백

```typescript
// 기능 감지
if (document.startViewTransition) {
  document.startViewTransition(() => updateDOM());
} else {
  updateDOM(); // 폴백: 애니메이션 없이 즉시 전환
}
```

> 2024년 기준 Chrome, Edge에서 지원. Safari, Firefox는 점진적 지원 중. 프로그레시브 인핸스먼트로 적용하는 것이 권장된다.

---

## 5. 라우팅 아키텍처 실전 패턴

```tsx
const router = createBrowserRouter([
  {
    element: <RootLayout />,
    errorElement: <GlobalError />,
    children: [
      // 공개 라우트
      { path: '/login', element: <Login /> },

      // 보호된 라우트
      {
        element: <ProtectedRoute />,
        children: [
          { path: '/', element: <Home /> },
          {
            path: '/dashboard',
            element: <DashboardLayout />,
            children: [
              { index: true, element: <DashboardHome /> },
              { path: 'settings', element: <Settings /> },
            ],
          },
        ],
      },

      // 404
      { path: '*', element: <NotFound /> },
    ],
  },
]);
```

---

## 핵심 요약

1. **History API**: `pushState`/`replaceState`로 페이지 리로드 없이 URL 변경, `popstate`로 뒤로가기 감지
2. **히스토리 라우팅**이 현대 SPA 표준 (서버에서 모든 경로 → index.html 설정 필요)
3. **React Router v6**: 중첩 라우트(`Outlet`), 동적 라우트(`useParams`), loader/action 패턴
4. **보호된 라우트**: `Navigate` 컴포넌트로 리다이렉트, `location.state`로 원래 경로 보존
5. **View Transitions API**: 브라우저 네이티브 페이지 전환 애니메이션, 프로그레시브 인핸스먼트로 적용

---

## 면접 질문 & 답변

### Q1. History API의 pushState와 replaceState의 차이, 그리고 popstate 이벤트는 언제 발생하나요?

**A.** `pushState`는 히스토리 스택에 새 항목을 추가하여 뒤로가기가 가능하고, `replaceState`는 현재 항목을 교체하여 뒤로가기 스택에 추가되지 않습니다. 예를 들어 로그인 후 리다이렉트 시 `replaceState`를 사용하면 뒤로가기로 로그인 페이지에 돌아가지 않습니다. `popstate` 이벤트는 **브라우저의 뒤로가기/앞으로가기 버튼**을 누를 때만 발생하며, `pushState`/`replaceState` 호출 시에는 발생하지 않습니다. SPA 라우터는 이 점을 고려하여 프로그래밍 방식 네비게이션 시 별도로 렌더링을 트리거합니다.

### Q2. React Router에서 중첩 라우트(Nested Routes)와 Outlet의 역할을 설명해주세요.

**A.** 중첩 라우트는 부모 라우트 안에 자식 라우트를 정의하여 **레이아웃을 공유**하는 패턴입니다. 부모 컴포넌트에서 `<Outlet />`을 배치하면 현재 URL에 매칭되는 자식 라우트가 그 위치에 렌더링됩니다. 예를 들어 `/dashboard` 레이아웃(사이드바+헤더) 안에 `/dashboard/settings`, `/dashboard/profile` 등이 Outlet 위치에 교체되며 렌더링됩니다. 이를 통해 공통 레이아웃 코드를 중복 없이 재사용할 수 있습니다.

### Q3. 보호된 라우트(Protected Route)는 어떻게 구현하고, 로그인 후 원래 페이지로 돌아가는 방법은?

**A.** ProtectedRoute 컴포넌트에서 인증 상태를 확인하고, 미인증 시 `<Navigate to="/login" state={{ from: location }} replace />`로 리다이렉트합니다. `state`에 현재 location을 저장하는 것이 핵심입니다. 로그인 페이지에서 `useLocation().state?.from?.pathname`으로 원래 경로를 꺼내고, 로그인 성공 후 `navigate(from, { replace: true })`로 돌아갑니다. `replace`를 사용하여 로그인 페이지가 히스토리에 남지 않게 합니다.

---

## 핵심 질문에 대한 답변

### SPA에서 URL 변경 원리

전통적인 웹에서 URL이 변경되면 브라우저가 서버에 새 HTML을 요청하고 전체 페이지를 다시 로드합니다. SPA에서는 **History API**를 사용하여 이 동작을 가로챕니다.

**History API의 핵심 메커니즘**
`history.pushState(state, title, url)`을 호출하면 브라우저 주소창의 URL이 변경되고 히스토리 스택에 새 항목이 추가되지만, **서버에 요청을 보내지 않습니다**. 브라우저는 단순히 URL을 기록만 할 뿐, 페이지 리로드를 수행하지 않습니다. 이것이 SPA 라우팅의 핵심 원리입니다.

**SPA 라우터의 동작 흐름**
1. 사용자가 링크를 클릭하면 `<a>` 태그의 기본 동작(서버 요청)을 `e.preventDefault()`로 차단합니다.
2. `history.pushState()`로 URL만 변경합니다.
3. 라우터가 변경된 URL을 파싱하여 매칭되는 컴포넌트를 찾습니다.
4. 해당 컴포넌트를 렌더링합니다.
5. 사용자가 뒤로가기를 누르면 `popstate` 이벤트가 발생하고, 라우터가 이전 URL에 맞는 컴포넌트를 다시 렌더링합니다.

**서버 설정의 필요성**
히스토리 라우팅에서 사용자가 `/about`에서 새로고침하면 브라우저가 서버에 `/about`을 요청합니다. SPA는 단일 HTML 파일이므로 서버에 `/about` 경로가 존재하지 않아 404가 발생합니다. 이를 방지하기 위해 서버에서 모든 경로를 `index.html`로 리다이렉트하는 설정(nginx: `try_files $uri /index.html`)이 필수입니다. 해시 라우팅(`/#/about`)은 해시 이후가 서버에 전송되지 않으므로 이 설정이 불필요하지만, SEO와 URL 가독성 면에서 히스토리 라우팅이 표준입니다.
