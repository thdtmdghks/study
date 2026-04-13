# Day 67 - 보안: 인증/인가 — OAuth, JWT, SSO

> 71일 CS 커리큘럼 — Day 67

---

## 1. 핵심 질문

> **JWT의 단점과 세션 기반 인증 대비 트레이드오프는 무엇인가?**

JWT는 Stateless하여 서버 확장에 유리하지만, 토큰 탈취 시 즉시 무효화가 불가능하다는 치명적 단점이 있다. 세션 기반 인증은 서버가 상태를 관리하므로 즉시 무효화가 가능하지만, 서버 확장 시 세션 공유 문제가 발생한다. 이 트레이드오프를 깊이 이해하는 것이 실무 아키텍처 설계의 핵심이다.

---

## 2. 개념 설명

### 2.1 인증(Authentication) vs 인가(Authorization)

| 구분 | 인증 (Authentication) | 인가 (Authorization) |
|------|----------------------|---------------------|
| 정의 | **"너는 누구인가?"** — 사용자 신원 확인 | **"너는 무엇을 할 수 있는가?"** — 권한 확인 |
| 시점 | 인가보다 **항상 먼저** 수행 | 인증 이후 수행 |
| 예시 | 로그인(ID/PW), 생체인증, OTP | 관리자 페이지 접근, 파일 읽기/쓰기 권한 |
| 실패 시 | `401 Unauthorized` | `403 Forbidden` |
| 관련 기술 | JWT, 세션, OAuth, SAML | RBAC, ABAC, ACL, Policy Engine |

```
[사용자] ---(1) 로그인 요청 (ID/PW)---> [서버]
[서버]  ---(2) 신원 확인 (인증)-------> [DB]
[서버]  ---(3) 토큰/세션 발급--------> [사용자]
[사용자] ---(4) API 요청 + 토큰------> [서버]
[서버]  ---(5) 권한 확인 (인가)-------> 리소스 접근 허용/거부
```

---

### 2.2 세션 기반 인증

#### 동작 원리

```
[클라이언트]                    [서버]                     [세션 저장소]
    |                            |                            |
    |--- POST /login (ID/PW) -->|                            |
    |                            |--- 사용자 검증 ----------->|
    |                            |<-- 검증 완료 --------------|
    |                            |--- 세션 생성 & 저장 ------>|
    |<-- Set-Cookie: sid=abc --- |                            |
    |                            |                            |
    |--- GET /api (Cookie:sid) ->|                            |
    |                            |--- 세션 조회 (sid=abc) --->|
    |                            |<-- 사용자 정보 반환 --------|
    |<-- 200 OK + 데이터 --------|                            |
```

#### 장점
- **즉시 무효화 가능**: 서버에서 세션 삭제 시 즉시 로그아웃
- **세션 데이터 관리 용이**: 서버 측에서 사용자 상태를 자유롭게 관리
- **토큰 크기 최소화**: 쿠키에는 세션 ID만 전달 (수십 바이트)
- **보안 제어 용이**: IP 바인딩, 동시 접속 제한 등 구현이 간단

#### 단점
- **서버 확장 문제 (Scalability)**: 다중 서버 환경에서 세션 공유 필요
  - 해결: Sticky Session, Redis 세션 스토어, DB 세션 저장
- **메모리 부담**: 동시 접속자 수에 비례하여 서버 메모리 사용 증가
- **CSRF 취약**: 쿠키 자동 전송 특성으로 CSRF 공격에 노출

```
# 서버 확장 시 세션 공유 문제
[Client] --> [Load Balancer] --> [Server A] (세션 존재 ✓)
                             --> [Server B] (세션 없음 ✗) ← 문제 발생!

# 해결: 중앙 세션 저장소 (Redis)
[Server A] --\
              +--> [Redis] (세션 중앙 관리)
[Server B] --/
```

---

### 2.3 JWT (JSON Web Token)

