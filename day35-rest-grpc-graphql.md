# Day 35 - 네트워크: REST vs gRPC vs GraphQL, 직렬화 비교 (Protobuf, Avro)

> 71일 CS 커리큘럼 — Day 35 | 네트워크 통신 패러다임과 직렬화 포맷 비교

---

## 1. 핵심 질문

> **gRPC가 REST보다 빠른 구조적 이유는 무엇인가?**

이 질문에 대한 답은 문서 마지막 섹션(6장)에서 상세히 다룬다. 먼저 각 기술의 개념을 정확히 이해한 뒤 답변을 구성하자.

---

## 2. 개념 설명

### 2.1 REST (Representational State Transfer)

#### 핵심 원칙 (Roy Fielding, 2000)

| 원칙 | 설명 |
|------|------|
| **Uniform Interface** | URI로 자원을 식별하고, HTTP 메서드(GET/POST/PUT/DELETE)로 행위를 표현. 자원의 표현과 자원 자체를 분리 |
| **Stateless** | 각 요청은 독립적이며, 서버는 클라이언트 상태를 저장하지 않음. 모든 정보는 요청에 포함 |
| **Cacheable** | 응답에 캐시 가능 여부를 명시(Cache-Control, ETag). 네트워크 효율성 향상 |
| **Client-Server** | 클라이언트와 서버의 관심사 분리. 독립적 진화 가능 |
| **Layered System** | 중간 계층(프록시, 게이트웨이, CDN)을 투명하게 배치 가능 |
| **Code on Demand** | (선택) 서버가 클라이언트에 실행 가능한 코드를 전송 (예: JavaScript) |

#### Richardson Maturity Model

```
Level 3: Hypermedia Controls (HATEOAS) ← 진정한 REST
Level 2: HTTP Verbs (GET, POST, PUT, DELETE)
Level 1: Resources (/users, /orders)
Level 0: 단일 엔드포인트, RPC 스타일 (POST /api)
```

- **Level 0**: 하나의 URI에 모든 요청 → SOAP/XML-RPC와 유사
- **Level 1**: 자원별 URI 분리, 하지만 모든 요청이 POST
- **Level 2**: HTTP 메서드를 의미에 맞게 사용 (대부분의 "REST API"가 여기)
- **Level 3**: 응답에 다음 가능한 행동의 링크 포함 (HATEOAS)

```json
// Level 3 HATEOAS 응답 예시
{
  "id": 1,
  "name": "김철수",
  "links": [
    { "rel": "self", "href": "/users/1" },
    { "rel": "orders", "href": "/users/1/orders" },
    { "rel": "delete", "href": "/users/1", "method": "DELETE" }
  ]
}
```

#### 장단점

| 장점 | 단점 |
|------|------|
| 직관적이고 학습 곡선이 낮음 | Over-fetching / Under-fetching 문제 |
| HTTP 표준 기반 → 브라우저 호환 | 다수의 엔드포인트 관리 복잡 |
| 캐싱이 자연스러움 (GET) | 실시간 통신에 부적합 (폴링 필요) |
| 광범위한 도구/생태계 지원 | 텍스트 기반 JSON → 직렬화 오버헤드 |

### 2.2 gRPC (Google Remote Procedure Call)

#### 핵심 구조

```
┌──────────┐   HTTP/2 + Protobuf   ┌──────────┐
│  Client   │ ◄──────────────────► │  Server   │
│  (Stub)   │   바이너리 프레임      │ (Service) │
└──────────┘                       └──────────┘
     ↑                                   ↑
  자동 생성된 코드                    .proto에서 생성
  (.proto → 클라이언트 Stub)         (.proto → 서버 인터페이스)
```

#### HTTP/2 기반의 이점

