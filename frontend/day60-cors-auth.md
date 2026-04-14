# Day 60: 보안 — CORS 실전, 쿠키 세션 vs JWT, OAuth 플로우, 프론트엔드 인증 패턴

> 📎 CS Day 66 (인증/인가) 연결

## 핵심 질문
> **프론트엔드에서 토큰을 안전하게 저장하는 방법은?**

HttpOnly + Secure + SameSite 쿠키에 저장하는 것이 가장 안전하다. JavaScript에서 접근할 수 없어 XSS로 탈취가 불가능하고, SameSite 속성으로 CSRF도 방어된다. localStorage는 XSS에 취약하고, 메모리 저장은 새로고침 시 유실되므로 리프레시 토큰은 반드시 HttpOnly 쿠키에 저장해야 한다.

---

## 1. CORS 실전

### CORS란?

브라우저의 동일 출처 정책(Same-Origin Policy)을 우회하여 다른 출처의 리소스에 접근할 수 있게 하는 메커니즘.

```
출처(Origin) = 프로토콜 + 호스트 + 포트
https://example.com:443 ≠ https://api.example.com:443  (호스트 다름)
http://localhost:3000 ≠ http://localhost:8080           (포트 다름)
```

### 프리플라이트 요청 (Preflight)

단순 요청이 아닌 경우, 브라우저가 실제 요청 전에 OPTIONS 요청을 보내 서버의 허용 여부를 확인한다.

```
[브라우저]                          [서버]
    │                                │
    │── OPTIONS /api/data ──────────►│  ← 프리플라이트
    │   Origin: https://app.com      │
    │   Access-Control-Request-Method: POST
    │   Access-Control-Request-Headers: Content-Type, Authorization
    │                                │
    │◄── 200 OK ─────────────────────│
    │   Access-Control-Allow-Origin: https://app.com
    │   Access-Control-Allow-Methods: GET, POST
    │   Access-Control-Allow-Headers: Content-Type, Authorization
    │   Access-Control-Max-Age: 86400
    │                                │
    │── POST /api/data ─────────────►│  ← 실제 요청
    │◄── 200 OK ─────────────────────│
```

**프리플라이트가 발생하는 조건:**
- `Content-Type`이 `application/json`인 경우
- 커스텀 헤더(Authorization 등)가 포함된 경우
- PUT, DELETE, PATCH 메서드 사용

### credentials (쿠키 포함 요청)

```typescript
// 프론트엔드: credentials 포함
fetch('https://api.example.com/user', {
  credentials: 'include',  // 쿠키 포함
});
```

```typescript
// 서버 (Express): credentials 허용
import cors from 'cors';

app.use(cors({
  origin: 'https://app.example.com',  // '*' 사용 불가 (credentials 시)
  credentials: true,
}));
```

**주의:** `credentials: 'include'` 사용 시 `Access-Control-Allow-Origin: *`은 불가능. 반드시 구체적인 출처를 지정해야 한다.

### 개발 환경 프록시 설정

개발 시 CORS를 우회하기 위해 프록시를 사용한다.

```typescript
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
});
```

```
[브라우저] → http://localhost:5173/api/users
                    │
            [Vite 프록시] → http://localhost:8080/api/users
                              (서버 간 통신이므로 CORS 없음)
```

---

## 2. 쿠키 세션 vs JWT 비교

| 항목 | 쿠키 세션 | JWT |
|------|-----------|-----|
| 저장 위치 | 서버 (세션 스토어) | 클라이언트 (토큰 자체에 정보 포함) |
| 상태 | Stateful (서버가 세션 관리) | Stateless (서버 저장 불필요) |
| 확장성 | 세션 스토어 공유 필요 (Redis 등) | 서버 간 공유 불필요 (토큰 자체 검증) |
| 보안 | 서버에서 즉시 무효화 가능 | 만료 전 무효화 어려움 (블랙리스트 필요) |
| 크기 | 쿠키에 세션 ID만 (작음) | 페이로드 포함 (상대적으로 큼) |
| CSRF | 취약 (쿠키 자동 전송) | 면역 (Authorization 헤더 사용 시) |
| XSS | HttpOnly 쿠키로 방어 | localStorage 저장 시 취약 |

