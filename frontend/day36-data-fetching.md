# Day 36: 데이터 페칭 — fetch 심화, AbortController, 인터셉터, REST vs GraphQL 비교

## 핵심 질문
> fetch API에서 에러 처리 시 주의해야 할 점은?

**답변:** `fetch`는 네트워크 에러(연결 실패)에서만 Promise를 reject하고, HTTP 에러 상태(4xx, 5xx)에서는 reject하지 않는다. 따라서 `response.ok`를 반드시 확인해야 하며, 타임아웃도 기본 제공되지 않으므로 `AbortController`로 직접 구현해야 한다.

---

## 1. fetch 심화

### 1-1. fetch의 에러 처리 함정

```tsx
// ❌ 흔한 실수: HTTP 에러를 놓침
try {
  const res = await fetch('/api/users');
  const data = await res.json(); // 404여도 여기 도달
} catch (error) {
  // 네트워크 완전 실패 시에만 여기 도달
}

// ✅ 올바른 처리
async function safeFetch<T>(url: string, options?: RequestInit): Promise<T> {
  const res = await fetch(url, options);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status}: ${res.statusText}`);
  }
  return res.json();
}
```

### 1-2. 요청 인터셉터 패턴

axios의 인터셉터와 유사한 패턴을 fetch로 구현할 수 있다.

```tsx
type Interceptor = (config: RequestInit) => RequestInit;
type ResponseInterceptor = (response: Response) => Response | Promise<Response>;

class FetchClient {
  private baseURL: string;
  private requestInterceptors: Interceptor[] = [];
  private responseInterceptors: ResponseInterceptor[] = [];

  constructor(baseURL: string) {
    this.baseURL = baseURL;
  }

  onRequest(fn: Interceptor) {
    this.requestInterceptors.push(fn);
  }

  onResponse(fn: ResponseInterceptor) {
    this.responseInterceptors.push(fn);
  }

  async request<T>(url: string, options: RequestInit = {}): Promise<T> {
    // 요청 인터셉터 적용
    let config = { ...options };
    for (const interceptor of this.requestInterceptors) {
      config = interceptor(config);
    }

    let response = await fetch(`${this.baseURL}${url}`, config);

    // 응답 인터셉터 적용
    for (const interceptor of this.responseInterceptors) {
      response = await interceptor(response);
    }

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    return response.json();
  }
}

// 사용
const api = new FetchClient('https://api.example.com');

api.onRequest((config) => ({
  ...config,
  headers: {
    ...config.headers,
    Authorization: `Bearer ${getToken()}`,
  },
}));

api.onResponse(async (response) => {
  if (response.status === 401) {
    await refreshToken();
    // 재시도 로직
  }
  return response;
});
```

### 1-3. 타임아웃 구현

```tsx
async function fetchWithTimeout<T>(
  url: string,
  options: RequestInit = {},
  timeout = 5000
): Promise<T> {
  const controller = new AbortController();
  const id = setTimeout(() => controller.abort(), timeout);

  try {
    const res = await fetch(url, { ...options, signal: controller.signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } finally {
    clearTimeout(id);
  }
}
```

### 1-4. 재시도 로직

```tsx
async function fetchWithRetry<T>(
  url: string,
  options: RequestInit = {},
  maxRetries = 3
): Promise<T> {
  for (let i = 0; i <= maxRetries; i++) {
    try {
      const res = await fetch(url, options);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return await res.json();
    } catch (error) {
      if (i === maxRetries) throw error;
      await new Promise((r) => setTimeout(r, 1000 * 2 ** i)); // 지수 백오프
    }
  }
  throw new Error('Unreachable');
}
```

---

## 2. AbortController

### 2-1. 기본 사용법

```tsx
const controller = new AbortController();

fetch('/api/data', { signal: controller.signal })
  .then((res) => res.json())
  .catch((err) => {
    if (err.name === 'AbortError') {
      console.log('요청이 취소되었습니다');
    }
  });

// 요청 취소
controller.abort();
```

### 2-2. 컴포넌트 언마운트 시 요청 취소

언마운트된 컴포넌트에서 상태를 업데이트하면 메모리 누수가 발생할 수 있다.

```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        const res = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        const data = await res.json();
        setUser(data);
      } catch (err) {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        console.error(err);
      }
    }

    loadUser();
    return () => controller.abort(); // 클린업에서 취소
  }, [userId]);

  return user ? <div>{user.name}</div> : <div>로딩 중...</div>;
}
```

### 2-3. 경쟁 조건(Race Condition) 방지

userId가 빠르게 변경되면 이전 요청의 응답이 나중에 도착하여 잘못된 데이터를 표시할 수 있다.

```
시간 →
요청 A (userId=1) ──────────────────────▶ 응답 A (느림)
요청 B (userId=2) ──────▶ 응답 B (빠름)