| 특성 | HTTP/1.1 (REST) | HTTP/2 (gRPC) |
|------|-----------------|----------------|
| **연결 방식** | 요청당 연결 또는 Keep-Alive | 단일 TCP 연결에서 멀티플렉싱 |
| **헤더 처리** | 매 요청마다 텍스트 헤더 전송 | HPACK 압축으로 헤더 중복 제거 |
| **데이터 형식** | 텍스트 (JSON/XML) | 바이너리 프레임 |
| **서버 푸시** | 불가 (폴링/SSE/WebSocket 필요) | 네이티브 지원 |
| **Head-of-Line Blocking** | 존재 (파이프라이닝 한계) | 스트림 단위 독립 처리로 해결 |

#### 4가지 스트리밍 패턴

```protobuf
service UserService {
  // 1. Unary: 단일 요청 → 단일 응답 (REST와 유사)
  rpc GetUser(UserRequest) returns (UserResponse);

  // 2. Server Streaming: 단일 요청 → 스트림 응답 (실시간 피드)
  rpc ListUsers(ListRequest) returns (stream UserResponse);

  // 3. Client Streaming: 스트림 요청 → 단일 응답 (파일 업로드)
  rpc UploadLogs(stream LogEntry) returns (UploadResult);

  // 4. Bidirectional Streaming: 양방향 스트림 (채팅)
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}
```

#### 코드 생성 워크플로우

```
user.proto  ──→  protoc 컴파일러  ──→  Java/Go/Python/... Stub 코드
                      │
                      ├── UserServiceGrpc.java (클라이언트 Stub)
                      ├── UserRequest.java     (메시지 클래스)
                      └── UserResponse.java    (메시지 클래스)
```

- `.proto` 파일 하나로 **다중 언어 클라이언트/서버 코드 자동 생성**
- 타입 안전성 보장, 수동 직렬화/역직렬화 코드 불필요
- 서버-클라이언트 간 **계약(Contract)** 역할

#### 장단점

| 장점 | 단점 |
|------|------|
| 높은 성능 (바이너리 + HTTP/2) | 브라우저 직접 호출 불가 (gRPC-Web 필요) |
| 강력한 타입 시스템 + 코드 생성 | 사람이 읽을 수 없는 바이너리 형식 |
| 양방향 스트리밍 네이티브 지원 | 디버깅이 REST보다 어려움 |
| 다중 언어 지원 (polyglot) | 학습 곡선이 높음 |

### 2.3 GraphQL (Facebook, 2015)

#### 핵심 개념

```
클라이언트가 필요한 데이터의 형태를 정확히 명시하여 요청
→ Over-fetching / Under-fetching 문제 해결
```

#### 스키마 정의 (SDL: Schema Definition Language)

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  product: String!
  amount: Int!
}

type Query {
  user(id: ID!): User
  users: [User!]!
}

type Mutation {
  createUser(name: String!, email: String!): User!
  deleteUser(id: ID!): Boolean!
}
```

#### 쿼리 vs 뮤테이션

```graphql
# Query: 데이터 조회 — 필요한 필드만 선택
query {
  user(id: "1") {
    name
    orders {
      product
    }
  }
}

# Mutation: 데이터 변경
mutation {
  createUser(name: "김철수", email: "cs@example.com") {
    id
    name
  }
}
```

#### Over-fetching / Under-fetching 해결

```
REST의 문제:
  GET /users/1        → { id, name, email, address, phone, ... }  ← Over-fetching (불필요한 필드)
  GET /users/1        → { id, name }  (주문 정보 없음)             ← Under-fetching
  GET /users/1/orders → 추가 요청 필요                             ← 추가 라운드트립

GraphQL의 해결:
  단일 요청으로 name + orders.product만 정확히 가져옴
```

#### N+1 문제와 DataLoader

```
문제 상황:
  users 10명 조회 → 1번 쿼리
  각 user의 orders 조회 → 10번 쿼리  (총 11번 = N+1)

DataLoader 해결:
  users 10명 조회 → 1번 쿼리
  10명의 orders를 배치로 조회 → 1번 쿼리 (WHERE user_id IN (...))
  총 2번 쿼리로 해결