### JWT 구조

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSIsImV4cCI6MTcwMH0.signature
│                     │                                      │
Header                Payload                                Signature
(알고리즘)             (사용자 정보, 만료시간)                   (위변조 검증)
```

```typescript
// JWT 페이로드 예시 (디코딩)
{
  "sub": "user123",
  "email": "user@example.com",
  "role": "admin",
  "iat": 1700000000,
  "exp": 1700003600  // 1시간 후 만료
}
```

---

## 3. 토큰 저장 위치 비교

| 저장 위치 | XSS 안전 | CSRF 안전 | 새로고침 유지 | 권장도 |
|-----------|----------|-----------|-------------|--------|
| localStorage | ❌ JS 접근 가능 | ✅ 자동 전송 안됨 | ✅ | ⚠️ |
| sessionStorage | ❌ JS 접근 가능 | ✅ 자동 전송 안됨 | ❌ 탭 닫으면 삭제 | ⚠️ |
| 메모리 (변수) | ✅ 탈취 어려움 | ✅ 자동 전송 안됨 | ❌ 새로고침 시 유실 | △ |
| HttpOnly 쿠키 | ✅ JS 접근 불가 | ⚠️ SameSite 필요 | ✅ | ✅ 권장 |

### 권장 패턴: HttpOnly 쿠키

```typescript
// 서버: 로그인 시 HttpOnly 쿠키로 토큰 설정
app.post('/auth/login', async (req, res) => {
  const user = await authenticate(req.body);
  const accessToken = generateAccessToken(user);
  const refreshToken = generateRefreshToken(user);

  res.cookie('access_token', accessToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    maxAge: 15 * 60 * 1000,  // 15분
  });

  res.cookie('refresh_token', refreshToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    path: '/auth/refresh',   // 리프레시 엔드포인트에서만 전송
    maxAge: 7 * 24 * 60 * 60 * 1000,  // 7일
  });

  res.json({ user: { id: user.id, name: user.name } });
});
```

```typescript
// 프론트엔드: 쿠키는 자동 전송되므로 별도 처리 불필요
const res = await fetch('/api/profile', { credentials: 'include' });
```

---

## 4. OAuth 플로우: Authorization Code + PKCE

### 왜 PKCE인가?

SPA는 클라이언트 시크릿을 안전하게 보관할 수 없다. PKCE(Proof Key for Code Exchange)는 시크릿 없이도 Authorization Code 탈취를 방지한다.

### 플로우

```
[사용자]     [SPA]              [인증 서버]         [리소스 서버]
   │          │                     │                    │
   │─ 로그인 ─►│                     │                    │
   │          │                     │                    │
   │          │── 1. code_verifier 생성 (랜덤)            │
   │          │── 2. code_challenge = SHA256(code_verifier)│
   │          │                     │                    │
   │◄─────────│── 3. /authorize ───►│                    │
   │          │   ?response_type=code                    │
   │          │   &code_challenge=xxx                    │
   │          │   &code_challenge_method=S256            │
   │          │                     │                    │
   │── 로그인/동의 ────────────────►│                    │
   │          │                     │                    │
   │◄─ redirect with code ─────────│                    │
   │          │                     │                    │
   │          │── 4. /token ───────►│                    │
   │          │   code=xxx          │                    │
   │          │   code_verifier=yyy │                    │
   │          │                     │── SHA256(yyy)==challenge? ✅
   │          │◄── access_token ────│                    │
   │          │                     │                    │
   │          │── 5. /api/user ─────────────────────────►│
   │          │   Authorization: Bearer {token}          │
   │          │◄── user data ───────────────────────────│
```

### 구현

```typescript
// 1. PKCE 생성
async function generatePKCE() {
  const verifier = crypto.randomUUID() + crypto.randomUUID();
  const encoder = new TextEncoder();
  const data = encoder.encode(verifier);
  const hash = await crypto.subtle.digest('SHA-256', data);
  const challenge = btoa(String.fromCharCode(...new Uint8Array(hash)))
    .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
  return { verifier, challenge };
}

// 2. 인증 요청
async function login() {
  const { verifier, challenge } = await generatePKCE();
  sessionStorage.setItem('pkce_verifier', verifier);

  const params = new URLSearchParams({
    response_type: 'code',
    client_id: 'my-spa',
    redirect_uri: 'https://app.com/callback',
    scope: 'openid profile',
    code_challenge: challenge,
    code_challenge_method: 'S256',
  });

  window.location.href = `https://auth.example.com/authorize?${params}`;
}

