# Day 32 - 네트워크: HTTP/HTTPS, TLS, HTTP 캐싱

> 71일 CS 커리큘럼 · Day 32

---

## 1. 핵심 질문

> **TLS 핸드셰이크에서 대칭키와 비대칭키를 둘 다 쓰는 이유는?**

이 질문에 대한 답변은 문서 마지막 섹션에서 상세히 다룹니다.

---

## 2. 개념 설명

### 2-1. HTTP 버전 변천사

| 버전 | 연도 | 전송 계층 | 주요 특징 |
|------|------|-----------|-----------|
| HTTP/0.9 | 1991 | TCP | GET만 지원, 헤더 없음, HTML만 응답 |
| HTTP/1.0 | 1996 | TCP | 헤더 도입, Content-Type, 상태 코드, 요청마다 새 연결 |
| HTTP/1.1 | 1997 | TCP | Keep-Alive 기본, 파이프라이닝, Host 헤더 필수, 청크 전송 |
| HTTP/2 | 2015 | TCP | 바이너리 프레이밍, 멀티플렉싱, HPACK, 서버 푸시 |
| HTTP/3 | 2022 | **UDP(QUIC)** | 0-RTT, HOL Blocking 해결, 내장 TLS 1.3 |

#### Keep-Alive (HTTP/1.1)

```
# 요청 헤더
Connection: keep-alive
Keep-Alive: timeout=5, max=100
```

- HTTP/1.0: 매 요청마다 TCP 3-way handshake → 비효율
- HTTP/1.1: 하나의 TCP 연결을 재사용 → 지연 시간 감소
- 단, **Head-of-Line(HOL) Blocking** 문제는 여전히 존재

#### HTTP 메서드

| 메서드 | 용도 | 멱등성 | 안전성 | 요청 본문 |
|--------|------|--------|--------|-----------|
| GET | 리소스 조회 | ✅ | ✅ | ❌ |
| POST | 리소스 생성 | ❌ | ❌ | ✅ |
| PUT | 리소스 전체 교체 | ✅ | ❌ | ✅ |
| PATCH | 리소스 부분 수정 | ⚠️ | ❌ | ✅ | (구현에 따라 다름 — RFC 5789: not necessarily idempotent)
| DELETE | 리소스 삭제 | ✅ | ❌ | ❌ |

#### 주요 상태 코드

| 범위 | 의미 | 대표 코드 |
|------|------|-----------|
| 1xx | 정보 | 101 Switching Protocols (WebSocket 업그레이드) |
| 2xx | 성공 | 200 OK, 201 Created, 204 No Content |
| 3xx | 리다이렉션 | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | 클라이언트 오류 | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | 서버 오류 | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

---

### 2-2. HTTP/2 심층 분석

#### 바이너리 프레이밍 계층

HTTP/1.1은 텍스트 기반이지만, HTTP/2는 **바이너리 프레임**으로 메시지를 분할한다.

```
HTTP/2 연결 구조:

┌─────────────────────────────────┐
│          TCP Connection          │
│  ┌───────────────────────────┐  │
│  │     Stream 1 (요청 A)      │  │
│  │  [HEADERS Frame] [DATA Frame] │
│  ├───────────────────────────┤  │
│  │     Stream 3 (요청 B)      │  │
│  │  [HEADERS Frame] [DATA Frame] │
│  ├───────────────────────────┤  │
│  │     Stream 5 (요청 C)      │  │
│  │  [HEADERS Frame] [DATA Frame] │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

#### 멀티플렉싱

- 하나의 TCP 연결에서 **여러 스트림을 동시에** 전송
- 스트림 간 우선순위 설정 가능
- HTTP/1.1의 HOL Blocking을 **애플리케이션 레벨**에서 해결

```
HTTP/1.1 (순차 처리):
  요청A ──────> 응답A ──────> 요청B ──────> 응답B ──────>

HTTP/2 (멀티플렉싱):
  요청A ──>
  요청B ──>    응답A, 응답B 프레임이 인터리빙되어 동시 도착
  요청C ──>