```

```javascript
// DataLoader 사용 예시
const orderLoader = new DataLoader(async (userIds) => {
  const orders = await db.query(
    'SELECT * FROM orders WHERE user_id IN (?)', [userIds]
  );
  return userIds.map(id => orders.filter(o => o.userId === id));
});

// resolver에서 사용
const resolvers = {
  User: {
    orders: (user) => orderLoader.load(user.id) // 자동 배칭
  }
};
```

#### 장단점

| 장점 | 단점 |
|------|------|
| 클라이언트가 필요한 데이터만 요청 | 서버 구현 복잡도 증가 |
| 단일 엔드포인트 (POST /graphql) | HTTP 캐싱 어려움 (모든 요청이 POST) |
| 강력한 타입 시스템 + 자기 문서화 | N+1 문제 주의 필요 |
| 프론트엔드 개발 생산성 향상 | 파일 업로드 등 복잡한 작업 처리 번거로움 |

### 2.4 직렬화 비교 (개념과 차이점 중심)

> 직렬화(Serialization): 데이터 구조를 저장/전송 가능한 형태로 변환하는 과정

#### JSON (JavaScript Object Notation)

- **텍스트 기반**, 사람이 읽을 수 있음
- 스키마 없음 (선택적으로 JSON Schema 사용 가능)
- 언어/플랫폼 독립적, 웹 표준
- 파싱 시 문자열 → 타입 변환 오버헤드 존재

#### Protocol Buffers (Protobuf, Google)

- **바이너리 기반**, 사람이 읽을 수 없음
- `.proto` 파일로 스키마 정의 필수
- 필드 번호(tag) 기반 인코딩 → 필드명을 전송하지 않아 크기 절약
- 코드 생성으로 타입 안전한 직렬화/역직렬화

#### Apache Avro

- **바이너리 기반**, 스키마를 데이터와 함께 저장
- JSON으로 스키마 정의 (`.avsc`)
- **스키마 진화(Schema Evolution)** 에 가장 강력 — Reader/Writer 스키마 분리
- Hadoop/Kafka 생태계에서 널리 사용

#### 핵심 비교표

| 항목 | JSON | Protobuf | Avro |
|------|------|----------|------|
| **형식** | 텍스트 | 바이너리 | 바이너리 |
| **크기** | 큼 (필드명 포함) | 작음 (태그 번호만) | 작음 (스키마 별도) |
| **직렬화 속도** | 느림 | 빠름 | 빠름 |
| **사람 가독성** | ✅ 높음 | ❌ 불가 | ❌ 불가 |
| **스키마 필수** | ❌ 선택 | ✅ 필수 (.proto) | ✅ 필수 (.avsc) |
| **스키마 진화** | 약함 (비공식) | 보통 (필드 번호 유지) | 강함 (Reader/Writer 분리) |
| **코드 생성** | 불필요 | 필수 | 선택적 |
| **주요 사용처** | REST API, 웹 | gRPC, 내부 통신 | Kafka, 빅데이터 파이프라인 |

#### 크기 비교 예시 (동일 데이터)

```
데이터: { "id": 1, "name": "김철수", "email": "cs@example.com" }

JSON:    ~58 bytes  (필드명 + 따옴표 + 구분자 포함)
Protobuf: ~28 bytes  (태그 번호 + 값만, 필드명 없음)
Avro:    ~26 bytes  (스키마 별도 저장, 데이터만 직렬화)
```

#### 스키마 진화 비교

```
시나리오: "phone" 필드를 새로 추가

