# Day 33: React Suspense, Error Boundary, 에러 전략 통합

## 핵심 질문
> React에서 네트워크/런타임/렌더링 에러를 통합적으로 처리하는 전략은?

**답변:** Error Boundary로 렌더링 에러를 포착하고, Suspense로 비동기 로딩 상태를 선언적으로 관리하며, 전역 에러 핸들러(window.onerror, unhandledrejection)와 Sentry 같은 모니터링 도구를 결합하여 모든 에러 유형을 계층적으로 처리한다.

---

## 1. React Suspense

### 1-1. 기본 개념

Suspense는 컴포넌트가 렌더링에 필요한 데이터가 아직 준비되지 않았을 때 **fallback UI를 선언적으로** 보여주는 메커니즘이다.

```tsx
import { Suspense } from 'react';

function App() {
  return (
    <Suspense fallback={<div>로딩 중...</div>}>
      <UserProfile />
    </Suspense>
  );
}
```

### 1-2. 데이터 페칭 통합

React 18+에서는 Suspense를 데이터 페칭과 통합할 수 있다. 핵심은 **Promise를 throw**하는 패턴이다.

```tsx
// 간단한 Suspense 호환 래퍼
function wrapPromise<T>(promise: Promise<T>) {
  let status = 'pending';
  let result: T;
  const suspender = promise.then(
    (r) => { status = 'success'; result = r; },
    (e) => { status = 'error'; result = e; }
  );
  return {
    read(): T {
      if (status === 'pending') throw suspender;
      if (status === 'error') throw result;
      return result;
    },
  };
}

const userResource = wrapPromise(fetchUser(1));

function UserProfile() {
  const user = userResource.read(); // 준비 안 되면 suspend
  return <div>{user.name}</div>;
}
```

### 1-3. 중첩 Suspense

Suspense를 중첩하면 **독립적인 로딩 상태**를 세밀하게 제어할 수 있다.

```tsx
function Dashboard() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Header />
      <Suspense fallback={<ChartSkeleton />}>
        <Chart />
      </Suspense>
      <Suspense fallback={<TableSkeleton />}>
        <DataTable />
      </Suspense>
    </Suspense>
  );
}
```

- 외부 Suspense: 전체 페이지 로딩
- 내부 Suspense: 개별 섹션 독립 로딩 → 먼저 준비된 컴포넌트부터 표시

### 1-4. Suspense 주의사항

| 항목 | 설명 |
|------|------|
| fallback 깜빡임 | `startTransition`으로 감싸면 기존 UI 유지 가능 |
| SSR 지원 | React 18의 Streaming SSR과 연동 |
| 데이터 페칭 라이브러리 | TanStack Query, SWR 등이 Suspense 모드 지원 |

---

## 2. Error Boundary

### 2-1. 기본 구현

Error Boundary는 **클래스 컴포넌트**로만 구현 가능하다 (React 19 이전 기준).

```tsx
import { Component, ReactNode } from 'react';

interface Props {
  fallback: ReactNode;
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('ErrorBoundary caught:', error, errorInfo.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}
```

### 2-2. getDerivedStateFromError vs componentDidCatch

| 메서드 | 용도 | 호출 시점 |
|--------|------|-----------|
| `getDerivedStateFromError` | fallback UI 렌더링을 위한 상태 업데이트 | 렌더 단계 |
| `componentDidCatch` | 에러 로깅, 사이드 이펙트 | 커밋 단계 |

### 2-3. 복구 전략

```tsx
class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Sentry 등 외부 서비스에 보고
    logErrorToService(error, info.componentStack);
  }

  handleRetry = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <p>문제가 발생했습니다: {this.state.error?.message}</p>
          <button onClick={this.handleRetry}>다시 시도</button>
        </div>
      );
    }
    return this.props.children;
  }
}
```

### 2-4. Error Boundary가 잡지 못하는 에러

- 이벤트 핸들러 내부 에러 → `try/catch`로 직접 처리
- 비동기 코드 (setTimeout, Promise) → 전역 핸들러 필요
- SSR 에러
- Error Boundary 자체의 에러

---

## 3. 에러 유형별 처리 전략

### 3-1. 네트워크 에러