```

#### HPACK 헤더 압축

- **정적 테이블**: 자주 쓰이는 헤더 61개를 인덱스로 매핑 (`:method: GET` → 인덱스 2)
- **동적 테이블**: 연결 중 사용된 헤더를 기억하여 재전송 시 인덱스만 전송
- **허프만 인코딩**: 헤더 값을 압축

```
# 첫 번째 요청: 전체 헤더 전송
:method: GET
:path: /api/users
authorization: Bearer eyJhbGciOi...

# 두 번째 요청: 변경된 부분만 전송
:path: /api/posts          ← 변경됨 (전송)
authorization: [인덱스 62]  ← 동적 테이블 참조 (인덱스만 전송)
```

#### 서버 푸시

서버가 클라이언트의 요청 없이 리소스를 미리 전송한다.

```
클라이언트                          서버
   │                                 │
   │── GET /index.html ────────────>│
   │                                 │
   │<── PUSH_PROMISE (style.css) ───│  ← 서버가 선제적으로 푸시 약속
   │<── HEADERS + DATA (index.html)─│
   │<── HEADERS + DATA (style.css) ─│  ← 클라이언트가 요청하기 전에 전송
   │                                 │
```

> ⚠️ 실무에서는 서버 푸시가 캐시와 충돌하는 문제로 Chrome 106부터 제거됨. 103 Early Hints가 대안.

---

### 2-3. HTTP/3와 QUIC

#### QUIC 프로토콜 구조

```
┌──────────────────────┐
│      HTTP/3          │  ← 애플리케이션 계층
├──────────────────────┤
│      QUIC            │  ← 전송 계층 (UDP 위에 구현)
│  ┌────────────────┐  │
│  │  TLS 1.3 내장   │  │  ← 암호화가 프로토콜에 통합
│  ├────────────────┤  │
│  │  흐름 제어      │  │
│  ├────────────────┤  │
│  │  손실 복구      │  │
│  └────────────────┘  │
├──────────────────────┤
│      UDP             │  ← 네트워크 계층
└──────────────────────┘
```

#### HOL Blocking 해결

```
HTTP/2 over TCP (HOL Blocking 발생):
  Stream 1: [패킷1] [패킷2-손실] [패킷3]
  Stream 2: [패킷4] [패킷5]  ← 패킷2 재전송 대기로 Stream 2도 블로킹!

HTTP/3 over QUIC (독립 스트림):
  Stream 1: [패킷1] [패킷2-손실] [패킷3]  ← Stream 1만 대기
  Stream 2: [패킷4] [패킷5]               ← 영향 없이 정상 수신!
```

#### 0-RTT 연결 설정

```
HTTP/1.1 + TLS 1.2:  TCP(1 RTT) + TLS(2 RTT) = 3 RTT
HTTP/2   + TLS 1.3:  TCP(1 RTT) + TLS(1 RTT) = 2 RTT
HTTP/3   + QUIC:     QUIC+TLS 통합(1 RTT)     = 1 RTT
HTTP/3   재연결:      0-RTT                     = 0 RTT ← 이전 세션 키 재사용
```

> ⚠️ 0-RTT는 **리플레이 공격**에 취약하므로 멱등한 요청(GET)에만 사용해야 한다.

---

### 2-4. HTTPS와 TLS

#### 대칭키 vs 비대칭키

| 구분 | 대칭키 (AES) | 비대칭키 (RSA/ECDHE) |
|------|-------------|---------------------|
| 키 개수 | 1개 (공유) | 2개 (공개키 + 개인키) |
| 속도 | 빠름 (약 1000배) | 느림 |
| 용도 | 데이터 암호화 | 키 교환, 디지털 서명 |
| TLS 역할 | 실제 통신 데이터 암호화 | 대칭키를 안전하게 교환 |

#### TLS 1.2 핸드셰이크

```
클라이언트                                    서버
   │                                           │
   │── ClientHello ──────────────────────────>│  (1) 지원 암호 스위트, 랜덤값
   │                                           │
   │<── ServerHello ─────────────────────────│  (2) 선택된 암호 스위트, 랜덤값
   │<── Certificate ─────────────────────────│  (3) 서버 인증서 (공개키 포함)
   │<── ServerKeyExchange ───────────────────│  (4) DH 파라미터
   │<── ServerHelloDone ─────────────────────│  (5)
   │                                           │
   │── ClientKeyExchange ────────────────────>│  (6) Pre-Master Secret (공개키로 암호화)
   │── ChangeCipherSpec ─────────────────────>│  (7) 이후 암호화 통신 시작 알림
   │── Finished ─────────────────────────────>│  (8) 핸드셰이크 검증
   │                                           │
   │<── ChangeCipherSpec ────────────────────│  (9)
   │<── Finished ────────────────────────────│  (10)
   │                                           │
   │══ 대칭키로 암호화된 애플리케이션 데이터 ══│