JSON:     새 필드 추가 시 구버전 클라이언트가 무시하면 OK, 공식 보장 없음
Protobuf: 새 필드 번호 할당 → 구버전은 unknown field로 무시 (하위 호환)
Avro:     Writer 스키마(신)와 Reader 스키마(구)를 비교하여 자동 해석 (가장 유연)
```

### 2.5 REST vs gRPC vs GraphQL 종합 비교

| 항목 | REST | gRPC | GraphQL |
|------|------|------|---------|
| **프로토콜** | HTTP/1.1 (주로) | HTTP/2 | HTTP/1.1 (주로) |
| **데이터 형식** | JSON (텍스트) | Protobuf (바이너리) | JSON (텍스트) |
| **성능** | 보통 | ⭐ 최고 | 보통 |
| **유연성** | 낮음 (고정 응답) | 낮음 (고정 스키마) | ⭐ 최고 (클라이언트 주도) |
| **학습 곡선** | ⭐ 낮음 | 높음 | 중간 |
| **타입 안전성** | 약함 (OpenAPI로 보완) | ⭐ 강함 (.proto) | 강함 (SDL) |
| **스트리밍** | 제한적 (SSE/WS) | ⭐ 네이티브 4종 | Subscription (WS) |
| **브라우저 지원** | ⭐ 완벽 | 제한적 (gRPC-Web) | ⭐ 완벽 |
| **캐싱** | ⭐ HTTP 캐싱 자연스러움 | 별도 구현 필요 | 별도 구현 필요 (Apollo 등) |
| **API 발견** | Swagger/OpenAPI | .proto 파일 | Introspection 쿼리 |
| **에러 처리** | HTTP 상태 코드 | gRPC 상태 코드 (16종) | 200 OK + errors 필드 |

#### 적합한 상황

| 상황 | 추천 기술 | 이유 |
|------|-----------|------|
| 공개 API (3rd party) | **REST** | 범용성, 낮은 진입 장벽, 캐싱 |
| 마이크로서비스 간 내부 통신 | **gRPC** | 고성능, 타입 안전, 스트리밍 |
| 모바일/프론트엔드 BFF | **GraphQL** | 유연한 데이터 요청, 네트워크 절약 |
| 실시간 양방향 통신 | **gRPC** | Bidirectional Streaming |
| 다양한 클라이언트 (웹/앱/IoT) | **GraphQL** | 각 클라이언트가 필요한 데이터만 요청 |
| 단순 CRUD 서비스 | **REST** | 구현 간단, 도구 풍부 |
| 고성능 데이터 파이프라인 | **gRPC + Avro/Protobuf** | 바이너리 직렬화 + 스트리밍 |

---

## 3. 예시: 같은 API를 REST / gRPC / GraphQL로 구현

> 시나리오: "사용자 ID로 사용자 정보와 주문 목록 조회"

### 3.1 REST 구현

```
GET /users/1
→ 응답:
{
  "id": 1,
  "name": "김철수",
  "email": "cs@example.com"
}

GET /users/1/orders
→ 응답:
[
  { "id": 101, "product": "키보드", "amount": 89000 }
]
```

- 2번의 HTTP 요청 필요 (Under-fetching)
- 또는 `/users/1?include=orders` 같은 커스텀 파라미터 필요

### 3.2 gRPC 구현

```protobuf
// user.proto
syntax = "proto3";

message UserRequest {
  int32 id = 1;
}

message Order {
  int32 id = 1;
  string product = 2;
  int32 amount = 3;
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
  repeated Order orders = 4;
}

service UserService {
  rpc GetUser(UserRequest) returns (UserResponse);
}
```

```python
# 자동 생성된 Stub으로 호출
import grpc
import user_pb2, user_pb2_grpc

channel = grpc.insecure_channel('localhost:50051')
stub = user_pb2_grpc.UserServiceStub(channel)
response = stub.GetUser(user_pb2.UserRequest(id=1))
print(response.name, response.orders)
```

### 3.3 GraphQL 구현

```graphql
# 단일 요청으로 필요한 데이터만 정확히 조회
query {
  user(id: "1") {
    name
    orders {
      product
      amount
    }
  }
}

# 응답:
{
  "data": {
    "user": {
      "name": "김철수",
      "orders": [
        { "product": "키보드", "amount": 89000 }
      ]
    }
  }
}
```

### 3.4 Protobuf 스키마 정의 상세 예제

```protobuf
syntax = "proto3";
package ecommerce;

// 열거형
enum OrderStatus {
  PENDING = 0;
  CONFIRMED = 1;
  SHIPPED = 2;
  DELIVERED = 3;
}

