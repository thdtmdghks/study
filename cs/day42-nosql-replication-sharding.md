# Day 42 - DB: NoSQL, 레플리케이션, 샤딩

> 71일 CS 커리큘럼 - Day 42

---

## 1. 핵심 질문

> **샤딩 키를 잘못 선택하면 어떤 문제가 생기는가?**

이 질문에 대한 답변은 문서 마지막 섹션(6장)에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 NoSQL 유형

NoSQL은 "Not Only SQL"의 약자로, RDBMS의 한계를 보완하기 위해 등장한 데이터베이스 패러다임이다.

#### 유형별 분류

```
┌─────────────────────────────────────────────────────────────┐
│                     NoSQL 데이터베이스                        │
├───────────────┬───────────────┬──────────────┬──────────────┤
│   Key-Value   │   Document    │ Column-Family│    Graph     │
│    (Redis)    │  (MongoDB)    │ (Cassandra)  │   (Neo4j)    │
├───────────────┼───────────────┼──────────────┼──────────────┤
│ 캐시, 세션     │ 유연한 스키마  │ 대규모 분석   │ 관계 탐색     │
│ 실시간 랭킹    │ CMS, 카탈로그  │ 시계열 데이터  │ 소셜 네트워크  │
│ 장바구니       │ 사용자 프로필  │ IoT 로그      │ 추천 엔진     │
└───────────────┴───────────────┴──────────────┴──────────────┘
```

#### (1) Key-Value Store — Redis

- 가장 단순한 데이터 모델: `key → value`
- 메모리 기반으로 초고속 읽기/쓰기 (O(1))
- 적합 상황: 세션 관리, 캐싱, 실시간 리더보드, Rate Limiting

```redis
SET user:1001:session "{"token":"abc","expires":3600}"
GET user:1001:session
ZADD leaderboard 9500 "player:42"
ZREVRANGE leaderboard 0 9 WITHSCORES
```

#### (2) Document Store — MongoDB

- JSON/BSON 형태의 도큐먼트 저장
- 스키마가 유연하여 필드 추가/변경이 자유로움
- 적합 상황: CMS, 상품 카탈로그, 사용자 프로필, 이벤트 로깅

```json
{
  "_id": "ObjectId('64a1b2c3d4e5f6a7b8c9d0e1')",
  "username": "kiro_dev",
  "profile": {
    "name": "김개발",
    "skills": ["Python", "MongoDB", "AWS"]
  },
  "orders": [
    { "item": "키보드", "price": 150000, "date": "2024-01-15" }
  ]
}
```

#### (3) Column-Family Store — Cassandra

- 행(row)마다 서로 다른 컬럼을 가질 수 있음
- 쓰기에 최적화된 LSM-Tree 구조
- 적합 상황: 시계열 데이터, IoT 센서 로그, 대규모 분석 워크로드

