# Day 54 - 시스템 설계: API 설계 — 멱등성, 페이지네이션, Rate Limiter

> 71일 CS 커리큘럼 — Day 54

---

## 1. 핵심 질문

> **PUT이 멱등(idempotent)하고 POST가 멱등하지 않은 이유는 무엇인가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 HTTP 스펙과 실무 관점 모두를 다루며 상세히 설명한다.

---

## 2. 개념 설명

### 2-1. API 설계 원칙

#### 일관성 (Consistency)

- **명명 규칙 통일**: 리소스는 복수 명사(`/users`, `/orders`), 행위는 HTTP 메서드로 표현
- **응답 구조 통일**: 모든 엔드포인트가 동일한 envelope 형식 사용

```json
{
  "status": "success",
  "data": { ... },
  "meta": { "page": 1, "total": 100 }
}
```

```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "이메일 형식이 올바르지 않습니다.",
    "details": [{ "field": "email", "reason": "invalid_format" }]
  }
}
```

#### 버전 관리 (Versioning)

| 방식 | 예시 | 장점 | 단점 |
|------|------|------|------|
| URI | `/v1/users` | 직관적, 캐싱 용이 | URL 오염 |
| Header | `Accept: application/vnd.api+json;version=1` | URL 깔끔 | 테스트 불편 |
| Query | `/users?version=1` | 간단 | 캐싱 키 복잡 |

#### 에러 응답 설계

- HTTP 상태 코드를 의미에 맞게 사용 (400, 401, 403, 404, 409, 422, 429, 500)
- 에러 코드는 기계가 읽을 수 있는 문자열, 메시지는 사람이 읽을 수 있는 문자열
- `details` 배열로 필드별 검증 오류 전달

#### HATEOAS (Hypermedia as the Engine of Application State)

클라이언트가 다음에 수행할 수 있는 행동을 응답에 링크로 포함:

```json
{
  "data": { "id": 1, "name": "Alice", "status": "active" },
  "links": {
    "self": "/users/1",
    "deactivate": "/users/1/deactivate",
    "orders": "/users/1/orders"
  }
}
```

> REST 성숙도 모델(Richardson Maturity Model) Level 3에 해당하며, 클라이언트-서버 결합도를 낮춘다.

---

### 2-2. 멱등성 (Idempotency)

#### 정의

> 동일한 요청을 한 번 보내든 여러 번 보내든 **서버의 상태가 동일**하게 유지되는 성질.

#### HTTP 메서드별 멱등성

```
┌──────────┬──────────┬──────────────────────────────────────┐
│  메서드   │ 멱등성   │ 설명                                  │
├──────────┼──────────┼──────────────────────────────────────┤
│ GET      │ ✅ Yes   │ 읽기 전용, 서버 상태 변경 없음          │
│ PUT      │ ✅ Yes   │ 전체 교체 → 같은 요청 반복해도 결과 동일  │
│ DELETE   │ ✅ Yes   │ 이미 삭제된 리소스 재삭제 → 상태 동일     │
│ PATCH    │ ⚠️ 조건부 │ 구현에 따라 다름 (상대값 증가 등은 비멱등) │
│ POST     │ ❌ No    │ 매 요청마다 새 리소스 생성 가능           │
│ HEAD     │ ✅ Yes   │ GET과 동일하나 본문 없음                 │
│ OPTIONS  │ ✅ Yes   │ 서버 상태 변경 없음                     │
└──────────┴──────────┴──────────────────────────────────────┘
```

#### 왜 중요한가?

1. **네트워크 장애 시 재시도**: 타임아웃 후 클라이언트가 같은 요청을 재전송할 때, 멱등한 요청은 안전하게 재시도 가능
2. **분산 시스템**: 메시지 큐에서 중복 전달(at-least-once delivery) 시 멱등성이 보장되면 부작용 없음
3. **결제/주문**: 이중 결제 방지를 위해 Idempotency Key 패턴 필수

#### Idempotency Key 패턴

```
Client                          Server
  │                               │
  │── POST /payments ────────────▶│
  │   Idempotency-Key: abc-123    │
  │                               │──▶ Key 존재 확인
  │                               │    없음 → 처리 후 결과 저장
  │◀── 201 Created ──────────────│
  │                               │
  │── POST /payments ────────────▶│  (재시도)
  │   Idempotency-Key: abc-123    │
  │                               │──▶ Key 존재 확인
  │                               │    있음 → 저장된 결과 반환
  │◀── 201 Created (캐시) ───────│
```

