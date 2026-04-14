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