// 중첩 메시지
message Address {
  string street = 1;
  string city = 2;
  string zip_code = 3;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
  Address address = 4;           // 중첩 메시지
  repeated Order orders = 5;     // 반복 필드 (리스트)
  optional string phone = 6;     // 선택적 필드 (스키마 진화)
}

message Order {
  int32 id = 1;
  string product = 2;
  int32 amount = 3;
  OrderStatus status = 4;        // 열거형 사용
}
```

> **필드 번호 규칙**: 한번 할당된 번호는 변경/재사용 금지. 삭제된 필드는 `reserved`로 표시.

```protobuf
message User {
  reserved 7, 8;              // 삭제된 필드 번호
  reserved "old_field_name";  // 삭제된 필드 이름
}
```

---

## 4. CS 활용: 실무 아키텍처 패턴

### 4.1 마이크로서비스 간 통신 → gRPC

```
┌─────────────┐  gRPC   ┌─────────────┐  gRPC   ┌─────────────┐
│ Order Service│ ◄─────► │ User Service │ ◄─────► │Payment Svc  │
└─────────────┘         └─────────────┘         └─────────────┘
       │                        │
       └────── gRPC ────────────┘
```

- 서비스 간 **저지연, 고처리량** 통신 필요
- `.proto` 파일이 서비스 간 **계약(Contract)** 역할 → 독립 배포 가능
- 다중 언어 환경 (Go 서비스 ↔ Java 서비스) 에서 코드 생성으로 호환성 보장
- Server Streaming으로 실시간 이벤트 전달 가능

### 4.2 모바일 BFF (Backend For Frontend) → GraphQL

```
┌──────────┐                    ┌──────────────┐
│ 모바일 앱  │ ── GraphQL ──→   │  BFF (GraphQL │
│ (적은 대역폭)│  필요한 필드만     │   Gateway)   │
└──────────┘                    └──────┬───────┘
                                       │