```tsx
async function fetchWithErrorHandling(url: string) {
  try {
    const res = await fetch(url);
    if (!res.ok) {
      throw new HttpError(res.status, `HTTP ${res.status}`);
    }
    return await res.json();
  } catch (error) {
    if (error instanceof TypeError) {
      // 네트워크 연결 실패
      throw new NetworkError('네트워크 연결을 확인해주세요');
    }
    throw error;
  }
}

class HttpError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

class NetworkError extends Error {}
```

### 3-2. 런타임 에러

```tsx
// 전역 에러 핸들러
window.addEventListener('error', (event) => {
  console.error('전역 에러:', event.error);
});

window.addEventListener('unhandledrejection', (event) => {
  console.error('미처리 Promise 거부:', event.reason);
});
```

### 3-3. 렌더링 에러

Error Boundary로 처리. 계층적으로 배치하여 영향 범위를 최소화한다.

```tsx
function App() {
  return (
    <ErrorBoundary fallback={<p>앱 전체 오류</p>}>
      <Layout>
        <ErrorBoundary fallback={<p>사이드바 오류</p>}>
          <Sidebar />
        </ErrorBoundary>
        <ErrorBoundary fallback={<p>콘텐츠 오류</p>}>
          <Suspense fallback={<Spinner />}>
            <MainContent />
          </Suspense>
        </ErrorBoundary>
      </Layout>
    </ErrorBoundary>
  );
}
```

### 3-4. 통합 에러 처리 아키텍처

```
┌─────────────────────────────────────────┐
│           전역 에러 핸들러               │
│  (window.onerror, unhandledrejection)   │
├─────────────────────────────────────────┤
│         앱 레벨 Error Boundary           │
├──────────────┬──────────────────────────┤
│ 섹션 Error   │   섹션 Error Boundary    │
│ Boundary     │   + Suspense             │
├──────────────┴──────────────────────────┤
│    컴포넌트 레벨 try/catch (이벤트)      │
├─────────────────────────────────────────┤
│         Sentry (모든 레벨 수집)          │
└─────────────────────────────────────────┘
```

---

## 4. Sentry 설정

### 4-1. 설치 및 초기화

```bash
npm install @sentry/react
```

```tsx
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: '<SENTRY_DSN>',
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
  integrations: [Sentry.browserTracingIntegration()],
});
```

### 4-2. Error Boundary 통합

Sentry는 자체 Error Boundary 컴포넌트를 제공한다.

```tsx
import * as Sentry from '@sentry/react';

function App() {
  return (
    <Sentry.ErrorBoundary
      fallback={({ error, resetError }) => (
        <div>
          <p>오류 발생: {error.message}</p>
          <button onClick={resetError}>다시 시도</button>
        </div>
      )}
    >
      <MainApp />
    </Sentry.ErrorBoundary>
  );
}
```

### 4-3. Breadcrumbs

Breadcrumbs는 에러 발생 전 사용자 행동을 추적하는 기록이다.

```tsx
// 자동 수집: 클릭, 네비게이션, 콘솔, XHR 등

// 수동 breadcrumb 추가
Sentry.addBreadcrumb({
  category: 'user-action',
  message: '결제 버튼 클릭',
  level: 'info',
});
```

### 4-4. 추가 컨텍스트 설정

```tsx
// 사용자 정보
Sentry.setUser({ id: '123', email: '<email>' });

// 태그
Sentry.setTag('page', 'checkout');

// 수동 에러 보고
Sentry.captureException(new Error('수동 보고 에러'));
```

---

## 5. Structured Logging 개념

Structured Logging은 로그를 **구조화된 데이터(JSON 등)**로 기록하여 검색·분석을 용이하게 하는 방식이다.

```tsx
// ❌ 비구조화 로그
console.error('사용자 123이 결제 중 에러 발생');

// ✅ 구조화 로그
function logError(error: Error, context: Record<string, unknown>) {
  const logEntry = {
    timestamp: new Date().toISOString(),
    level: 'error',
    message: error.message,
    stack: error.stack,
    ...context,
  };
  console.error(JSON.stringify(logEntry));
  Sentry.captureException(error, { extra: context });
}

// 사용
logError(error, { userId: '123', action: 'payment', amount: 50000 });
```

**장점:**
- 로그 검색/필터링 용이
- 모니터링 도구와 연동 간편
- 에러 패턴 분석 가능

---

## 체크리스트