#### 구조: Header.Payload.Signature

JWT는 `.`으로 구분된 3개의 Base64URL 인코딩 파트로 구성된다.

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjM0NSJ9.dGVzdF9zaWduYXR1cmU
|______ Header ________||_____ Payload _____||_____ Signature _____|
```

| 파트 | 내용 | 예시 |
|------|------|------|
| **Header** | 알고리즘, 토큰 타입 | `{"alg":"HS256","typ":"JWT"}` |
| **Payload** | 클레임(사용자 정보, 만료시간 등) | `{"sub":"12345","role":"admin","exp":1700000000}` |
| **Signature** | 위변조 방지 서명 | `HMACSHA256(base64(header)+"."+base64(payload), secret)` |

> ⚠️ **주의**: Payload는 암호화가 아닌 **인코딩**이다. 누구나 디코딩하여 내용을 볼 수 있으므로 민감 정보(비밀번호 등)를 절대 포함하지 않는다.

#### Access Token & Refresh Token

```
[클라이언트]                     [인증 서버]                [리소스 서버]
    |                              |                          |
    |--- POST /login (ID/PW) ---->|                          |
    |<-- Access Token (15분)  ----|                          |
    |<-- Refresh Token (7일)  ----|                          |
    |                              |                          |
    |--- GET /api + Access Token --------------------------->|
    |<-- 200 OK + 데이터 -----------------------------------|
    |                              |                          |
    |--- GET /api + 만료된 AT -------------------------------->|
    |<-- 401 Unauthorized -----------------------------------|
    |                              |                          |
    |--- POST /refresh + RT ----->|                          |
    |<-- 새 Access Token ---------|                          |
    |<-- 새 Refresh Token --------|  (Rotation)              |
```

| 토큰 | 용도 | 만료 시간 | 저장 위치 |
|------|------|----------|----------|
| **Access Token** | API 인증 | 짧게 (15분~1시간) | 메모리 / JS 변수 |
| **Refresh Token** | AT 재발급 | 길게 (7일~30일) | HttpOnly Cookie |

#### 장점
- **Stateless**: 서버에 세션 저장 불필요 → 수평 확장 용이
- **자체 포함(Self-contained)**: 토큰 자체에 사용자 정보 포함
- **크로스 도메인**: 쿠키 제약 없이 `Authorization` 헤더로 전달
- **모바일 친화적**: 쿠키 없는 환경에서도 사용 가능

#### 단점
- **즉시 무효화 불가**: 발급된 토큰은 만료 전까지 유효 (최대 약점)
  - 완화: 블랙리스트(Redis), 짧은 만료 시간
- **토큰 크기**: 세션 ID(~32B) 대비 JWT(~800B+)로 매 요청마다 네트워크 오버헤드
- **Payload 노출**: Base64 디코딩으로 내용 열람 가능
- **갱신 복잡성**: Refresh Token 관리 로직 추가 필요

#### 보안 고려사항

| 위협 | 대응 |
|------|------|
| 토큰 탈취 (XSS) | Access Token을 메모리에만 저장, CSP 헤더 설정 |
| Refresh Token 탈취 | HttpOnly + Secure + SameSite 쿠키, Rotation 적용 |
| 서명 위조 | 강력한 비밀키 사용, RS256(비대칭) 권장 |
| `alg: none` 공격 | 서버에서 허용 알고리즘 명시적 지정 |
| 만료 무시 | `exp` 클레임 반드시 검증 |

---

### 2.4 OAuth 2.0

OAuth 2.0은 **인가(Authorization) 프레임워크**로, 사용자가 자신의 리소스에 대한 접근 권한을 제3자 애플리케이션에 위임할 수 있게 한다.

#### 4가지 역할

| 역할 | 설명 | 예시 |
|------|------|------|
| **Resource Owner** | 리소스 소유자 (사용자) | Google 계정 사용자 |
| **Client** | 리소스 접근을 요청하는 앱 | 내가 만든 웹앱 |
| **Authorization Server** | 인증 & 토큰 발급 서버 | Google OAuth 서버 |
| **Resource Server** | 보호된 리소스를 제공하는 서버 | Google Calendar API |

#### Authorization Code Flow (가장 안전, 서버 사이드 앱 권장)

```
[사용자]        [Client App]       [Auth Server]       [Resource Server]
   |                |                    |                     |
   |-- 로그인 클릭 ->|                    |                     |
   |                |-- (1) 인가 요청 --->|                     |
   |                |   GET /authorize    |                     |
   |                |   ?response_type=code                     |
   |                |   &client_id=xxx    |                     |
   |                |   &redirect_uri=... |                     |
   |                |   &scope=read       |                     |
   |                |   &state=random     |                     |
   |                |                    |                     |
   |<-------------- (2) 로그인 화면 ------|                     |
   |-- (3) 로그인 + 동의 -------------->|                     |
   |                |                    |                     |
   |<-- (4) redirect_uri?code=abc&state=random                 |
   |--------------->|                    |                     |
   |                |-- (5) 토큰 요청 --->|                     |
   |                |   POST /token       |                     |
   |                |   code=abc          |                     |
   |                |   &client_secret=.. |                     |
   |                |                    |                     |
   |                |<- (6) Access Token -|                     |
   |                |                    |                     |
   |                |-- (7) API 호출 + AT ------------------>|
   |                |<- (8) 리소스 데이터 --------------------|
   |<-- 결과 표시 --|                    |                     |