// 3. 콜백 처리
async function handleCallback() {
  const code = new URLSearchParams(location.search).get('code');
  const verifier = sessionStorage.getItem('pkce_verifier');

  const res = await fetch('https://auth.example.com/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code: code!,
      redirect_uri: 'https://app.com/callback',
      client_id: 'my-spa',
      code_verifier: verifier!,
    }),
  });

  const { access_token } = await res.json();
  // access_token을 메모리에 저장, refresh_token은 HttpOnly 쿠키로 서버가 설정
}
```

---

## 5. 프론트엔드 인증 패턴

### Axios 인터셉터

```typescript
import axios from 'axios';

const api = axios.create({ baseURL: '/api', withCredentials: true });

// 응답 인터셉터: 401 시 토큰 리프레시
api.interceptors.response.use(
  (res) => res,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        await axios.post('/auth/refresh', {}, { withCredentials: true });
        return api(originalRequest);  // 원래 요청 재시도
      } catch {
        window.location.href = '/login';
        return Promise.reject(error);
      }
    }

    return Promise.reject(error);
  }
);
```

### 리프레시 토큰 로테이션

리프레시 토큰 사용 시마다 새 리프레시 토큰을 발급하고, 이전 토큰을 무효화한다.

```typescript
// 서버: 리프레시 엔드포인트
app.post('/auth/refresh', async (req, res) => {
  const oldRefreshToken = req.cookies.refresh_token;

  // 1. 토큰 검증
  const payload = verifyRefreshToken(oldRefreshToken);
  if (!payload) return res.status(401).json({ error: 'Invalid token' });

  // 2. 토큰이 이미 사용되었는지 확인 (재사용 감지)
  const isUsed = await isTokenUsed(oldRefreshToken);
  if (isUsed) {
    // 토큰 재사용 감지 → 모든 토큰 무효화 (탈취 의심)
    await revokeAllTokens(payload.sub);
    return res.status(401).json({ error: 'Token reuse detected' });
  }

  // 3. 이전 토큰 사용 처리
  await markTokenAsUsed(oldRefreshToken);

  // 4. 새 토큰 쌍 발급
  const newAccessToken = generateAccessToken(payload.sub);
  const newRefreshToken = generateRefreshToken(payload.sub);

  res.cookie('access_token', newAccessToken, { httpOnly: true, secure: true, sameSite: 'strict', maxAge: 15 * 60 * 1000 });
  res.cookie('refresh_token', newRefreshToken, { httpOnly: true, secure: true, sameSite: 'strict', path: '/auth/refresh', maxAge: 7 * 24 * 60 * 60 * 1000 });

  res.json({ success: true });
});
```

### 보호된 라우트 (React Router)

```tsx
import { Navigate, Outlet } from 'react-router-dom';

function ProtectedRoute() {
  const { user, isLoading } = useAuth();

  if (isLoading) return <div>로딩 중...</div>;
  if (!user) return <Navigate to="/login" replace />;

  return <Outlet />;
}

// 라우트 설정
function AppRoutes() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/profile" element={<Profile />} />
      </Route>
    </Routes>
  );
}
```

### useAuth 훅

```typescript
import { createContext, useContext, useEffect, useState } from 'react';

interface AuthContext {
  user: User | null;
  isLoading: boolean;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => Promise<void>;
}

const AuthContext = createContext<AuthContext | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    fetch('/api/me', { credentials: 'include' })
      .then(res => res.ok ? res.json() : null)
      .then(setUser)
      .finally(() => setIsLoading(false));
  }, []);

  const login = async (creds: Credentials) => {
    const res = await fetch('/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      credentials: 'include',
      body: JSON.stringify(creds),
    });
    const data = await res.json();
    setUser(data.user);
  };

  const logout = async () => {
    await fetch('/auth/logout', { method: 'POST', credentials: 'include' });
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, isLoading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used within AuthProvider');
  return ctx;
}
```

---

## 📝 정리

```
CORS:
  - 프리플라이트는 비단순 요청 시 자동 발생 (OPTIONS)
  - credentials: 'include' 시 와일드카드 origin 불가
  - 개발 환경에서는 프록시로 우회

쿠키 세션 vs JWT:
  - 세션: Stateful, 즉시 무효화 가능, 확장 시 세션 스토어 필요
  - JWT: Stateless, 확장 용이, 무효화 어려움

토큰 저장:
  - HttpOnly + Secure + SameSite 쿠키가 가장 안전
  - localStorage는 XSS에 취약 → 민감 토큰 저장 금지
  - 액세스 토큰은 짧게 (15분), 리프레시 토큰으로 갱신