- [ ] Suspense의 fallback과 중첩 패턴을 설명할 수 있다
- [ ] Error Boundary를 직접 구현할 수 있다
- [ ] Error Boundary가 잡지 못하는 에러 유형을 알고 있다
- [ ] 네트워크/런타임/렌더링 에러의 처리 전략을 구분할 수 있다
- [ ] Sentry 초기화 및 Error Boundary 통합을 설정할 수 있다
- [ ] Structured Logging의 필요성을 설명할 수 있다

---

## 면접 질문 & 답변

### Q1. Suspense의 동작 원리를 설명해주세요. 내부적으로 어떻게 fallback을 보여주나요?

**A.** Suspense는 자식 컴포넌트가 렌더링 중 **Promise를 throw**하면 이를 가장 가까운 Suspense 경계가 포착하여 fallback UI를 렌더링합니다. Promise가 resolve되면 해당 컴포넌트를 다시 렌더링하여 실제 데이터를 표시합니다. 중첩 Suspense를 사용하면 각 섹션이 독립적으로 로딩 상태를 관리할 수 있고, `startTransition`으로 감싸면 fallback 대신 기존 UI를 유지하면서 백그라운드에서 새 콘텐츠를 준비할 수 있습니다.

### Q2. Error Boundary가 잡지 못하는 에러 유형은 무엇이고, 어떻게 처리하나요?

**A.** Error Boundary는 **이벤트 핸들러 내부 에러**, **비동기 코드(setTimeout, Promise)**, **SSR 에러**, **Error Boundary 자체의 에러**를 잡지 못합니다. 이벤트 핸들러 에러는 `try/catch`로 직접 처리하고, 비동기 에러는 `window.addEventListener('unhandledrejection')`과 같은 전역 핸들러로 포착합니다. 모든 레벨의 에러를 Sentry 같은 모니터링 도구로 수집하여 누락 없이 추적하는 것이 실전 전략입니다.

### Q3. Error Boundary에서 에러 복구(retry)는 어떻게 구현하나요?

**A.** Error Boundary의 state를 `{ hasError: false, error: null }`로 리셋하는 `handleRetry` 메서드를 만들고, fallback UI에 "다시 시도" 버튼을 배치합니다. 버튼 클릭 시 state가 초기화되면 자식 컴포넌트가 다시 렌더링을 시도합니다. 추가로 `key` prop을 변경하여 Error Boundary를 강제로 리마운트하는 방법도 있으며, Sentry의 `ErrorBoundary`는 `resetError` 콜백을 기본 제공합니다.

---

## 핵심 질문에 대한 답변

### React 에러 통합 처리 전략

React 애플리케이션의 에러는 크게 **렌더링 에러**, **이벤트 핸들러 에러**, **비동기 에러(네트워크/타이머)** 세 가지로 분류되며, 각각 다른 메커니즘으로 처리해야 합니다.

**1단계 — 렌더링 에러: Error Boundary 계층화**
Error Boundary를 앱 전체, 섹션, 개별 위젯 수준으로 계층적으로 배치합니다. 가장 가까운 Error Boundary가 에러를 포착하므로, 위젯 하나의 에러가 전체 페이지를 무너뜨리지 않습니다. Suspense와 결합하면 로딩과 에러 상태를 선언적으로 관리할 수 있습니다.

**2단계 — 이벤트 핸들러 에러: try/catch**
onClick, onSubmit 등 이벤트 핸들러 내부의 에러는 Error Boundary가 잡지 못하므로 `try/catch`로 직접 처리합니다. 에러 발생 시 사용자에게 토스트 알림을 보여주고, 에러 정보를 모니터링 서비스에 전송합니다.

**3단계 — 비동기/전역 에러: 전역 핸들러**
`window.onerror`와 `window.addEventListener('unhandledrejection')`으로 어디서도 잡히지 않은 에러를 최종 포착합니다. 네트워크 에러는 fetch 래퍼에서 `response.ok` 검증과 커스텀 에러 클래스(HttpError, NetworkError)로 분류합니다.

**4단계 — 모니터링: Sentry 통합**
모든 레벨의 에러를 Sentry로 수집합니다. `Sentry.ErrorBoundary`로 렌더링 에러를 자동 보고하고, Breadcrumbs로 에러 발생 전 사용자 행동을 추적하며, Structured Logging으로 에러 컨텍스트(userId, action, timestamp)를 구조화하여 디버깅 효율을 높입니다.