```

**총 2 RTT 소요**

#### TLS 1.3 핸드셰이크 (개선)

```
클라이언트                                    서버
   │                                           │
   │── ClientHello ──────────────────────────>│  (1) 지원 암호 스위트 + 키 공유 파라미터
   │   (+ key_share, supported_versions)       │      ← 키 교환을 첫 메시지에 포함!
   │                                           │
   │<── ServerHello ─────────────────────────│  (2) 선택된 암호 스위트 + 키 공유
   │<── EncryptedExtensions ─────────────────│  (3) ← 여기서부터 암호화!
   │<── Certificate ─────────────────────────│  (4)
   │<── CertificateVerify ──────────────────│  (5)
   │<── Finished ────────────────────────────│  (6)
   │                                           │
   │── Finished ─────────────────────────────>│  (7)
   │                                           │
   │══ 대칭키로 암호화된 애플리케이션 데이터 ══│
```

**총 1 RTT 소요** — TLS 1.2 대비 1 RTT 절감

#### TLS 1.2 vs 1.3 비교

| 항목 | TLS 1.2 | TLS 1.3 |
|------|---------|---------|
| 핸드셰이크 RTT | 2 RTT | 1 RTT (0-RTT 재연결) |
| 키 교환 | RSA 또는 DHE | **ECDHE만** (전방 비밀성 필수) |
| 암호 스위트 | 37개 이상 | 5개로 축소 |
| 암호화 시작 시점 | 핸드셰이크 완료 후 | ServerHello 직후 |
| 취약 알고리즘 | RC4, SHA-1, CBC 허용 | 모두 제거 |

#### 인증서 검증 과정 (Certificate Chain)

```
Root CA (브라우저에 내장)
  │
  ├── 서명 ──> Intermediate CA 인증서
  │              │
  │              ├── 서명 ──> 서버 인증서 (example.com)
  │              │
  │              └── 검증: 서버 인증서의 서명을 Intermediate CA 공개키로 검증
  │
  └── 검증: Intermediate CA 인증서의 서명을 Root CA 공개키로 검증
```

1. 서버가 인증서 체인 전송
2. 클라이언트가 체인을 역순으로 검증
3. Root CA까지 신뢰 체인이 연결되면 인증 성공
4. OCSP/CRL로 인증서 폐기 여부 확인

---

### 2-5. HTTP 캐싱

#### 캐싱 흐름 개요

```
클라이언트                    캐시(브라우저/CDN)                 서버
   │                              │                              │
   │── GET /api/data ───────────>│                              │
   │                              │── 캐시 미스 ──>              │
   │                              │              GET /api/data ─>│
   │                              │<── 200 OK + Cache-Control ──│
   │<── 200 OK (캐시 저장) ──────│                              │
   │                              │                              │
   │── GET /api/data ───────────>│                              │
   │<── 200 OK (캐시 히트!) ─────│  ← 서버 요청 없이 즉시 응답   │
   │                              │                              │
   │── GET /api/data ───────────>│  (캐시 만료)                  │
   │                              │── If-None-Match: "abc123" ──>│
   │                              │<── 304 Not Modified ────────│
   │<── 200 OK (캐시 재사용) ────│  ← 본문 전송 없이 캐시 갱신   │