```cql
CREATE TABLE sensor_data (
  sensor_id UUID,
  timestamp TIMESTAMP,
  temperature DOUBLE,
  humidity DOUBLE,
  PRIMARY KEY (sensor_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### (4) Graph Database — Neo4j

- 노드(Node)와 엣지(Edge)로 관계를 직접 표현
- 관계 탐색이 O(1) — JOIN 없이 포인터로 직접 이동
- 적합 상황: 소셜 네트워크, 추천 시스템, 사기 탐지, 지식 그래프

```cypher
MATCH (me:User {name: "김개발"})-[:FRIEND]->(friend)-[:FRIEND]->(fof)
WHERE NOT (me)-[:FRIEND]->(fof) AND fof <> me
RETURN fof.name, COUNT(friend) AS mutual_friends
ORDER BY mutual_friends DESC LIMIT 5;
```

### 2.2 RDBMS vs NoSQL 비교표

| 기준 | RDBMS | NoSQL |
|------|-------|-------|
| 데이터 모델 | 정규화된 테이블, 고정 스키마 | 유연한 스키마 (문서, KV 등) |
| 스키마 | 엄격 (Schema-on-Write) | 유연 (Schema-on-Read) |
| 확장 방식 | 수직 확장 (Scale-Up) 중심 | 수평 확장 (Scale-Out) 설계 |
| 트랜잭션 | ACID 완벽 지원 | BASE 모델 (Eventual Consistency) |
| 일관성 | 강한 일관성 (Strong Consistency) | 최종 일관성 (Eventual Consistency) |
| JOIN | 복잡한 JOIN 지원 | JOIN 미지원 또는 제한적 |
| 쿼리 언어 | 표준 SQL | 데이터베이스별 고유 API/쿼리 |
| 적합 상황 | 금융, ERP, 복잡한 관계 | 대규모 트래픽, 비정형 데이터 |
| CAP 정리 | CP (일관성 + 분할 내성) | AP 또는 CP 선택 가능 |

```
CAP 정리 (Brewer's Theorem)
───────────────────────────
        Consistency
           /\
          /  \
         / CP \
        /______\
       /\      /\
      /  \ CA /  \
     / AP \  /    \
    /______\/______\
Availability    Partition Tolerance

※ 분산 시스템에서 P는 필수 → C와 A 중 선택
  - CP: MongoDB, HBase (일관성 우선)
  - AP: Cassandra, DynamoDB (가용성 우선)
```

### 2.3 레플리케이션 (Replication)

레플리케이션은 동일한 데이터를 여러 노드에 복제하여 가용성과 읽기 성능을 높이는 기법이다.

#### Master-Slave (Primary-Secondary) 레플리케이션

```
        ┌──────────┐
        │  Master   │  ← 쓰기(Write) 전담
        │ (Primary) │
        └────┬─────┘
             │ 복제 (Replication)
     ┌───────┼───────┐
     ▼       ▼       ▼
┌────────┐┌────────┐┌────────┐
│ Slave 1 ││ Slave 2 ││ Slave 3 │  ← 읽기(Read) 분산
│(Second.)││(Second.)││(Second.)│
└────────┘└────────┘└────────┘
```

- 쓰기는 Master에서만 처리, 읽기는 Slave에서 분산 처리
- 장점: 읽기 확장 용이, 구조 단순
- 단점: Master 장애 시 Failover 필요, 쓰기 병목 가능

#### Master-Master (Multi-Primary) 레플리케이션

```
┌──────────┐         ┌──────────┐
│ Master A │ ◄─────► │ Master B │
│  (R/W)   │  양방향   │  (R/W)   │
└──────────┘  복제    └──────────┘
```

- 모든 노드에서 읽기/쓰기 가능
- 장점: 쓰기 확장 가능, 단일 장애점 없음
- 단점: 충돌 해결(Conflict Resolution) 복잡, 데이터 불일치 위험

#### 동기 vs 비동기 복제

| 구분 | 동기 복제 (Synchronous) | 비동기 복제 (Asynchronous) |
|------|------------------------|---------------------------|
| 동작 | 모든 복제본 확인 후 응답 | Master 기록 후 즉시 응답 |
| 일관성 | 강한 일관성 보장 | 최종 일관성 (Eventual) |
| 지연 | 높음 (네트워크 왕복 대기) | 낮음 |
| 데이터 손실 | 없음 | Master 장애 시 손실 가능 |
| 사용 예 | 금융 거래, 결제 | 로그, 분석, 일반 서비스 |

#### 복제 지연 (Replication Lag) 문제

```
시간 →  T0        T1        T2        T3
Master: [WRITE]───────────────────────────
Slave:            ·····[복제 지연]···[READ]
                        ↑
                   이 구간에서 Slave 읽기 시
                   오래된 데이터 반환 (Stale Read)
```

복제 지연 해결 전략:
- Read-your-writes 보장: 자신이 쓴 데이터는 Master에서 읽기
- Monotonic reads: 동일 Slave에서 연속 읽기
- 반동기 복제 (Semi-synchronous): 최소 1개 Slave 확인 후 응답
- 복제 지연 모니터링: `seconds_behind_master` 임계값 알림 설정

### 2.4 샤딩 (Sharding)

샤딩은 데이터를 여러 노드에 수평 분할(Horizontal Partitioning)하여 저장하는 기법이다.

```
                    ┌─────────┐
                    │  Router  │  (mongos, ProxySQL 등)
                    └────┬────┘
            ┌────────────┼────────────┐
            ▼            ▼            ▼
      ┌──────────┐ ┌──────────┐ ┌──────────┐
      │ Shard 1  │ │ Shard 2  │ │ Shard 3  │
      │ A ~ H    │ │ I ~ P    │ │ Q ~ Z    │
      │(user_id) │ │(user_id) │ │(user_id) │
      └──────────┘ └──────────┘ └──────────┘
```

#### 샤딩 전략

##### (1) Range Sharding (범위 기반)

```
Shard 1: user_id    1 ~ 1,000,000
Shard 2: user_id 1,000,001 ~ 2,000,000
Shard 3: user_id 2,000,001 ~ 3,000,000
```

- 장점: 범위 쿼리 효율적, 구현 단순
- 단점: 핫스팟 발생 가능 (최근 가입자가 특정 샤드에 집중)

##### (2) Hash Sharding (해시 기반)

```
shard_number = hash(shard_key) % num_shards

hash("user_1001") % 3 = 0  → Shard 0
hash("user_1002") % 3 = 2  → Shard 2
hash("user_1003") % 3 = 1  → Shard 1
```

- 장점: 데이터 균등 분배, 핫스팟 방지
- 단점: 범위 쿼리 비효율 (모든 샤드 스캔 필요)

##### (3) Directory-Based Sharding (디렉토리 기반)

```
┌─────────────────────────┐
│    Lookup Table         │
├────────────┬────────────┤
│ shard_key  │ shard_id   │
├────────────┼────────────┤
│ region=KR  │ shard_1    │
│ region=US  │ shard_2    │
│ region=EU  │ shard_3    │
└────────────┴────────────┘
```

- 장점: 유연한 매핑, 비즈니스 로직 반영 가능
- 단점: Lookup Table이 단일 장애점, 추가 네트워크 홉

#### 샤딩 키 선택 기준

| 기준 | 설명 |
|------|------|
| 높은 카디널리티 | 고유 값이 많아야 균등 분배 가능 |
| 균등 분포 | 특정 값에 데이터가 몰리지 않아야 함 |
| 쿼리 패턴 일치 | 자주 사용하는 쿼리의 WHERE 조건과 일치 |
| 단조 증가 회피 | auto_increment ID는 Hash 샤딩과 함께 사용 |
| 불변성 | 샤딩 키 값이 변경되면 데이터 이동 필요 |

#### 리샤딩 (Resharding)

샤드 수를 변경하거나 샤딩 키를 변경해야 할 때 수행한다.

```
리샤딩 프로세스:
1. 새로운 샤드 구성 준비
2. 데이터 이중 쓰기 (Dual Write) 시작
3. 기존 데이터 마이그레이션 (백그라운드)
4. 데이터 정합성 검증
5. 트래픽 전환 (라우팅 규칙 변경)
6. 이전 샤드 정리
```

- 리샤딩은 운영 중 가장 위험한 작업 중 하나
- 다운타임 최소화를 위해 온라인 마이그레이션 도구 활용 (gh-ost, pt-online-schema-change)

### 2.5 Consistent Hashing

일반 해시 샤딩의 문제: 샤드 추가/제거 시 `hash % N`의 N이 변경되어 대부분의 키가 재배치됨.

```
일반 Hash: 샤드 3개 → 4개 변경 시
  hash(key) % 3 = 1  →  hash(key) % 4 = 2  (이동 필요!)
  전체 키의 ~75%가 재배치됨
```

#### Consistent Hashing 원리

```
              0 (= 2^32)
              │
        ┌─────┴─────┐
       /              \
      /    Node A      \
     │     ●            │
     │                  │
     │          ● Key1  │
Node D ●                │
     │                  │
     │        ● Node B  │
      \                /
       \   ● Key2    /
        └─────┬─────┘
              │
           Node C ●

→ Key1은 시계방향으로 가장 가까운 Node B에 저장
→ Key2는 시계방향으로 가장 가까운 Node C에 저장
```

#### 핵심 특성

- 노드 추가/제거 시 인접 노드의 키만 재배치 → `K/N`개만 이동 (K: 전체 키 수, N: 노드 수)
- 가상 노드(Virtual Node): 물리 노드당 여러 가상 노드를 배치하여 균등 분배 보장

```
물리 노드 A → 가상 노드: A-1, A-2, A-3, A-4
물리 노드 B → 가상 노드: B-1, B-2, B-3, B-4

링 위에 가상 노드가 고르게 분포 → 데이터 균등 분배
```

- 사용 사례: Amazon DynamoDB, Apache Cassandra, Memcached, CDN 라우팅

---

## 3. 예시

### 3.1 MongoDB 도큐먼트 모델링

#### 임베딩 vs 레퍼런스 패턴

```
임베딩 (Embedding) — 1:Few 관계, 함께 조회되는 데이터
─────────────────────────────────────────────────────
{
  "_id": "order_001",
  "customer": "김개발",
  "items": [                          // 주문 항목을 임베딩
    { "product": "노트북", "qty": 1, "price": 1500000 },
    { "product": "마우스", "qty": 2, "price": 50000 }
  ],
  "shipping_address": {               // 주소도 임베딩
    "city": "서울",
    "district": "강남구",
    "detail": "테헤란로 123"
  }
}

레퍼런스 (Reference) — 1:Many, Many:Many 관계
─────────────────────────────────────────────
// users 컬렉션
{ "_id": "user_001", "name": "김개발", "email": "dev@example.com" }

// orders 컬렉션
{ "_id": "order_001", "user_id": "user_001", "total": 1600000 }

// products 컬렉션
{ "_id": "prod_001", "name": "노트북", "stock": 50 }
```

#### 모델링 판단 기준

| 기준 | 임베딩 | 레퍼런스 |
|------|--------|---------|
| 관계 | 1:1, 1:Few | 1:Many, M:N |
| 조회 패턴 | 항상 함께 조회 | 독립적 조회 빈번 |
| 데이터 크기 | 16MB 이하 (문서 제한) | 제한 없음 |
| 갱신 빈도 | 낮음 | 높음 (중복 갱신 회피) |

### 3.2 MongoDB 레플리카 셋 설정

```javascript
// mongosh에서 레플리카 셋 초기화
rs.initiate({
  _id: "myReplicaSet",
  members: [
    { _id: 0, host: "mongo-primary:27017", priority: 10 },
    { _id: 1, host: "mongo-secondary1:27017", priority: 5 },
    { _id: 2, host: "mongo-secondary2:27017", priority: 5 },
    { _id: 3, host: "mongo-arbiter:27017", arbiterOnly: true }
  ]
});
```

```yaml
# docker-compose.yml — MongoDB 레플리카 셋
version: '3.8'
services:
  mongo-primary:
    image: mongo:7
    command: mongod --replSet myReplicaSet --bind_ip_all
    ports:
      - "27017:27017"

  mongo-secondary1:
    image: mongo:7
    command: mongod --replSet myReplicaSet --bind_ip_all
    ports:
      - "27018:27017"

  mongo-secondary2:
    image: mongo:7
    command: mongod --replSet myReplicaSet --bind_ip_all
    ports:
      - "27019:27017"
```

### 3.3 샤딩 키 선택 실수 사례

#### 사례 1: 타임스탬프를 샤딩 키로 사용

```
❌ 잘못된 선택: { created_at: 1 } (Range Sharding)

문제:
  시간 →  T1     T2     T3     T4
Shard 1: [████]                        ← 과거 데이터 (유휴)
Shard 2:        [████]                 ← 과거 데이터 (유휴)
Shard 3:               [████████████]  ← 최신 데이터 집중! (핫스팟)

→ 모든 쓰기가 마지막 샤드에 집중
→ 특정 샤드만 CPU/디스크 과부하
```

#### 사례 2: 카디널리티가 낮은 키 사용

```
❌ 잘못된 선택: { status: 1 }  (값: "active", "inactive", "pending" 3개)

문제:
Shard 1 (active):   ████████████████████  (전체의 90%)
Shard 2 (inactive): ██                    (전체의 8%)
Shard 3 (pending):  █                     (전체의 2%)

→ 3개 값으로는 균등 분배 불가능
→ "active" 샤드에 데이터 편중
```

#### 사례 3: 올바른 샤딩 키 선택

```
✅ 복합 샤딩 키: { user_id: "hashed" }
  → 높은 카디널리티, 균등 분배

✅ 복합 키: { region: 1, user_id: 1 }
  → 지역별 쿼리 최적화 + 사용자별 분산

✅ 쿼리 패턴 기반: 대부분의 쿼리가 tenant_id로 필터링
  → { tenant_id: 1 } 선택으로 단일 샤드 쿼리 보장
```

---

## 4. CS 활용

### 4.1 대규모 서비스 아키텍처

```
                        ┌─────────────┐
                        │  API Gateway │
                        └──────┬──────┘
                   ┌───────────┼───────────┐
                   ▼           ▼           ▼
            ┌────────────┐┌────────────┐┌────────────┐
            │ User Service││Order Service││Product Svc │
            └──────┬─────┘└──────┬─────┘└──────┬─────┘
                   │             │             │
            ┌──────▼─────┐┌─────▼──────┐┌─────▼──────┐
            │  MongoDB   ││  MySQL     ││  Redis     │
            │ (Sharded)  ││ (Replicated)││ (Cluster)  │
            │ 사용자 프로필││ 주문/결제   ││ 캐시/세션   │
            └────────────┘└────────────┘└────────────┘
```

- 서비스별 최적의 DB 선택 (Polyglot Persistence)
- 사용자 프로필: MongoDB (유연한 스키마, 수평 확장)
- 주문/결제: MySQL (ACID 트랜잭션 필수)
- 캐시/세션: Redis (초저지연 읽기)

### 4.2 CQRS와 NoSQL

CQRS (Command Query Responsibility Segregation): 쓰기와 읽기 모델을 분리하는 패턴

```
Command (쓰기)                    Query (읽기)
─────────────                    ─────────────
     │                                │
     ▼                                ▼
┌──────────┐    이벤트 발행     ┌──────────────┐
│  MySQL   │ ──────────────► │  Elasticsearch│
│ (정규화)  │   (Kafka 등)    │  (비정규화 뷰) │
└──────────┘                  └──────────────┘
     │                                │
  ACID 보장                     빠른 검색/집계
  복잡한 비즈니스 로직            다양한 조회 패턴
```

- 쓰기: RDBMS로 데이터 무결성 보장
- 읽기: NoSQL/검색엔진으로 다양한 조회 패턴 최적화
- 이벤트 소싱과 결합하여 감사 로그, 상태 복원 가능

### 4.3 마이그레이션 전략 (RDBMS → NoSQL)

```
단계별 마이그레이션 전략:

Phase 1: 분석
├── 현재 스키마 및 쿼리 패턴 분석
├── NoSQL 데이터 모델 설계
└── 성능 벤치마크 기준 수립

Phase 2: 이중 쓰기 (Dual Write)
├── 기존 RDBMS + 새 NoSQL에 동시 쓰기
├── 데이터 정합성 검증 (Shadow Read)
└── 불일치 모니터링 및 보정

Phase 3: 점진적 전환
├── 읽기 트래픽을 NoSQL로 점진적 이동 (10% → 50% → 100%)
├── 카나리 배포로 안정성 확인
└── 롤백 계획 준비

Phase 4: 완전 전환
├── RDBMS 쓰기 중단
├── 최종 데이터 동기화
└── RDBMS 인스턴스 해제
```

주의사항:
- 트랜잭션 경계 재설계 필요 (분산 트랜잭션 → Saga 패턴)
- 기존 SQL 기반 리포팅 도구 대체 방안 마련
- 팀의 NoSQL 운영 역량 확보 선행

---

## 5. 면접 질문 & 답변

### Q1. NoSQL을 선택해야 하는 상황과 RDBMS를 선택해야 하는 상황을 설명하세요.

**A:**

RDBMS를 선택해야 하는 경우:
- 데이터 간 복잡한 관계가 있고 JOIN이 빈번한 경우 (ERP, 금융)
- ACID 트랜잭션이 필수인 경우 (결제, 송금)
- 스키마가 안정적이고 변경이 드문 경우
- 데이터 무결성이 최우선인 경우

NoSQL을 선택해야 하는 경우:
- 스키마가 자주 변경되거나 비정형 데이터를 다루는 경우
- 수평 확장이 필요한 대규모 트래픽 환경
- 읽기/쓰기 처리량이 매우 높은 경우 (초당 수만~수십만 요청)
- 지리적으로 분산된 데이터 저장이 필요한 경우

핵심은 "은탄환은 없다"는 것이다. 서비스 요구사항에 따라 Polyglot Persistence 전략으로 여러 DB를 조합하는 것이 현실적이다.

### Q2. 레플리케이션과 샤딩의 차이를 설명하고, 언제 각각을 사용하는지 말씀해주세요.

**A:**

| 구분 | 레플리케이션 | 샤딩 |
|------|------------|------|
| 목적 | 가용성 + 읽기 확장 | 쓰기 확장 + 저장 용량 확장 |
| 데이터 | 모든 노드에 동일 데이터 복제 | 각 노드에 서로 다른 데이터 분할 |
| 장애 대응 | Failover로 서비스 지속 | 특정 샤드 장애 시 해당 데이터 접근 불가 |
| 확장 대상 | 읽기 처리량 (Read Throughput) | 쓰기 처리량 + 전체 데이터 용량 |

사용 시점:
- 레플리케이션: 읽기 비율이 높고(읽기:쓰기 = 9:1), 고가용성이 필요할 때
- 샤딩: 단일 노드로 감당할 수 없는 데이터 크기나 쓰기 부하가 있을 때
- 실무에서는 샤딩 + 레플리케이션을 함께 사용한다. 각 샤드를 레플리카 셋으로 구성하여 확장성과 가용성을 동시에 확보한다.

### Q3. Consistent Hashing이 필요한 이유와 동작 원리를 설명하세요.

**A:**

일반 해시(`hash(key) % N`)의 문제: 노드 수 N이 변경되면 거의 모든 키의 위치가 바뀌어 대규모 데이터 이동이 발생한다. 노드 3개에서 4개로 변경 시 약 75%의 키가 재배치된다.

Consistent Hashing의 해결 방식:
1. 해시 공간을 원형 링(0 ~ 2^32-1)으로 구성
2. 각 노드와 키를 동일한 해시 함수로 링 위에 배치
3. 각 키는 시계방향으로 가장 가까운 노드에 저장
4. 노드 추가/제거 시 인접 구간의 키만 이동 → 전체 키의 `1/N`만 재배치

가상 노드(Virtual Node)를 사용하여 물리 노드당 100~200개의 가상 노드를 배치하면 데이터 분포의 균등성을 크게 개선할 수 있다. Amazon DynamoDB, Cassandra, Memcached 등에서 핵심 기술로 사용된다.

---

## 6. 핵심 질문 답변

> **샤딩 키를 잘못 선택하면 어떤 문제가 생기는가?**

샤딩 키의 잘못된 선택은 세 가지 핵심 문제를 야기한다.

### 6.1 핫스팟 문제 (Data Skew & Hot Partition)

샤딩의 목적은 데이터와 부하를 균등하게 분산하는 것인데, 잘못된 키는 특정 샤드에 데이터가 편중되는 핫스팟을 만든다.

```
잘못된 키: created_date (Range Sharding)
─────────────────────────────────────────
부하 분포:
Shard 1 (2023년): ██                          5%
Shard 2 (2024년): ████████                    20%
Shard 3 (2025년): ████████████████████████████ 75%  ← 핫스팟!

결과:
- Shard 3의 CPU 사용률 95%, 나머지 샤드는 10% 미만
- Shard 3의 디스크 I/O 병목으로 전체 서비스 지연
- 수평 확장의 이점이 사라짐 (사실상 단일 노드와 동일)
```

핫스팟이 발생하면:
- 해당 샤드의 응답 시간 급증 (p99 레이턴시 수십 배 증가)
- 연쇄 장애: 핫 샤드 과부하 → 타임아웃 → 재시도 폭주 → 전체 시스템 장애
- 오토스케일링이 샤드 단위로 불가능한 경우 비용 낭비

### 6.2 크로스 샤드 쿼리 (Cross-Shard Query / Scatter-Gather)

쿼리 패턴과 맞지 않는 샤딩 키를 선택하면, 하나의 쿼리가 모든 샤드를 조회해야 하는 Scatter-Gather 패턴이 발생한다.

```
예시: user_id로 샤딩했는데, 대부분의 쿼리가 order_date 기반

SELECT * FROM orders WHERE order_date = '2025-01-15';

단일 샤드 쿼리 (이상적):
  Client → Shard 2 → 결과 반환  (1회 네트워크 홉)
  지연: ~5ms

크로스 샤드 쿼리 (현실):
  Client → Router → Shard 1 ─┐
                  → Shard 2 ─┼→ 결과 병합 → 반환
                  → Shard 3 ─┤   (N회 네트워크 홉)
                  → Shard N ─┘
  지연: ~50ms × N (가장 느린 샤드에 의존)
```

크로스 샤드 쿼리의 문제:
- 응답 시간이 샤드 수에 비례하여 증가
- 가장 느린 샤드가 전체 응답 시간을 결정 (Tail Latency)
- 네트워크 대역폭 소모 증가
- 결과 병합을 위한 라우터/코디네이터의 메모리 부담
- 크로스 샤드 정렬, 페이지네이션, 집계가 극도로 복잡해짐

### 6.3 리밸런싱 비용 (Resharding Cost)

잘못된 샤딩 키로 인해 리샤딩이 필요해지면 막대한 운영 비용이 발생한다.

```
리밸런싱 시 발생하는 비용:

1. 데이터 이동 비용
   ├── 수 TB의 데이터를 네트워크를 통해 이동
   ├── 이동 중 소스/대상 샤드 모두 부하 증가
   └── 네트워크 대역폭 점유 → 정상 트래픽에 영향

2. 서비스 영향
   ├── 이동 중인 데이터의 일관성 보장 어려움
   ├── 이중 쓰기(Dual Write) 기간 동안 쓰기 지연 증가
   └── 최악의 경우 다운타임 발생

3. 엔지니어링 비용
   ├── 마이그레이션 스크립트 개발 및 테스트
   ├── 데이터 정합성 검증 도구 개발
   ├── 롤백 계획 수립 및 테스트
   └── 수 주 ~ 수 개월의 엔지니어링 리소스 투입

4. 비즈니스 비용
   ├── 마이그레이션 기간 동안 기능 개발 중단
   ├── 장애 리스크 증가로 인한 비즈니스 기회 손실
   └── 추가 인프라 비용 (임시 샤드, 이중 운영)
```

#### 예방 전략

```
1. 설계 단계에서 충분한 분석
   → 향후 3~5년의 데이터 증가량과 쿼리 패턴 예측

2. 복합 샤딩 키 고려
   → { tenant_id, user_id } 등으로 분산 + 쿼리 효율 동시 확보

3. Consistent Hashing 도입
   → 샤드 추가/제거 시 최소한의 데이터만 이동

4. 충분한 초기 샤드 수 확보
   → 처음부터 여유 있게 샤드를 나누어 리샤딩 시점을 늦춤

5. 샤딩 전에 다른 최적화 먼저 시도
   → 인덱스 최적화, 캐싱, 읽기 레플리카 등으로 해결 가능한지 검토
```

---

> **핵심 요약:** 샤딩 키는 한번 정하면 변경 비용이 극도로 높으므로, 데이터 분포의 균등성, 쿼리 패턴과의 일치, 높은 카디널리티를 모두 만족하는 키를 신중하게 선택해야 한다. "샤딩은 최후의 수단"이라는 격언을 기억하고, 반드시 필요한 시점에 올바른 키로 도입해야 한다.