결과: 응답 B가 먼저 도착 → setUser(B) → 응답 A 도착 → setUser(A) ❌
```

AbortController로 해결:

```tsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/users/${userId}`, { signal: controller.signal })
    .then((res) => res.json())
    .then(setUser)
    .catch((err) => {
      if (err.name !== 'AbortError') console.error(err);
    });

  return () => controller.abort(); // userId 변경 시 이전 요청 취소
}, [userId]);
```

`userId`가 변경되면 이전 effect의 클린업이 실행되어 이전 요청이 취소되므로, 항상 최신 요청의 응답만 반영된다.

### 2-4. AbortSignal.timeout (모던 API)

```tsx
// 별도 AbortController 없이 타임아웃 설정
const res = await fetch('/api/data', {
  signal: AbortSignal.timeout(5000), // 5초 타임아웃
});
```

---

## 3. REST vs GraphQL 비교

### 3-1. 기본 비교

| 항목 | REST | GraphQL |
|------|------|---------|
| 엔드포인트 | 리소스별 다수 (`/users`, `/posts`) | 단일 (`/graphql`) |
| 데이터 형태 | 서버가 결정 | 클라이언트가 쿼리로 지정 |
| Over-fetching | 발생 가능 | 필요한 필드만 요청 |
| Under-fetching | 여러 엔드포인트 호출 필요 | 한 번의 쿼리로 해결 |
| 캐싱 | HTTP 캐싱 자연스러움 | 별도 캐싱 전략 필요 |
| 학습 곡선 | 낮음 | 상대적으로 높음 |

### 3-2. Over-fetching 문제

```
REST: GET /api/users/1
응답: { id, name, email, address, phone, avatar, bio, ... }
→ 이름만 필요한데 모든 필드를 받음 (Over-fetching)
```

```graphql
# GraphQL: 필요한 필드만 요청
query {
  user(id: 1) {
    name
  }
}
# 응답: { "data": { "user": { "name": "홍길동" } } }
```

### 3-3. Under-fetching 문제

```
REST: 사용자 + 게시글 + 댓글이 필요한 경우
1. GET /api/users/1
2. GET /api/users/1/posts
3. GET /api/posts/5/comments
→ 3번의 요청 필요 (Under-fetching)
```

```graphql
# GraphQL: 한 번의 요청으로 해결
query {
  user(id: 1) {
    name
    posts {
      title
      comments {
        content
      }
    }
  }
}
```

### 3-4. 프론트엔드 관점에서의 선택 기준

| 상황 | 추천 |
|------|------|
| 단순한 CRUD API | REST |
| 다양한 화면에서 다른 데이터 조합 필요 | GraphQL |
| HTTP 캐싱이 중요 | REST |
| 모바일 등 대역폭 제한 환경 | GraphQL |
| 빠른 프로토타이핑 | REST |
| 복잡한 관계형 데이터 | GraphQL |

### 3-5. 프론트엔드에서의 GraphQL 사용 예시 (비교 수준)

```tsx
// REST
const user = await fetch('/api/users/1').then((r) => r.json());
const posts = await fetch(`/api/users/1/posts`).then((r) => r.json());

// GraphQL (fetch 기반)
const res = await fetch('/graphql', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: `
      query GetUser($id: ID!) {
        user(id: $id) {
          name
          posts { title }
        }
      }
    `,
    variables: { id: '1' },
  }),
});
const { data } = await res.json();
```

---

## 4. 종합: 실전 fetch 유틸리티

위에서 다룬 개념들을 통합한 실전 패턴:

```tsx
class ApiClient {
  private baseURL: string;

  constructor(baseURL: string) {
    this.baseURL = baseURL;
  }

  async request<T>(
    url: string,
    options: RequestInit & { timeout?: number; retries?: number } = {}
  ): Promise<T> {
    const { timeout = 5000, retries = 0, ...fetchOptions } = options;

    // 인증 헤더 추가
    const headers = new Headers(fetchOptions.headers);
    const token = getToken();
    if (token) headers.set('Authorization', `Bearer ${token}`);

    // 타임아웃 + 취소 지원
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeout);

    // 외부 signal과 결합
    if (fetchOptions.signal) {
      fetchOptions.signal.addEventListener('abort', () => controller.abort());
    }

    try {
      const res = await fetch(`${this.baseURL}${url}`, {
        ...fetchOptions,
        headers,
        signal: controller.signal,
      });

      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return await res.json();
    } catch (error) {
      if (retries > 0 && !(error instanceof DOMException)) {
        await new Promise((r) => setTimeout(r, 1000));
        return this.request(url, { ...options, retries: retries - 1 });
      }
      throw error;
    } finally {
      clearTimeout(timeoutId);
    }
  }
}

// 사용
const api = new ApiClient('https://api.example.com');
const users = await api.request<User[]>('/users', { timeout: 3000, retries: 2 });
```

---

## 체크리스트