---

### 2-3. 페이지네이션 (Pagination)

#### Offset 기반

```
GET /posts?offset=20&limit=10
```

```
┌─────────────────────────────────────┐
│  DB: SELECT * FROM posts            │
│       ORDER BY created_at DESC      │
│       LIMIT 10 OFFSET 20           │
└─────────────────────────────────────┘
```

| 장점 | 단점 |
|------|------|
| 구현 간단 | 대량 데이터에서 OFFSET 성능 저하 (O(n)) |
| 임의 페이지 접근 가능 | 데이터 삽입/삭제 시 중복·누락 발생 |

#### Cursor 기반

```
GET /posts?cursor=eyJpZCI6MTAwfQ==&limit=10
```

```
┌─────────────────────────────────────────┐
│  DB: SELECT * FROM posts                │
│       WHERE id < :cursor_id             │
│       ORDER BY id DESC                  │
│       LIMIT 10                          │
└─────────────────────────────────────────┘
```

| 장점 | 단점 |
|------|------|
| 일관된 성능 (인덱스 활용) | 임의 페이지 접근 불가 |
| 실시간 데이터에서 중복·누락 없음 | 정렬 기준 변경 어려움 |

#### Keyset Pagination

Cursor 기반의 변형으로, 복합 키를 사용:

```sql
-- (created_at, id) 복합 인덱스 활용
SELECT * FROM posts
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

> 정렬 기준이 고유하지 않을 때(예: created_at 중복) id를 tie-breaker로 사용하여 정확한 페이지네이션 보장.

#### 비교 요약

```
              Offset          Cursor/Keyset
성능          O(offset+limit)  O(limit)
실시간 정합성  ❌ 취약          ✅ 안정
임의 접근      ✅ 가능          ❌ 불가
구현 복잡도    낮음             중간
추천 사례      관리자 대시보드   피드, 무한 스크롤
```

---

### 2-4. Rate Limiter

#### 왜 필요한가?

- **서비스 보호**: DDoS, 브루트포스 공격 방어
- **공정한 사용**: 특정 사용자의 과도한 요청으로 인한 서비스 품질 저하 방지
- **비용 제어**: 외부 API 호출 비용 관리

#### 알고리즘 비교

**1) Token Bucket**

```
┌─────────────────────────────┐
│  Bucket (capacity: 10)      │
│  ████████░░  (8 tokens)     │
│                             │
│  Refill: 1 token/sec        │
│  Request → 토큰 1개 소비     │
│  토큰 없음 → 429 거부        │
└─────────────────────────────┘
```

- 버스트 트래픽 허용 (버킷에 토큰이 쌓여 있으면 한꺼번에 사용 가능)
- AWS API Gateway, Stripe가 사용

**2) Leaky Bucket**

```
┌─────────────────────────────┐
│  Queue (capacity: 10)       │
│  ▼ 요청 유입 (가변 속도)     │
│  │ │ │ │ │ │               │
│  └─┴─┴─┴─┴─┘               │
│       ▼                     │
│  처리: 고정 속도 (1 req/sec) │
└─────────────────────────────┘
```

- 출력 속도 일정 → 트래픽 평탄화
- 버스트 허용 안 함

**3) Fixed Window Counter**

```
시간 ──▶
│ Window 1 (00:00~01:00) │ Window 2 (01:00~02:00) │
│  count: 8 / limit: 10  │  count: 3 / limit: 10  │

⚠️ 경계 문제: 00:59에 10개 + 01:01에 10개 = 1분간 20개 통과
```

**4) Sliding Window Log**

```
요청 타임스탬프를 정렬된 로그에 저장:
[12:00:01, 12:00:15, 12:00:32, 12:00:45, 12:01:02]

현재 시각 기준 윈도우(1분) 내 요청 수 계산
→ 정확하지만 메모리 사용량 높음
```

**5) Sliding Window Counter**

```
Fixed Window + 가중 평균으로 경계 문제 해결:

이전 윈도우 count: 7, 현재 윈도우 count: 3
현재 윈도우 경과 비율: 30%