```

#### Cache-Control 헤더

```http
# 강력한 캐싱 (정적 자산)
Cache-Control: public, max-age=31536000, immutable

# API 응답 (재검증 필수)
Cache-Control: private, no-cache, must-revalidate

# 캐싱 금지 (민감 데이터)
Cache-Control: no-store

# CDN 캐싱 분리
Cache-Control: public, max-age=0, s-maxage=3600
```

| 디렉티브 | 의미 |
|----------|------|
| `public` | CDN 등 공유 캐시에 저장 가능 |
| `private` | 브라우저 캐시에만 저장 |
| `max-age=N` | N초 동안 신선(fresh)한 것으로 간주 |
| `s-maxage=N` | 공유 캐시(CDN)에서의 max-age (max-age보다 우선) |
| `no-cache` | 캐시 저장은 하되, 사용 전 반드시 서버에 재검증 |
| `no-store` | 어떤 캐시에도 저장하지 않음 |
| `must-revalidate` | 만료 후 반드시 서버에 재검증 |
| `immutable` | max-age 내에서는 재검증 요청도 하지 않음 |

#### ETag와 조건부 요청

```http
# 서버 응답 (최초)
HTTP/1.1 200 OK
ETag: "a1b2c3d4"
Cache-Control: no-cache

# 클라이언트 재검증 요청
GET /api/data HTTP/1.1
If-None-Match: "a1b2c3d4"

# 서버 응답 (변경 없음) → 본문 없이 헤더만 전송
HTTP/1.1 304 Not Modified
ETag: "a1b2c3d4"
```

#### Last-Modified와 조건부 요청

```http
# 서버 응답 (최초)
HTTP/1.1 200 OK
Last-Modified: Wed, 21 Oct 2024 07:28:00 GMT

# 클라이언트 재검증 요청
GET /style.css HTTP/1.1
If-Modified-Since: Wed, 21 Oct 2024 07:28:00 GMT

# 서버 응답 (변경 없음)
HTTP/1.1 304 Not Modified
```

> ETag vs Last-Modified: ETag가 더 정확함 (1초 이내 변경 감지 가능, 내용 기반 비교). 둘 다 있으면 ETag 우선.

#### 캐시 무효화 전략

| 전략 | 방법 | 사용 사례 |
|------|------|-----------|
| 파일명 해싱 | `app.3f2a1b.js` | 정적 자산 (Webpack, Vite 빌드) |
| 쿼리 스트링 | `style.css?v=2` | 간단한 버전 관리 (일부 CDN에서 비효율) |
| Cache-Control 조합 | `no-cache` + ETag | API 응답 |
| CDN Purge API | CloudFront Invalidation | 긴급 콘텐츠 업데이트 |
| Surrogate-Key | 태그 기반 퍼지 | Fastly 등 고급 CDN |

---

## 3. 예시

### 예시 1: TLS 1.3 핸드셰이크 시퀀스 (상세)

```
시간 ──────────────────────────────────────────────────>

클라이언트                                         서버
   │                                                │
   │  ① ClientHello                                 │
   │  - 클라이언트 랜덤 (32바이트)                    │
   │  - 지원 암호 스위트:                             │
   │    TLS_AES_256_GCM_SHA384                      │
   │    TLS_CHACHA20_POLY1305_SHA256                │
   │  - supported_versions: TLS 1.3                 │
   │  - key_share: ECDHE 공개키 (x25519)            │
   │  ─────────────────────────────────────────────>│
   │                                                │
   │  ② ServerHello                                 │
   │  - 서버 랜덤 (32바이트)                          │
   │  - 선택: TLS_AES_256_GCM_SHA384               │
   │  - key_share: ECDHE 공개키 (x25519)            │
   │  <─────────────────────────────────────────────│
   │                                                │
   │  ┌─── 여기서부터 모든 데이터 암호화 ───┐         │
   │  │                                    │         │
   │  │ ③ EncryptedExtensions              │         │
   │  │ ④ Certificate (서버 인증서)         │         │
   │  │ ⑤ CertificateVerify (서명)         │         │
   │  │ ⑥ Finished (MAC)                   │         │
   │  <─────────────────────────────────────────────│
   │  │                                    │         │
   │  │ ⑦ Finished (MAC)                   │         │
   │  ─────────────────────────────────────────────>│
   │  └────────────────────────────────────┘         │
   │                                                │
   │  ═══ 애플리케이션 데이터 (대칭키 AES-256-GCM) ═══│