```

#### Client Credentials Flow (서버 간 통신, 사용자 개입 없음)

```
[Client (백엔드)]              [Auth Server]
    |                              |
    |--- POST /token ------------->|
    |    grant_type=client_credentials
    |    &client_id=xxx            |
    |    &client_secret=yyy        |
    |    &scope=api.read           |
    |                              |
    |<-- Access Token -------------|
```

- 사용자 없이 **서비스 대 서비스** 인증에 사용
- 예: 마이크로서비스 간 내부 API 호출

#### PKCE (Proof Key for Code Exchange) — SPA/모바일 필수

```
[SPA/모바일]                    [Auth Server]
    |                              |
    |  code_verifier = 랜덤 문자열 생성
    |  code_challenge = SHA256(code_verifier)
    |                              |
    |--- (1) GET /authorize ------>|
    |    &code_challenge=...       |
    |    &code_challenge_method=S256
    |                              |
    |<-- (2) code=abc -------------|
    |                              |
    |--- (3) POST /token --------->|
    |    &code=abc                 |
    |    &code_verifier=원본값     |
    |                              |
    |  서버: SHA256(code_verifier) == code_challenge 검증
    |                              |
    |<-- (4) Access Token ---------|
```

- `client_secret`을 안전하게 저장할 수 없는 **퍼블릭 클라이언트**를 위한 보안 강화
- Authorization Code 가로채기 공격 방지

---

### 2.5 OIDC (OpenID Connect)

OIDC는 OAuth 2.0 위에 **인증(Authentication) 레이어**를 추가한 프로토콜이다.

| 구분 | OAuth 2.0 | OIDC |
|------|-----------|------|
| 목적 | **인가** (리소스 접근 위임) | **인증** (사용자 신원 확인) |
| 발급 토큰 | Access Token | Access Token + **ID Token** |
| ID Token | 없음 | JWT 형식, 사용자 정보 포함 |
| UserInfo | 별도 API 호출 필요 | ID Token에 포함 또는 /userinfo 엔드포인트 |

#### ID Token 구조 (JWT)

```json
{
  "iss": "https://accounts.google.com",
  "sub": "1234567890",
  "aud": "my-client-id",
  "exp": 1700000000,
  "iat": 1699999000,
  "nonce": "abc123",
  "name": "홍길동",
  "email": "user@example.com",
  "picture": "https://example.com/photo.jpg"
}
```

- `iss`: 발급자, `sub`: 사용자 고유 ID, `aud`: 대상 클라이언트
- `nonce`: 리플레이 공격 방지

---

### 2.6 SSO (Single Sign-On)

SSO는 **한 번의 로그인으로 여러 서비스에 접근**할 수 있는 인증 메커니즘이다.

```
[사용자] --- 로그인 ---> [SSO IdP (Identity Provider)]
                              |
              +---------------+---------------+
              |               |               |
         [서비스 A]      [서비스 B]      [서비스 C]
         (자동 로그인)   (자동 로그인)   (자동 로그인)