┌──────────┐                    ┌──────┴───────┐
│ 웹 대시보드 │ ── GraphQL ──→   │  내부 REST /  │
│ (많은 데이터)│  다른 필드 조합    │  gRPC 서비스들 │
└──────────┘                    └──────────────┘
```

- 모바일: 대역폭 제한 → 필요한 필드만 요청하여 네트워크 절약
- 웹: 대시보드에 많은 데이터 필요 → 같은 스키마에서 더 많은 필드 요청
- 하나의 GraphQL 엔드포인트로 **다양한 클라이언트 요구사항** 충족

### 4.3 공개 API → REST

```
┌──────────────┐   REST (JSON)   ┌──────────────┐
│ 3rd Party App │ ◄────────────► │  Public API   │
│ (외부 개발자)   │   HTTP/1.1     │  Gateway      │
└──────────────┘                 └──────────────┘
```

- 외부 개발자의 **진입 장벽 최소화** (curl로 바로 테스트 가능)
- HTTP 캐싱, CDN 활용 용이
- Swagger/OpenAPI로 문서 자동 생성
- 버전 관리: `/v1/users`, `/v2/users`

### 4.4 하이브리드 아키텍처 (실무에서 가장 흔함)

```
외부 클라이언트 ──REST──→ API Gateway ──gRPC──→ 내부 서비스들
모바일 앱     ──GraphQL→ BFF Layer  ──gRPC──→ 내부 서비스들
```

- 외부: REST (범용성) 또는 GraphQL (유연성)
- 내부: gRPC (성능)
- **하나만 선택하는 것이 아니라, 계층별로 적합한 기술을 조합**

---

## 5. 면접 질문 & 답변

### Q1. REST API에서 Over-fetching과 Under-fetching이란 무엇이며, GraphQL은 이를 어떻게 해결하나요?

**A1.**

**Over-fetching**은 클라이언트가 필요하지 않은 데이터까지 응답에 포함되는 문제입니다. 예를 들어 사용자 이름만 필요한데 `GET /users/1`이 이름, 이메일, 주소, 전화번호 등 모든 필드를 반환합니다.

**Under-fetching**은 하나의 엔드포인트로 필요한 데이터를 모두 가져올 수 없어 추가 요청이 필요한 문제입니다. 사용자 정보와 주문 목록이 모두 필요하면 `/users/1`과 `/users/1/orders` 두 번 요청해야 합니다.

**GraphQL의 해결**: 클라이언트가 쿼리에서 필요한 필드를 정확히 명시합니다. `{ user(id: "1") { name, orders { product } } }` 처럼 단일 요청으로 name과 orders.product만 가져옵니다. 서버는 요청된 필드만 resolve하여 반환하므로 두 문제가 모두 해결됩니다.

단, GraphQL도 N+1 문제가 발생할 수 있으므로 DataLoader 같은 배칭 메커니즘을 함께 사용해야 합니다.

---

### Q2. 마이크로서비스 아키텍처에서 서비스 간 통신으로 gRPC를 선택하는 이유는?

**A2.**

마이크로서비스 간 통신에서 gRPC가 적합한 이유는 크게 4가지입니다.

1. **성능**: HTTP/2 멀티플렉싱으로 단일 TCP 연결에서 다수의 요청을 병렬 처리하고, Protobuf 바이너리 직렬화로 JSON 대비 페이로드 크기가 60~80% 감소합니다. 내부 통신은 빈번하므로 이 차이가 누적되면 큰 영향을 줍니다.

2. **계약 기반 개발**: `.proto` 파일이 서비스 간 인터페이스 계약 역할을 합니다. 스키마 변경 시 컴파일 타임에 호환성 문제를 감지할 수 있어, 런타임 에러를 줄입니다.

3. **다중 언어 지원**: Order Service는 Go, Payment Service는 Java로 작성해도 `.proto`에서 각 언어의 Stub 코드를 생성하므로 이기종 환경에서 원활히 통신합니다.

4. **스트리밍**: Server Streaming으로 실시간 이벤트 전달, Bidirectional Streaming으로 양방향 통신이 가능하여 WebSocket 없이도 실시간 요구사항을 충족합니다.

브라우저 호환이 필요 없는 내부 통신이므로 gRPC의 단점(브라우저 미지원, 디버깅 어려움)이 문제되지 않습니다.

---

### Q3. JSON, Protobuf, Avro의 차이점과 각각 어떤 상황에서 사용하나요?

**A3.**

세 포맷의 핵심 차이는 **형식, 스키마 관리, 스키마 진화 전략**입니다.

**JSON**은 텍스트 기반으로 사람이 읽을 수 있고 스키마가 필수가 아닙니다. 웹 표준이라 REST API와 브라우저 통신에 적합합니다. 단, 필드명을 매번 전송하므로 크기가 크고 파싱이 느립니다.

**Protobuf**는 바이너리 기반으로 필드를 번호(tag)로 식별하여 필드명을 전송하지 않습니다. `.proto` 스키마에서 코드를 생성하므로 타입 안전합니다. 스키마 진화 시 필드 번호를 유지하면 하위 호환됩니다. gRPC와 함께 마이크로서비스 내부 통신에 주로 사용합니다.

**Avro**는 바이너리 기반이지만 스키마를 데이터와 함께 저장하는 것이 특징입니다. Writer 스키마와 Reader 스키마를 분리하여 스키마 진화에 가장 유연합니다. 필드 추가/삭제/이름 변경을 자동으로 해석합니다. Kafka, Hadoop 등 빅데이터 파이프라인에서 스키마 레지스트리와 함께 널리 사용됩니다.

정리하면: **외부 API → JSON**, **내부 서비스 통신 → Protobuf**, **데이터 파이프라인 → Avro**가 일반적인 선택입니다.

---

## 6. 핵심 질문 답변: gRPC가 REST보다 빠른 구조적 이유

gRPC가 REST보다 빠른 이유는 **전송 계층, 직렬화 계층, 개발 계층** 세 가지 수준에서 구조적 최적화가 이루어지기 때문이다.

### 6.1 전송 계층: HTTP/2 멀티플렉싱

```
HTTP/1.1 (REST):
  요청1 ──→ 응답1 ──→ 요청2 ──→ 응답2 ──→ 요청3 ──→ 응답3
  (순차 처리, Head-of-Line Blocking)
  또는 여러 TCP 연결 생성 (연결 오버헤드)