```

**핵심 포인트**: 클라이언트가 첫 메시지에 키 교환 파라미터를 포함하여 1 RTT만에 완료.

### 예시 2: HTTP/1.1 vs HTTP/2 성능 비교

```
6개의 리소스를 로드하는 시나리오 (각 100ms 소요)

HTTP/1.1 (6개 연결, 브라우저 제한):
  연결1: ──[리소스1: 100ms]──[리소스4: 100ms]──
  연결2: ──[리소스2: 100ms]──[리소스5: 100ms]──
  연결3: ──[리소스3: 100ms]──[리소스6: 100ms]──
  총 시간: ~200ms (최대 6개 병렬 연결, 2라운드)

HTTP/2 (1개 연결, 멀티플렉싱):
  스트림1: ──[리소스1]──
  스트림2: ──[리소스2]──
  스트림3: ──[리소스3]──  모두 동시에 인터리빙
  스트림4: ──[리소스4]──
  스트림5: ──[리소스5]──
  스트림6: ──[리소스6]──
  총 시간: ~100ms (단일 연결에서 모두 병렬)
```

| 지표 | HTTP/1.1 | HTTP/2 |
|------|----------|--------|
| TCP 연결 수 | 도메인당 6개 | 1개 |
| 헤더 크기 (반복 요청) | 매번 전체 전송 (~800B) | HPACK 압축 (~20B) |
| HOL Blocking | 연결 단위 | 스트림 단위 (TCP 레벨은 여전) |
| 서버 푸시 | ❌ | ✅ (현재는 비권장) |

### 예시 3: 캐시 헤더 설정 (실무)

```nginx
# Nginx 설정 예시

# 정적 자산 (해시된 파일명) - 1년 캐싱
location ~* \.(js|css|png|jpg|svg|woff2)$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
}

# HTML 파일 - 항상 재검증
location ~* \.html$ {
    add_header Cache-Control "no-cache";
    etag on;
}

# API 응답 - 캐싱 금지
location /api/ {
    add_header Cache-Control "no-store";
    add_header Pragma "no-cache";  # HTTP/1.0 하위 호환
}

# CDN 캐싱 분리 - 브라우저 0초, CDN 1시간
location /content/ {
    add_header Cache-Control "public, max-age=0, s-maxage=3600";
    add_header Surrogate-Control "max-age=3600";
}
```

---

## 4. CS 활용

### 4-1. CDN 캐싱 아키텍처

```
사용자 (서울)                    사용자 (도쿄)
     │                               │
     ▼                               ▼
┌──────────┐                   ┌──────────┐
│ Edge POP │                   │ Edge POP │
│  (서울)   │                   │  (도쿄)   │
└────┬─────┘                   └────┬─────┘
     │ 캐시 미스 시                   │
     ▼                               ▼
┌─────────────────────────────────────────┐
│           Origin Server (미국)           │
└─────────────────────────────────────────┘
```

- `s-maxage`로 CDN 캐시 TTL을 브라우저와 분리 관리
- `Vary` 헤더로 Accept-Encoding, Accept-Language별 캐시 분리
- `Surrogate-Key`로 태그 기반 선택적 퍼지 (예: 특정 상품 관련 캐시만 무효화)

### 4-2. API 응답 캐싱 전략

```
# 변경이 드문 데이터 (국가 목록 등)
Cache-Control: public, max-age=86400
ETag: "v1-countries-hash"