```

#### SAML vs OIDC 비교

| 구분 | SAML 2.0 | OIDC |
|------|----------|------|
| 데이터 형식 | XML (Assertion) | JSON (JWT) |
| 전송 프로토콜 | HTTP Redirect/POST | HTTP REST |
| 토큰 크기 | 큼 (XML 기반) | 작음 (JWT 기반) |
| 주요 사용처 | 엔터프라이즈, 레거시 | 모바일, SPA, 모던 웹 |
| 구현 복잡도 | 높음 | 낮음 |
| 모바일 지원 | 어려움 | 우수 |

---

### 2.7 세션 vs JWT 비교표

| 기준 | 세션 기반 | JWT 기반 |
|------|----------|---------|
| **상태 관리** | Stateful (서버 저장) | Stateless (토큰 자체 포함) |
| **확장성** | 세션 공유 필요 (Redis 등) | 수평 확장 용이 |
| **즉시 무효화** | ✅ 세션 삭제로 즉시 가능 | ❌ 만료 전까지 유효 (블랙리스트 필요) |
| **토큰 크기** | ~32 bytes (세션 ID) | ~800+ bytes (JWT) |
| **서버 부하** | 매 요청마다 세션 저장소 조회 | 서명 검증만 수행 (CPU) |
| **CSRF** | 취약 (쿠키 자동 전송) | 안전 (Authorization 헤더) |
| **XSS** | 비교적 안전 (HttpOnly 쿠키) | 취약 (localStorage 저장 시) |
| **크로스 도메인** | 어려움 (쿠키 제약) | 용이 (헤더 전달) |
| **모바일** | 쿠키 관리 불편 | 적합 |
| **적합한 환경** | 모놀리식, 단일 도메인 | MSA, 다중 도메인, 모바일 |

---

## 3. 예시

### 3.1 JWT 생성 및 검증 (Node.js)

```javascript
const jwt = require('jsonwebtoken');

const SECRET = process.env.JWT_SECRET;

// 생성
function issueTokens(userId, role) {
  const accessToken = jwt.sign(
    { sub: userId, role },
    SECRET,
    { expiresIn: '15m' }
  );
  const refreshToken = jwt.sign(
    { sub: userId, type: 'refresh' },
    SECRET,
    { expiresIn: '7d' }
  );
  return { accessToken, refreshToken };
}

// 검증
function verifyToken(token) {
  try {
    return jwt.verify(token, SECRET, { algorithms: ['HS256'] });
  } catch (e) {
    if (e.name === 'TokenExpiredError') throw new Error('토큰 만료');
    throw new Error('유효하지 않은 토큰');
  }
}
```

### 3.2 JWT 생성 및 검증 (Python)

```python
import jwt, datetime, os

SECRET = os.environ['JWT_SECRET']

def issue_access_token(user_id: str, role: str) -> str:
    payload = {
        'sub': user_id,
        'role': role,
        'exp': datetime.datetime.utcnow() + datetime.timedelta(minutes=15),
    }
    return jwt.encode(payload, SECRET, algorithm='HS256')

def verify_token(token: str) -> dict:
    return jwt.decode(token, SECRET, algorithms=['HS256'])