- [ ] fetch가 HTTP 에러에서 reject하지 않는다는 점을 알고 있다
- [ ] 인터셉터 패턴을 fetch로 구현할 수 있다
- [ ] AbortController로 요청 취소를 구현할 수 있다
- [ ] 컴포넌트 언마운트 시 요청 취소의 필요성을 설명할 수 있다
- [ ] 경쟁 조건이 무엇이고 어떻게 방지하는지 설명할 수 있다
- [ ] REST와 GraphQL의 Over/Under-fetching 차이를 비교할 수 있다

---

## 면접 질문 & 답변

### Q1. AbortController를 React에서 사용해야 하는 이유와 구현 방법을 설명해주세요.

**A.** 두 가지 핵심 이유가 있습니다. 첫째, **메모리 누수 방지** — 컴포넌트가 언마운트된 후 fetch 응답이 도착하면 존재하지 않는 컴포넌트의 setState를 호출하게 됩니다. useEffect의 클린업에서 `controller.abort()`를 호출하면 이를 방지합니다. 둘째, **경쟁 조건(race condition) 방지** — 의존성(예: userId)이 빠르게 변경될 때 이전 요청의 느린 응답이 최신 응답을 덮어쓸 수 있습니다. 클린업에서 이전 요청을 abort하면 항상 최신 요청의 응답만 반영됩니다.

### Q2. fetch에서 경쟁 조건(race condition)이 발생하는 시나리오와 해결 방법은?

**A.** userId가 1→2로 빠르게 변경될 때, 요청 A(userId=1)가 요청 B(userId=2)보다 늦게 응답하면 `setUser(B)` 후 `setUser(A)`가 실행되어 userId=2인데 userId=1의 데이터가 표시됩니다. 해결 방법은 useEffect에서 AbortController를 생성하고 클린업에서 abort하는 것입니다. userId가 변경되면 이전 effect의 클린업이 실행되어 이전 요청이 취소되므로, 항상 최신 요청만 유효합니다. catch에서 `AbortError`는 무시하도록 처리합니다.

### Q3. fetch 기반 인터셉터 패턴은 어떤 상황에서 필요하고, 어떻게 구현하나요?

**A.** 모든 요청에 인증 토큰을 추가하거나, 401 응답 시 토큰 갱신 후 재시도하거나, 공통 에러 처리를 적용할 때 필요합니다. FetchClient 클래스에 `requestInterceptors`와 `responseInterceptors` 배열을 두고, 요청 전/후에 순차적으로 실행합니다. 요청 인터셉터에서 Authorization 헤더를 주입하고, 응답 인터셉터에서 401 감지 시 refreshToken 후 재시도하는 패턴이 대표적입니다. axios의 인터셉터와 동일한 개념을 fetch 네이티브로 구현하는 것입니다.

---

## 핵심 질문에 대한 답변

### fetch API 에러 처리 주의점

fetch API의 에러 처리에서 가장 중요한 주의점은 **fetch가 HTTP 에러 상태(4xx, 5xx)에서 Promise를 reject하지 않는다**는 것입니다.

**1. HTTP 에러 미감지 문제**
`fetch`는 네트워크 연결 자체가 실패한 경우(DNS 실패, 서버 다운 등)에만 reject합니다. 서버가 404나 500을 응답해도 Promise는 정상적으로 resolve됩니다. 따라서 `response.ok` 또는 `response.status`를 반드시 확인해야 합니다. 이를 놓치면 에러 응답의 body를 정상 데이터로 파싱하려다 예상치 못한 버그가 발생합니다.

**2. 타임아웃 미지원**
fetch는 기본적으로 타임아웃을 제공하지 않아 서버가 응답하지 않으면 무한히 대기합니다. `AbortController`와 `setTimeout`을 조합하거나, 모던 브라우저에서는 `AbortSignal.timeout(ms)`을 사용하여 직접 구현해야 합니다.

**3. 에러 타입 구분 부재**
fetch의 catch에서 잡히는 에러는 네트워크 에러(TypeError)와 abort 에러(DOMException)가 혼재합니다. `error.name === 'AbortError'`로 취소를 구분하고, `error instanceof TypeError`로 네트워크 에러를 구분하며, 커스텀 에러 클래스(HttpError, NetworkError)를 만들어 HTTP 상태 코드별 처리를 체계화해야 합니다.

**4. 재시도 로직 부재**
일시적 네트워크 장애에 대한 재시도 메커니즘이 없으므로, 지수 백오프(exponential backoff) 패턴으로 직접 구현해야 합니다. 멱등성이 보장되는 GET 요청에만 자동 재시도를 적용하고, POST 등 변경 요청은 신중하게 처리해야 합니다.

이러한 한계들 때문에 실무에서는 fetch를 래핑한 유틸리티 클래스를 만들거나, TanStack Query 같은 라이브러리로 에러 처리·재시도·캐싱을 위임하는 것이 일반적입니다.