# 사용자별 데이터 (프로필)
Cache-Control: private, no-cache
ETag: "user-123-abc"

# 실시간 데이터 (주식 가격)
Cache-Control: no-store

# 조건부 캐싱 패턴 (Express.js)
app.get('/api/products/:id', (req, res) => {
  const product = getProduct(req.params.id);
  const etag = generateETag(product);

  if (req.headers['if-none-match'] === etag) {
    return res.status(304).end();  // 본문 전송 생략 → 대역폭 절약
  }

  res.set('ETag', etag);
  res.set('Cache-Control', 'private, max-age=0, must-revalidate');
  res.json(product);
});
```

### 4-3. mTLS (Mutual TLS) — 마이크로서비스 간 통신

일반 TLS는 서버만 인증하지만, mTLS는 **클라이언트도 인증서를 제출**한다.

```
서비스 A (클라이언트)                    서비스 B (서버)
     │                                      │
     │── ClientHello ─────────────────────>│
     │<── ServerHello + 서버 인증서 ────────│
     │<── CertificateRequest ──────────────│  ← 클라이언트 인증서 요청!
     │                                      │
     │── 클라이언트 인증서 ────────────────>│  ← 서비스 A의 신원 증명
     │── CertificateVerify ───────────────>│
     │── Finished ────────────────────────>│
     │<── Finished ────────────────────────│
     │                                      │
     │══ 양방향 인증된 암호화 통신 ═════════│
```

**활용 사례**:
- Kubernetes 서비스 메시 (Istio, Linkerd) — 사이드카 프록시가 자동으로 mTLS 처리
- Zero Trust 네트워크 — 네트워크 위치가 아닌 인증서 기반 신뢰
- API Gateway ↔ 내부 서비스 간 통신 보안

---

## 5. 면접 질문 & 답변

### Q1. HTTP/1.1, HTTP/2, HTTP/3의 핵심 차이점을 설명하세요.

**A:**

HTTP/1.1은 텍스트 기반 프로토콜로 Keep-Alive를 통해 TCP 연결을 재사용하지만, 하나의 연결에서 요청-응답이 순차적으로 처리되어 **HOL Blocking**이 발생합니다.

HTTP/2는 바이너리 프레이밍을 도입하여 하나의 TCP 연결에서 **멀티플렉싱**으로 여러 스트림을 동시 처리합니다. HPACK으로 헤더를 압축하여 반복 전송을 줄입니다. 하지만 TCP 레벨의 HOL Blocking은 여전히 존재합니다 — TCP 패킷 하나가 손실되면 모든 스트림이 대기합니다.

HTTP/3는 TCP 대신 **QUIC(UDP 기반)**을 사용합니다. 각 스트림이 독립적이므로 하나의 스트림에서 패킷 손실이 발생해도 다른 스트림에 영향을 주지 않아 TCP 레벨 HOL Blocking을 완전히 해결합니다. TLS 1.3이 프로토콜에 내장되어 연결 설정이 1 RTT, 재연결 시 0-RTT로 가능합니다.

---

### Q2. HTTPS에서 데이터가 암호화되는 전체 과정을 설명하세요.

**A:**

1. **TCP 연결**: 3-way handshake로 TCP 연결 수립 (HTTP/3는 이 단계 없음)
2. **TLS 핸드셰이크 시작**: 클라이언트가 ClientHello로 지원하는 암호 스위트와 TLS 버전을 전송
3. **서버 인증**: 서버가 인증서를 전송하고, 클라이언트가 인증서 체인을 Root CA까지 검증
4. **키 교환**: ECDHE(비대칭키)를 사용하여 양측이 동일한 **Pre-Master Secret**을 도출. 이를 기반으로 **세션 키(대칭키)**를 생성
5. **암호화 통신**: 이후 모든 HTTP 데이터는 세션 키(AES-GCM 등)로 대칭 암호화하여 전송

비대칭키는 키 교환에만 사용하고, 실제 데이터 암호화는 대칭키로 수행합니다. 이는 비대칭키 암호화가 대칭키보다 약 1000배 느리기 때문입니다.

---

### Q3. Cache-Control의 no-cache와 no-store의 차이는?

**A:**

`no-cache`는 이름과 달리 **캐시 저장을 허용**합니다. 다만 캐시된 응답을 사용하기 전에 반드시 서버에 **재검증(ETag/Last-Modified)**을 요청해야 합니다. 서버가 304 Not Modified를 응답하면 캐시를 재사용하여 본문 전송을 생략할 수 있습니다.

`no-store`는 응답을 **어떤 캐시에도 저장하지 않습니다**. 매 요청마다 서버에서 전체 응답을 새로 받아야 합니다. 개인정보, 금융 데이터 등 민감한 정보에 사용합니다.

실무에서 흔한 실수는 캐싱을 막으려고 `no-cache`를 쓰는 것입니다. 캐싱을 완전히 방지하려면 반드시 `no-store`를 사용해야 합니다.

```http
# ❌ 잘못된 예: 캐시에 저장됨 (재검증만 강제)
Cache-Control: no-cache