추정 요청 수 = 7 × (1 - 0.3) + 3 = 7.9
→ limit(10) 이하이므로 허용
```

#### 알고리즘 비교표

```
┌──────────────────────┬────────┬──────────┬───────────┐
│ 알고리즘              │ 정확도 │ 메모리    │ 버스트 허용 │
├──────────────────────┼────────┼──────────┼───────────┤
│ Token Bucket         │ 중     │ 낮음     │ ✅         │
│ Leaky Bucket         │ 중     │ 낮음     │ ❌         │
│ Fixed Window         │ 낮     │ 매우 낮음 │ ⚠️ 경계    │
│ Sliding Window Log   │ 높     │ 높음     │ ❌         │
│ Sliding Window Counter│ 중상  │ 낮음     │ ⚠️ 근사    │
└──────────────────────┴────────┴──────────┴───────────┘
```

#### 분산 Rate Limiting

단일 서버가 아닌 여러 서버에서 Rate Limit을 공유해야 할 때:

```
┌──────────┐   ┌──────────┐   ┌──────────┐
│ Server 1 │   │ Server 2 │   │ Server 3 │
└────┬─────┘   └────┬─────┘   └────┬─────┘
     │              │              │
     └──────────┬───┴──────────────┘
                ▼
        ┌──────────────┐
        │  Redis 중앙   │
        │  카운터 저장소  │
        └──────────────┘
```

- **Redis**: `INCR` + `EXPIRE`로 원자적 카운터 관리
- **Race Condition 방지**: Lua 스크립트로 원자적 실행
- **Sticky Session**: 로드밸런서에서 같은 사용자를 같은 서버로 라우팅 (비추천 — 확장성 저하)

---

### 2-5. API 보안

#### 인증 (Authentication)

| 방식 | 설명 | 사용 사례 |
|------|------|-----------|
| API Key | 헤더/쿼리로 키 전달 | 서버 간 통신, 공개 API |
| OAuth 2.0 | Access Token + Refresh Token | 사용자 대리 인증 |
| JWT | 자체 포함(self-contained) 토큰 | 마이크로서비스 간 인증 |

#### 입력 검증

- 모든 입력은 서버에서 반드시 검증 (클라이언트 검증은 UX용)
- SQL Injection, XSS 방지를 위한 이스케이핑/파라미터 바인딩
- 요청 본문 크기 제한 (`Content-Length` 검사)

#### CORS (Cross-Origin Resource Sharing)

```
브라우저 → OPTIONS /api/data (Preflight)
         Origin: https://example.com

서버 →   Access-Control-Allow-Origin: https://example.com
         Access-Control-Allow-Methods: GET, POST
         Access-Control-Max-Age: 86400
```

> `Access-Control-Allow-Origin: *`는 공개 API에서만 사용. 인증이 필요한 API는 반드시 특정 도메인 지정.

---

## 3. 예시 코드

### 3-1. RESTful API 설계 예제

```
# 사용자 리소스 CRUD
GET    /v1/users          # 목록 조회
POST   /v1/users          # 생성
GET    /v1/users/{id}     # 단건 조회
PUT    /v1/users/{id}     # 전체 수정
PATCH  /v1/users/{id}     # 부분 수정
DELETE /v1/users/{id}     # 삭제

# 중첩 리소스
GET    /v1/users/{id}/orders          # 사용자의 주문 목록
POST   /v1/users/{id}/orders          # 주문 생성

# 필터링, 정렬
GET    /v1/users?status=active&sort=-created_at&limit=20
```

### 3-2. 멱등성 보장 코드 (Python)

```python
import hashlib, json, redis

r = redis.Redis()
IDEMPOTENCY_TTL = 86400  # 24시간

def process_payment(idempotency_key: str, payload: dict) -> dict:
    cached = r.get(f"idem:{idempotency_key}")
    if cached:
        return json.loads(cached)

    # 락 획득 (중복 동시 요청 방지)
    lock = r.set(f"idem_lock:{idempotency_key}", "1", nx=True, ex=10)
    if not lock:
        raise Exception("Request in progress")

    try:
        result = {"payment_id": hashlib.sha256(
            idempotency_key.encode()).hexdigest()[:12], "status": "completed"}
        r.setex(f"idem:{idempotency_key}", IDEMPOTENCY_TTL, json.dumps(result))
        return result
    finally:
        r.delete(f"idem_lock:{idempotency_key}")
```

### 3-3. Cursor 페이지네이션 구현 (Python)

```python
import base64, json