```

### 3.3 OAuth Authorization Code Flow 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant U as 사용자 (브라우저)
    participant C as Client App (백엔드)
    participant A as Authorization Server
    participant R as Resource Server

    U->>C: 1. "Google로 로그인" 클릭
    C->>U: 2. 302 Redirect → Auth Server /authorize
    U->>A: 3. GET /authorize?response_type=code&client_id=...&state=xyz
    A->>U: 4. 로그인 & 동의 화면 표시
    U->>A: 5. 로그인 + 권한 동의
    A->>U: 6. 302 Redirect → redirect_uri?code=AUTH_CODE&state=xyz
    U->>C: 7. GET /callback?code=AUTH_CODE&state=xyz
    C->>C: 8. state 값 검증 (CSRF 방지)
    C->>A: 9. POST /token (code + client_secret)
    A->>C: 10. Access Token + Refresh Token
    C->>R: 11. GET /api/userinfo + Bearer Access Token
    R->>C: 12. 사용자 데이터
    C->>U: 13. 로그인 완료 + 세션/JWT 발급
```

### 3.4 Refresh Token Rotation

Refresh Token Rotation은 RT 사용 시마다 **새로운 RT를 발급**하고 이전 RT를 무효화하는 보안 기법이다.

```
[클라이언트]                    [인증 서버]                [DB/Redis]
    |                              |                         |
    |--- POST /refresh ---------->|                         |
    |    refresh_token=RT_v1       |                         |
    |                              |--- RT_v1 유효? -------->|
    |                              |<-- 유효 (family_id=F1) -|
    |                              |                         |
    |                              |--- RT_v1 무효화 ------->|
    |                              |--- RT_v2 저장 --------->|
    |                              |                         |
    |<-- new AT + RT_v2 ----------|                         |
    |                              |                         |

# 탈취 감지 시나리오:
# 공격자가 탈취한 RT_v1으로 요청 → 이미 사용됨 → family_id=F1의 모든 RT 무효화
```

**핵심 원리**:
- 각 Refresh Token은 **Token Family**에 소속
- 이미 사용된 RT가 재사용되면 → 해당 Family 전체 무효화 (탈취 감지)
- 정상 사용자도 재로그인 필요 → 피해 최소화

---

## 4. CS 활용

### 4.1 마이크로서비스 인증 — API Gateway 패턴

```
[클라이언트]
     |
     v
[API Gateway] ← JWT 검증 (서명 + 만료 확인)
     |
     |--- 유효한 요청 + 사용자 정보 헤더 --->  [서비스 A]
     |--- 유효한 요청 + 사용자 정보 헤더 --->  [서비스 B]
     |--- 유효한 요청 + 사용자 정보 헤더 --->  [서비스 C]
```

- **API Gateway**가 JWT 검증을 중앙에서 처리 → 각 서비스는 인증 로직 불필요
- Gateway는 검증 후 `X-User-Id`, `X-User-Role` 등의 헤더를 내부 서비스에 전달
- 서비스 간 통신은 **Client Credentials Flow** 또는 **mTLS** 사용

```
# 서비스 간 인증 구조
[서비스 A] --- Client Credentials ---> [Auth Server] ---> Access Token
[서비스 A] --- Bearer AT ------------> [서비스 B]
```

### 4.2 소셜 로그인 구현 아키텍처

```
[사용자]
   |
   |--- "Google로 로그인" 클릭
   v
[내 서버 (Client)]
   |
   |--- (1) OAuth Authorization Code Flow (PKCE) ---> [Google Auth Server]
   |<-- (2) Access Token + ID Token (OIDC) -----------|
   |
   |--- (3) ID Token에서 email, name 추출
   |--- (4) 내 DB에서 사용자 조회/생성
   |--- (5) 내 서비스용 JWT 발급 → 클라이언트에 전달
```

- 소셜 로그인의 Access Token은 **Google API 호출용**이지, 내 서비스 인증용이 아님
- 내 서비스는 별도의 JWT/세션을 발급하여 인증 관리