# ✅ 올바른 예: 캐시 저장 자체를 금지
Cache-Control: no-store
```

---

## 6. 핵심 질문 답변

### TLS 핸드셰이크에서 대칭키와 비대칭키를 둘 다 쓰는 이유는?

TLS는 **비대칭키로 대칭키를 안전하게 교환**하고, 이후 **대칭키로 실제 데이터를 암호화**하는 하이브리드 방식을 사용한다.

#### 왜 대칭키만 쓰면 안 되는가?

대칭키 암호화(AES)는 빠르지만, 통신 시작 전에 양측이 **같은 키를 공유**해야 한다. 인터넷에서 처음 만나는 클라이언트와 서버가 대칭키를 평문으로 교환하면 중간자(MITM)가 키를 탈취할 수 있다.

```
❌ 대칭키만 사용:
클라이언트 ──"대칭키는 ABC야"──> 공격자가 탈취! ──> 서버
```

#### 왜 비대칭키만 쓰면 안 되는가?

비대칭키(RSA, ECDHE)는 키 교환 문제를 해결하지만, 대칭키보다 **약 1000배 느리다**. 모든 HTTP 데이터를 비대칭키로 암호화하면 성능이 심각하게 저하된다.

```
❌ 비대칭키만 사용:
  AES-256-GCM:  ~1 GB/s  (대칭키)
  RSA-2048:     ~1 MB/s  (비대칭키)  ← 1000배 느림
```

#### 하이브리드 방식 (TLS의 해답)

```
✅ 실제 TLS 동작:

1단계 - 비대칭키로 키 교환 (느리지만 안전):
  클라이언트 ──ECDHE 공개키──> 서버
  클라이언트 <──ECDHE 공개키── 서버
  → 양측이 동일한 "공유 비밀(Shared Secret)"을 독립적으로 계산
  → 네트워크에 대칭키가 직접 전송되지 않음!

2단계 - 대칭키로 데이터 암호화 (빠르고 안전):
  공유 비밀 → HKDF → 세션 키(대칭키) 도출
  이후 모든 데이터를 AES-256-GCM으로 암호화
```

#### 전방 비밀성 (Forward Secrecy)

TLS 1.3은 ECDHE를 필수로 사용하여 **전방 비밀성**을 보장한다:
- 매 세션마다 새로운 임시 키 쌍을 생성
- 서버의 개인키가 유출되어도 **과거 세션의 데이터는 복호화 불가**
- TLS 1.2에서 RSA 키 교환을 사용하면 전방 비밀성이 없음 → TLS 1.3에서 제거된 이유

**결론**: 비대칭키의 **안전한 키 교환**과 대칭키의 **빠른 데이터 암호화**를 결합하여, 보안과 성능이라는 두 가지 요구사항을 동시에 충족하는 것이 TLS의 핵심 설계 원리이다.