def encode_cursor(last_id: int, last_created: str) -> str:
    return base64.urlsafe_b64encode(
        json.dumps({"id": last_id, "ts": last_created}).encode()
    ).decode()

def decode_cursor(cursor: str) -> dict:
    return json.loads(base64.urlsafe_b64decode(cursor))

def get_posts(cursor: str = None, limit: int = 10):
    if cursor:
        c = decode_cursor(cursor)
        query = "SELECT * FROM posts WHERE (created_at, id) < (%s, %s) "
        params = (c["ts"], c["id"])
    else:
        query = "SELECT * FROM posts "
        params = ()

    query += "ORDER BY created_at DESC, id DESC LIMIT %s"
    params += (limit + 1,)  # 1개 더 조회하여 next 존재 여부 확인

    rows = db.execute(query, params)
    has_next = len(rows) > limit
    items = rows[:limit]

    return {
        "data": items,
        "next_cursor": encode_cursor(
            items[-1]["id"], items[-1]["created_at"]
        ) if has_next else None
    }
```

### 3-4. Token Bucket 구현 (Python)

```python
import time

class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate  # tokens/sec
        self.last_refill = time.monotonic()

    def allow(self) -> bool:
        now = time.monotonic()
        self.tokens = min(self.capacity,
            self.tokens + (now - self.last_refill) * self.refill_rate)
        self.last_refill = now

        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

# 사용: 초당 5개 요청, 최대 10개 버스트
bucket = TokenBucket(capacity=10, refill_rate=5)
for _ in range(12):
    print("허용" if bucket.allow() else "거부(429)")
```

---

## 4. CS 활용

### 4-1. 공개 API 설계

- **문서화**: OpenAPI(Swagger) 스펙으로 자동 문서 생성
- **Rate Limit 헤더**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` 제공
- **Deprecation 정책**: `Sunset` 헤더로 폐기 일정 공지, 최소 6개월 유예 기간

### 4-2. 마이크로서비스 API Gateway

```
┌──────────┐
│  Client  │
└────┬─────┘
     ▼
┌──────────────────────────────────┐
│         API Gateway              │
│  ┌────────────────────────────┐  │
│  │ 인증 │ Rate Limit │ 라우팅  │  │
│  │ 로깅 │ 캐싱      │ 변환   │  │
│  └────────────────────────────┘  │
└──┬─────────┬─────────┬──────────┘
   ▼         ▼         ▼
┌──────┐ ┌──────┐ ┌──────┐
│User  │ │Order │ │Pay   │
│Svc   │ │Svc   │ │Svc   │
└──────┘ └──────┘ └──────┘
```

- **횡단 관심사 집중**: 인증, Rate Limiting, 로깅을 Gateway에서 처리
- **BFF 패턴**: Backend For Frontend — 클라이언트 유형별(웹/모바일) 전용 Gateway
- **서비스 디스커버리**: Gateway가 서비스 레지스트리를 통해 동적으로 라우팅

### 4-3. A/B 테스트와 API 버전

- API 버전을 활용하여 새 기능을 특정 사용자 그룹에만 노출
- Feature Flag + API 버전 조합으로 점진적 롤아웃
- 카나리 배포: 새 버전 API를 트래픽의 5%에만 라우팅 후 모니터링

---

## 5. 면접 질문 & 답변

### Q1. Offset 페이지네이션의 문제점과 대안은?

**A:**

Offset 페이지네이션은 두 가지 핵심 문제가 있다:

1. **성능**: `OFFSET N`은 DB가 N개의 행을 읽고 버리는 작업이므로 페이지가 깊어질수록 O(N) 성능 저하
2. **데이터 정합성**: 페이지 조회 중 새 데이터가 삽입되면 같은 항목이 중복 노출되거나 누락됨

대안으로 **Cursor 기반 페이지네이션**을 사용한다. 마지막으로 조회한 레코드의 고유 식별자(또는 복합 키)를 커서로 사용하여 `WHERE id < :cursor` 조건으로 조회한다. 인덱스를 활용하므로 일정한 성능을 보장하고, 데이터 변경에도 정합성이 유지된다. 단, 임의 페이지 접근이 불가능하므로 무한 스크롤 UI에 적합하다.

---

### Q2. 분산 환경에서 Rate Limiting을 어떻게 구현하는가?

**A:**