### 4.3 모바일 앱 인증

| 고려사항 | 해결 방법 |
|---------|----------|
| 쿠키 사용 어려움 | JWT를 `Authorization: Bearer` 헤더로 전달 |
| 토큰 안전 저장 | iOS Keychain / Android Keystore 사용 |
| 네트워크 불안정 | Refresh Token으로 자동 갱신, 오프라인 캐시 |
| 앱 위변조 | Certificate Pinning, App Attestation |
| OAuth 플로우 | PKCE 필수 (앱은 Public Client) |

```
[모바일 앱]
   |--- PKCE + Authorization Code Flow ---> [Auth Server]
   |<-- Access Token + Refresh Token -------|
   |
   |--- AT를 Keychain/Keystore에 저장
   |--- API 호출 시 Authorization: Bearer AT
   |--- AT 만료 시 RT로 자동 갱신
```

---

## 5. 면접 질문 & 답변

### Q1. JWT 토큰이 탈취되었을 때 어떻게 대응하나요?

**A**: JWT는 Stateless 특성상 발급 후 즉시 무효화가 불가능합니다. 다음과 같은 다층 방어 전략을 적용합니다:

1. **Access Token 만료 시간을 짧게 설정** (15분 이하) → 탈취되어도 피해 시간 최소화
2. **Refresh Token Rotation** 적용 → RT 사용 시마다 새 RT 발급, 이전 RT 무효화. 탈취된 RT 재사용 시 Token Family 전체 무효화로 탈취 감지
3. **블랙리스트 (Redis)** → 로그아웃 또는 비밀번호 변경 시 해당 토큰의 `jti`를 Redis에 저장하여 차단. 단, 이는 Stateless 장점을 일부 포기하는 트레이드오프
4. **전송 보안** → HTTPS 필수, Secure/HttpOnly/SameSite 쿠키 속성 적용

### Q2. OAuth 2.0에서 Authorization Code Flow를 사용하는 이유는? Implicit Flow 대비 장점은?

**A**: Authorization Code Flow는 **Access Token이 브라우저에 노출되지 않는다**는 핵심 장점이 있습니다.

- **Implicit Flow**: Access Token이 URL fragment(`#access_token=...`)로 브라우저에 직접 전달 → 브라우저 히스토리, Referer 헤더 등으로 유출 위험. OAuth 2.1에서 **공식 폐기(deprecated)** 됨
- **Authorization Code Flow**: 브라우저에는 일회용 `code`만 전달되고, 서버 간(백채널) 통신으로 AT를 교환 → 토큰이 브라우저에 노출되지 않음
- **SPA/모바일**: `client_secret`을 저장할 수 없으므로 **PKCE**를 추가하여 code 가로채기 공격 방지

### Q3. 마이크로서비스 환경에서 인증/인가를 어떻게 설계하나요?

**A**: API Gateway 중심의 인증 아키텍처를 설계합니다:

1. **API Gateway에서 JWT 검증**: 모든 외부 요청은 Gateway를 통과하며, 여기서 JWT 서명과 만료를 검증합니다. 각 마이크로서비스는 인증 로직을 중복 구현할 필요가 없습니다.
2. **내부 서비스 간 인증**: Client Credentials Flow 또는 mTLS(상호 TLS)를 사용합니다. 내부 네트워크라도 Zero Trust 원칙에 따라 인증을 적용합니다.
3. **인가 처리**: Gateway에서 기본 역할(role) 검증 후, 세밀한 권한(permission)은 각 서비스에서 처리합니다. 또는 OPA(Open Policy Agent) 같은 중앙 정책 엔진을 도입합니다.
4. **토큰 전파**: Gateway가 검증 후 `X-User-Id`, `X-User-Role` 헤더를 내부 서비스에 전달하거나, 내부용 경량 JWT를 재발급합니다.

---

## 6. 핵심 질문 답변: JWT vs 세션의 트레이드오프 상세 비교