OAuth + PKCE:
  - SPA는 클라이언트 시크릿 보관 불가 → PKCE 필수
  - code_verifier/code_challenge로 인가 코드 탈취 방지

인증 패턴:
  - 인터셉터로 401 자동 처리 + 토큰 리프레시
  - 리프레시 토큰 로테이션으로 탈취 감지
  - ProtectedRoute로 미인증 접근 차단
```

---

## 면접 질문 & 답변

### Q1. CORS 프리플라이트(OPTIONS) 요청이 발생하는 조건과 최적화 방법은?

프리플라이트는 `Content-Type: application/json`, 커스텀 헤더(Authorization), PUT/DELETE/PATCH 메서드 사용 시 발생한다. 브라우저가 실제 요청 전에 OPTIONS 요청을 보내 서버의 허용 여부를 확인한다. 최적화를 위해 서버에서 `Access-Control-Max-Age: 86400`을 설정하면 브라우저가 프리플라이트 결과를 24시간 캐싱하여 동일 요청에 대해 반복 프리플라이트를 생략한다. 또한 `credentials: 'include'` 사용 시 `Access-Control-Allow-Origin`에 와일드카드(`*`)를 쓸 수 없고 구체적인 출처를 지정해야 한다.

### Q2. 토큰을 localStorage에 저장하면 안 되는 이유와 대안은?

localStorage는 JavaScript로 자유롭게 접근할 수 있어 XSS 공격 시 `localStorage.getItem('token')`으로 토큰이 즉시 탈취된다. 대안은 HttpOnly + Secure + SameSite 쿠키에 저장하는 것이다. HttpOnly 속성은 JavaScript 접근을 차단하고, Secure는 HTTPS에서만 전송하며, SameSite는 크로스 사이트 요청에서 쿠키 전송을 제한한다. 액세스 토큰은 15분 같은 짧은 만료 시간을 설정하고, 리프레시 토큰으로 갱신하는 패턴을 사용한다.

### Q3. 리프레시 토큰 로테이션이란 무엇이고 왜 필요한가?

리프레시 토큰 로테이션은 리프레시 토큰 사용 시마다 새 리프레시 토큰을 발급하고 이전 토큰을 무효화하는 방식이다. 만약 공격자가 리프레시 토큰을 탈취하여 사용하면, 정상 사용자가 이미 사용한 토큰을 재사용하게 되어 서버가 토큰 재사용을 감지할 수 있다. 재사용이 감지되면 해당 사용자의 모든 토큰을 무효화하여 피해를 최소화한다. 이는 리프레시 토큰의 긴 만료 시간으로 인한 보안 위험을 완화하는 핵심 전략이다.

---

## 핵심 질문에 대한 답변

> **프론트엔드에서 토큰 안전 저장 방법**

프론트엔드에서 토큰을 저장하는 방법은 localStorage, sessionStorage, 메모리(변수), HttpOnly 쿠키 네 가지가 있으며, 각각 보안 특성이 다르다.

**localStorage**는 XSS에 취약하다. 페이지에 XSS 취약점이 하나라도 있으면 `localStorage.getItem('token')`으로 토큰이 즉시 탈취된다. sessionStorage도 동일한 문제가 있다.

**메모리(변수)**는 JavaScript에서 직접 접근하기 어려워 XSS에 상대적으로 안전하지만, 새로고침이나 탭 전환 시 토큰이 유실되어 사용자 경험이 나빠진다.

**HttpOnly 쿠키**가 가장 안전한 방법이다. HttpOnly 속성은 JavaScript의 `document.cookie` 접근을 완전히 차단하여 XSS로 토큰을 읽을 수 없다. Secure 속성은 HTTPS에서만 쿠키를 전송하고, SameSite=Strict는 크로스 사이트 요청에서 쿠키 전송을 차단하여 CSRF도 방어한다.

권장 패턴은 다음과 같다. 액세스 토큰은 HttpOnly 쿠키에 짧은 만료 시간(15분)으로 저장한다. 리프레시 토큰도 HttpOnly 쿠키에 저장하되, `path: '/auth/refresh'`로 리프레시 엔드포인트에서만 전송되게 제한한다. 리프레시 토큰 로테이션을 적용하여 사용 시마다 새 토큰을 발급하고 이전 토큰을 무효화한다. Axios 인터셉터로 401 응답 시 자동으로 토큰을 리프레시하고 원래 요청을 재시도하면 사용자 경험도 매끄럽게 유지된다.