분산 환경에서는 각 서버가 독립적으로 카운터를 관리하면 전체 제한이 `서버 수 × limit`으로 늘어나는 문제가 있다. 해결 방법:

1. **중앙 저장소(Redis)**: 모든 서버가 Redis의 공유 카운터를 사용. `INCR` + `EXPIRE`를 Lua 스크립트로 원자적 실행하여 Race Condition 방지
2. **Sliding Window Counter**: Redis의 `MULTI/EXEC` 또는 Lua 스크립트로 이전/현재 윈도우 카운터를 원자적으로 읽고 가중 평균 계산
3. **로컬 + 동기화**: 각 서버가 로컬 카운터를 유지하되 주기적으로 중앙 저장소와 동기화 (정확도 ↓, 성능 ↑)

실무에서는 Redis 기반 Token Bucket이 가장 널리 사용되며, 네트워크 지연을 고려하여 약간의 초과 허용(soft limit)을 두는 것이 일반적이다.

---

### Q3. API 버전 관리 전략 중 어떤 것을 선택해야 하는가?

**A:**

상황에 따라 다르지만 일반적인 가이드라인:

- **URI 버전 (`/v1/`)**: 가장 직관적이고 캐싱이 쉬움. 공개 API에서 가장 많이 사용 (GitHub, Stripe). 단, 버전이 많아지면 URL이 복잡해짐
- **Header 버전**: URL을 깔끔하게 유지하고 싶을 때. 내부 마이크로서비스 간 통신에 적합. 단, 브라우저에서 직접 테스트하기 어려움
- **Query 버전**: 간단하지만 CDN 캐싱 키가 복잡해지고, 버전 파라미터 누락 시 기본 동작 정의 필요

실무 권장: 공개 API는 URI 버전, 내부 서비스는 Header 버전. 어떤 방식이든 **하위 호환성(backward compatibility)**을 최우선으로 유지하고, 파괴적 변경(breaking change)은 새 버전으로만 도입한다.

---

## 6. 핵심 질문 답변: PUT이 멱등하고 POST가 멱등하지 않은 이유

### HTTP 스펙 관점 (RFC 7231)

**PUT**은 "대상 리소스의 상태를 요청 본문으로 **교체(replace)**"하는 메서드다.

```
PUT /users/42
{ "name": "Alice", "email": "alice@example.com" }
```

이 요청을 1번 보내든 10번 보내든, `/users/42`의 상태는 항상 `{ name: "Alice", email: "alice@example.com" }`이다. 즉, `f(x) = f(f(x))` — 같은 입력에 대해 서버 상태가 동일하게 수렴한다.

**POST**는 "대상 리소스에 따라 요청 본문을 **처리(process)**"하는 메서드다.

```
POST /users
{ "name": "Alice", "email": "alice@example.com" }
```

첫 번째 요청 → `id: 1`인 사용자 생성
두 번째 요청 → `id: 2`인 사용자 생성 (서버 상태가 변경됨)

### 실무 관점

| 관점 | PUT | POST |
|------|-----|------|
| 리소스 식별 | 클라이언트가 URI 지정 (`/users/42`) | 서버가 URI 결정 (`/users` → 201 + Location) |
| 반복 실행 | 같은 상태로 덮어쓰기 | 매번 새 리소스 생성 가능 |
| 재시도 안전성 | ✅ 안전 | ❌ 이중 생성 위험 |
| 네트워크 장애 | 타임아웃 시 그냥 재시도 | Idempotency Key 필요 |

### 핵심 정리

```
PUT  → "이 리소스를 이 상태로 만들어라" (선언적, 결과 지향)
POST → "이 데이터를 처리해라"           (명령적, 행위 지향)
```

PUT은 **최종 상태를 선언**하므로 몇 번을 실행해도 결과가 같다. POST는 **행위를 요청**하므로 실행할 때마다 부작용(side effect)이 발생할 수 있다. 이것이 HTTP 스펙이 PUT을 멱등으로, POST를 비멱등으로 정의한 근본적인 이유다.

> ⚠️ 주의: PUT이 멱등하다는 것은 **스펙의 요구사항**이다. 서버 구현이 PUT에서 auto-increment 카운터를 증가시키는 등의 부작용을 넣으면 멱등성이 깨진다. 올바른 API 설계는 스펙의 의미론을 준수해야 한다.