### 결론부터

> **"은탄환은 없다."** 세션과 JWT는 각각의 장단점이 명확하며, 시스템 요구사항에 따라 선택하거나 **하이브리드**로 조합해야 한다.

### 트레이드오프 분석

#### 1) 확장성 vs 제어력

| | 세션 | JWT |
|--|------|-----|
| 확장성 | 세션 저장소 공유 필요 (Redis 클러스터) | 서버 간 공유 불필요, 수평 확장 자유 |
| 제어력 | 세션 삭제로 즉시 무효화, 동시 접속 제한 용이 | 즉시 무효화 불가, 블랙리스트 도입 시 Stateless 장점 상실 |

→ **제어력이 중요한 금융/결제 시스템**: 세션 기반 권장
→ **확장성이 중요한 대규모 MSA**: JWT 기반 권장

#### 2) 성능 특성

```
세션: [요청] → [Gateway] → [Redis 조회 (네트워크 I/O)] → [응답]
JWT:  [요청] → [Gateway] → [서명 검증 (CPU 연산)] → [응답]
```

- 세션: 매 요청마다 **네트워크 I/O** (Redis 조회) → Redis 장애 시 전체 인증 불가
- JWT: 매 요청마다 **CPU 연산** (서명 검증) → 네트워크 의존성 없음, 단 토큰 크기로 대역폭 증가

#### 3) 보안 표면

| 공격 벡터 | 세션 | JWT |
|----------|------|-----|
| **XSS** | HttpOnly 쿠키로 방어 가능 | localStorage 저장 시 탈취 위험 |
| **CSRF** | 쿠키 자동 전송으로 취약 | Authorization 헤더 사용 시 안전 |
| **토큰 탈취** | 세션 ID 탈취 시 서버에서 즉시 무효화 | JWT 탈취 시 만료까지 유효 |
| **Replay** | 세션 고정 공격 가능 (대응: 로그인 시 세션 재생성) | `jti` + 블랙리스트로 방어 |

#### 4) 실무 하이브리드 패턴

많은 실무 시스템은 **세션과 JWT를 조합**하여 사용한다:

```
[브라우저] ←-- 세션 (HttpOnly Cookie) --→ [BFF/웹 서버]
                                              |
                                              | JWT (내부 통신)
                                              v
                                        [API Gateway]
                                              |
                              +---------------+---------------+
                              v               v               v
                         [서비스 A]      [서비스 B]      [서비스 C]
```

- **외부 (브라우저 ↔ BFF)**: 세션 기반 → XSS/CSRF 방어 용이, 즉시 로그아웃 가능
- **내부 (BFF ↔ 마이크로서비스)**: JWT 기반 → Stateless 확장, 서비스 간 사용자 정보 전달

### 최종 선택 가이드

| 시나리오 | 권장 방식 | 이유 |
|---------|----------|------|
| 모놀리식 웹앱, 단일 도메인 | 세션 | 구현 간단, 즉시 무효화, CSRF 토큰으로 보완 |
| MSA + 다중 도메인 | JWT | Stateless 확장, 크로스 도메인 용이 |
| 금융/결제 (높은 보안) | 세션 + 짧은 만료 | 즉시 무효화 필수, 감사 로그 용이 |
| 모바일 앱 | JWT + PKCE | 쿠키 없는 환경, Bearer 토큰 적합 |
| 대규모 SPA + MSA | 하이브리드 (BFF 세션 + 내부 JWT) | 보안과 확장성 모두 확보 |

---

> 📌 **Day 67 핵심 정리**: 인증/인가는 단순한 로그인 구현이 아니라, 시스템 아키텍처 전체에 영향을 미치는 설계 결정이다. JWT와 세션의 트레이드오프를 이해하고, OAuth/OIDC의 플로우를 정확히 알며, 실무에서는 하이브리드 패턴까지 고려할 수 있어야 한다.