HTTP/2 (gRPC):
  단일 TCP 연결 위에서:
  요청1 ──→
  요청2 ──→  (동시에 전송, 스트림 단위 독립)
  요청3 ──→
  ←── 응답2 (먼저 완료된 것부터 수신)
  ←── 응답1
  ←── 응답3
```

- **멀티플렉싱**: 하나의 TCP 연결에서 여러 요청/응답을 동시에 처리. 연결 설정(TCP 핸드셰이크, TLS) 비용을 한 번만 지불
- **HPACK 헤더 압축**: 반복되는 헤더(Content-Type, Authorization 등)를 정적/동적 테이블로 압축. REST는 매 요청마다 전체 헤더를 텍스트로 전송
- **바이너리 프레이밍**: HTTP/2는 데이터를 바이너리 프레임으로 분할하여 전송. HTTP/1.1의 텍스트 파싱보다 효율적

### 6.2 직렬화 계층: Protobuf 바이너리 인코딩

```
JSON (REST):
  {"id":1,"name":"김철수","email":"cs@example.com"}
  → 필드명을 문자열로 매번 포함
  → 따옴표, 콜론, 중괄호 등 구분자 오버헤드
  → 숫자도 문자열로 인코딩 ("1" = 1 byte vs varint 1 = 1 byte이지만 큰 숫자에서 차이)
  → 파싱: 문자열 토큰화 → 타입 추론 → 변환

Protobuf (gRPC):
  [필드번호+타입][값][필드번호+타입][값]...
  → 필드명 대신 1~2 byte 태그 번호 사용
  → 정수는 varint 인코딩 (작은 값일수록 적은 바이트)
  → 구분자 없음, 고정 구조
  → 파싱: 미리 생성된 코드로 직접 메모리 매핑 (타입 추론 불필요)
```

| 측면 | JSON | Protobuf |
|------|------|----------|
| 페이로드 크기 | 100% (기준) | ~20-40% (60-80% 절감) |
| 직렬화 속도 | 100% (기준) | ~2-10배 빠름 |
| 역직렬화 속도 | 100% (기준) | ~2-10배 빠름 |

### 6.3 개발 계층: 코드 생성

```
REST:
  1. API 문서 확인 (Swagger)
  2. HTTP 클라이언트 코드 수동 작성
  3. JSON 파싱 + 타입 매핑 코드 작성
  4. 런타임에 타입 불일치 발견 → 에러

gRPC:
  1. .proto 파일 정의
  2. protoc로 클라이언트/서버 코드 자동 생성
  3. 타입 안전한 메서드 호출 (IDE 자동완성)
  4. 컴파일 타임에 타입 불일치 감지
```

- 자동 생성된 코드는 **최적화된 직렬화/역직렬화 로직**을 포함
- 리플렉션이나 런타임 타입 검사 없이 직접 필드에 접근 → 추가 성능 이점

### 6.4 종합 정리

```
gRPC 성능 우위 = HTTP/2 멀티플렉싱 (전송 효율)
              + Protobuf 바이너리 직렬화 (데이터 효율)
              + 코드 생성 (처리 효율)
              + HPACK 헤더 압축 (메타데이터 효율)
```

> **핵심**: REST가 "범용성과 가독성"을 위해 지불하는 비용(텍스트 직렬화, HTTP/1.1 제약, 수동 코드 작성)을 gRPC는 "바이너리 프로토콜 + 코드 생성"으로 제거한 것이다. 단, 이 성능 우위는 **브라우저 호환성, 디버깅 편의성, 캐싱 용이성**을 트레이드오프한 결과임을 기억해야 한다.
