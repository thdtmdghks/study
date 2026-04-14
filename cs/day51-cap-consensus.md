# Day 51 - 시스템 설계: CAP 정리, 일관성 모델, 합의 알고리즘 (Raft)

> **71일 CS 커리큘럼 - Day 51**
> 분산 시스템의 근본적 트레이드오프와 합의 메커니즘을 깊이 이해한다.

---

## 1. 핵심 질문

> **네트워크 파티션 상황에서 CP 시스템과 AP 시스템은 각각 어떻게 동작하는가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 구체적 예시와 함께 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 CAP 정리

2000년 Eric Brewer가 제안하고, 2002년 Seth Gilbert와 Nancy Lynch가 증명한 정리이다.

**세 가지 속성:**

| 속성 | 의미 | 설명 |
|------|------|------|
| **C** (Consistency) | 일관성 | 모든 노드가 동일 시점에 같은 데이터를 본다 (Linearizability) |
| **A** (Availability) | 가용성 | 장애가 없는 모든 노드는 합리적 시간 내에 응답을 반환한다 |
| **P** (Partition Tolerance) | 분할 내성 | 네트워크 파티션이 발생해도 시스템이 계속 동작한다 |

**왜 3개를 동시에 만족할 수 없는가?**

```
네트워크 파티션 발생 시:

  [Node A] ──── X ──── [Node B]
     │                    │
  Client 1             Client 2

상황: Client 1이 Node A에 x=1 → x=2로 업데이트

선택지 1 (CP): Node B는 Node A와 동기화될 때까지 요청 거부
  → 일관성 O, 가용성 X

선택지 2 (AP): Node B는 이전 값(x=1)으로 응답
  → 가용성 O, 일관성 X

선택지 3 (CA): 파티션을 허용하지 않음
  → 분산 시스템에서는 네트워크 파티션이 불가피하므로 비현실적
```

핵심: 분산 환경에서 P는 선택이 아닌 필수이므로, 실질적 선택은 **CP vs AP**이다.

#### PACELC 확장

Daniel Abadi가 제안한 CAP의 확장 모델이다.

```
if (Partition) {
    choose between A and C       // PAC
} else {
    choose between Latency and C // ELC
}
```

| 분류 | 파티션 시 | 정상 시 | 예시 |
|------|-----------|---------|------|
| PA/EL | 가용성 우선 | 지연시간 우선 | Cassandra, DynamoDB |
| PC/EC | 일관성 우선 | 일관성 우선 | ZooKeeper, etcd |
| PA/EC | 가용성 우선 | 일관성 우선 | MongoDB (기본 설정) |
| PC/EL | 일관성 우선 | 지연시간 우선 | PNUTS (Yahoo) |

### 2.2 일관성 모델

분산 시스템에서 데이터 일관성의 강도를 정의하는 스펙트럼이다.

```
강함 ◄──────────────────────────────────────► 약함

Strong    Linearizable    Sequential    Causal    Read-your-writes    Eventual
(엄격)                                                                (느슨)
  │                                                                      │
  ▼                                                                      ▼
높은 지연시간                                                    낮은 지연시간
낮은 처리량                                                      높은 처리량
```

#### Strong Consistency (강한 일관성)

- 모든 읽기가 가장 최근 쓰기 결과를 반환
- 모든 노드가 동일한 순서로 연산을 관찰
- 구현: 2PC, Paxos, Raft

```
시간 →
Client A:  Write(x=5) ──────────── ACK
Client B:              Read(x) ──→ 반드시 5 반환
```

#### Eventual Consistency (최종 일관성)

- 업데이트가 중단되면 **결국** 모든 노드가 동일한 값으로 수렴
- 수렴까지의 시간 동안 서로 다른 값을 읽을 수 있음
- 구현: Cassandra, DynamoDB (기본 설정)

```
시간 →
Client A:  Write(x=5) ──── ACK
Client B:              Read(x) → 3 (이전 값)
                                    ... 시간 경과 ...
Client B:                          Read(x) → 5 (수렴 완료)
```

#### Causal Consistency (인과 일관성)

- 인과 관계가 있는 연산은 순서가 보장됨
- 인과 관계가 없는 연산은 순서가 다를 수 있음

```
Client A: Write(x=1)  →  Write(x=2)    // 인과 관계 있음
Client B: Read(x)=1   →  Read(x)=2     // 순서 보장 ✓
Client B: Read(x)=2   →  Read(x)=1     // 불가능 ✗

Client A: Write(x=1)
Client B: Write(y=2)                    // 인과 관계 없음
Client C: Read(x)=1, Read(y)=없음      // 허용 ✓ (순서 무관)
```

#### Read-Your-Writes Consistency

- 자신이 쓴 데이터는 반드시 읽을 수 있음
- 다른 클라이언트의 쓰기는 즉시 보이지 않을 수 있음
- 세션 기반 일관성의 한 형태

```
Client A: Write(x=5) → Read(x) = 반드시 5 ✓
Client B:              Read(x) = 3 가능 (아직 전파 안 됨)
```

### 2.3 합의 알고리즘

#### 왜 필요한가?

분산 시스템에서 여러 노드가 **하나의 값에 동의**해야 하는 상황:

- 리더 선출: 누가 리더인가?
- 로그 복제: 어떤 순서로 명령을 실행할 것인가?
- 분산 트랜잭션: 커밋할 것인가, 롤백할 것인가?
- 설정 관리: 현재 클러스터 멤버십은?

노드 장애, 네트워크 지연, 메시지 유실 속에서도 합의에 도달해야 한다.

#### Paxos (개념)

Leslie Lamport가 제안한 최초의 실용적 합의 알고리즘이다.

**역할:**
- **Proposer**: 값을 제안
- **Acceptor**: 제안을 수락/거부
- **Learner**: 합의된 값을 학습

**2단계 프로토콜:**

```
Phase 1: Prepare
  Proposer → Acceptor: Prepare(n)        // 제안 번호 n
  Acceptor → Proposer: Promise(n, v?)    // n보다 작은 제안 거부 약속

Phase 2: Accept
  Proposer → Acceptor: Accept(n, v)      // 값 v를 제안
  Acceptor → Proposer: Accepted(n, v)    // 과반수 수락 시 합의 완료
```

Paxos의 문제: 이해하기 어렵고, 실제 구현이 복잡하며, Multi-Paxos로의 확장이 명확하지 않다.

#### Raft (상세)

Diego Ongaro가 2014년 제안한 **이해하기 쉬운** 합의 알고리즘이다.

**핵심 원칙:** 문제를 세 가지 독립적 하위 문제로 분리

```
┌─────────────────────────────────────────────┐
│                   Raft                       │
│                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐ │
│  │ 리더 선출 │ │ 로그 복제 │ │   안전성     │ │
│  │  Leader   │ │   Log    │ │   Safety     │ │
│  │ Election  │ │Replicat. │ │  Guarantee   │ │
│  └──────────┘ └──────────┘ └──────────────┘ │
└─────────────────────────────────────────────┘
```

**노드 상태:**

```
                timeout              투표 획득
  ┌──────────┐ ────────→ ┌───────────┐ ────────→ ┌────────┐
  │ Follower │           │ Candidate │           │ Leader │
  └──────────┘ ←──────── └───────────┘           └────────┘
       ▲        새 리더 발견    │                      │
       │        또는 높은 term  │                      │
       └────────────────────────┴──────────────────────┘
                         높은 term 발견 시
```

**① 리더 선출 (Leader Election)**

1. 모든 노드는 Follower로 시작
2. Follower가 일정 시간(election timeout) 동안 리더의 heartbeat를 못 받으면 Candidate로 전환
3. Candidate는 자신의 term을 증가시키고 자신에게 투표 후 다른 노드에 RequestVote RPC 전송
4. 과반수 투표를 받으면 Leader가 됨
5. Leader는 주기적으로 heartbeat(빈 AppendEntries RPC)를 전송

**② 로그 복제 (Log Replication)**

1. 클라이언트 요청은 Leader에게 전달
2. Leader는 로그 엔트리를 자신의 로그에 추가
3. AppendEntries RPC로 Follower들에게 복제
4. 과반수가 복제 확인하면 Leader가 해당 엔트리를 커밋
5. 커밋된 엔트리를 상태 머신에 적용하고 클라이언트에 응답

**③ 안전성 (Safety)**

- **Election Restriction**: 가장 최신 로그를 가진 노드만 리더가 될 수 있음
- **Leader Completeness**: 커밋된 엔트리는 이후 모든 리더의 로그에 반드시 존재
- **State Machine Safety**: 같은 인덱스에 같은 명령이 적용됨

### 2.4 실제 시스템 분류

#### CP 시스템

| 시스템 | 합의 알고리즘 | 용도 | 파티션 시 동작 |
|--------|-------------|------|---------------|
| **ZooKeeper** | ZAB (Zookeeper Atomic Broadcast) | 설정 관리, 리더 선출, 분산 락 | 과반수 없으면 쓰기 거부 |
| **etcd** | Raft | 서비스 디스커버리, K8s 상태 저장 | 과반수 없으면 쓰기 거부 |
| **Consul** | Raft | 서비스 메시, 설정 관리 | 과반수 없으면 쓰기 거부 |

#### AP 시스템

| 시스템 | 복제 방식 | 용도 | 파티션 시 동작 |
|--------|----------|------|---------------|
| **Cassandra** | Gossip + Hinted Handoff | 대규모 쓰기, 시계열 데이터 | 모든 노드가 읽기/쓰기 수락 |
| **DynamoDB** | 내부 복제 | 키-값 저장소, 세션 관리 | 가용성 우선, 최종 일관성 |
| **CouchDB** | MVCC + 충돌 해결 | 오프라인 우선 앱 | 독립 동작 후 병합 |

---

## 3. 예시

### 3.1 파티션 상황에서 CP vs AP 동작 시나리오

**시나리오: 3노드 클러스터에서 네트워크 파티션 발생**

```
정상 상태:
  [Node 1] ←──→ [Node 2] ←──→ [Node 3]
  (Leader)      (Follower)     (Follower)

파티션 발생:
  [Node 1] ──X──┤
  (Leader)      │
                │  네트워크 분리
  [Node 2] ←──→ [Node 3]
  (Follower)    (Follower)
```

**CP 시스템 (etcd) 동작:**

```
시간 →

[파티션 발생]
  │
  ├─ Node 1 (소수 파티션):
  │   ├─ Heartbeat 응답 없음 감지
  │   ├─ 과반수(2/3) 확보 불가
  │   ├─ 쓰기 요청 → 거부 (에러 반환)
  │   └─ 읽기 요청 → 거부 (stale read 방지)
  │
  ├─ Node 2, 3 (다수 파티션):
  │   ├─ Node 1의 heartbeat timeout
  │   ├─ 새 리더 선출 (Node 2 또는 3)
  │   ├─ 쓰기 요청 → 정상 처리 (과반수 2/3 확보)
  │   └─ 읽기 요청 → 정상 처리
  │
[파티션 복구]
  │
  ├─ Node 1: 새 리더 인식, Follower로 전환
  └─ 누락된 로그 동기화 완료
```

**AP 시스템 (Cassandra, RF=3, CL=ONE) 동작:**

```
시간 →

[파티션 발생]
  │
  ├─ Node 1 (소수 파티션):
  │   ├─ 쓰기 요청 → 수락 (로컬 저장)
  │   ├─ 읽기 요청 → 수락 (로컬 데이터 반환)
  │   └─ Hinted Handoff 큐에 미전달 데이터 저장
  │
  ├─ Node 2, 3 (다수 파티션):
  │   ├─ 쓰기 요청 → 수락
  │   ├─ 읽기 요청 → 수락
  │   └─ 두 파티션에서 같은 키에 다른 값 쓰기 가능 (충돌!)
  │
[파티션 복구]
  │
  ├─ Hinted Handoff 실행: 큐에 쌓인 데이터 전달
  ├─ Read Repair: 읽기 시 불일치 감지 → 최신 값으로 수정
  ├─ Anti-Entropy Repair: Merkle Tree 비교로 불일치 해결
  └─ 충돌 해결: Last-Write-Wins (타임스탬프 기반)
```

### 3.2 Raft 리더 선출 과정 시각화

```
Term 1                          Term 2
──────────────────────────────────────────────────────→ 시간

Node A (Leader T1)    Node B (Follower)    Node C (Follower)
  │                      │                      │
  │──── Heartbeat ──────→│                      │
  │──── Heartbeat ──────────────────────────────→│
  │                      │                      │
  ╳ (Node A 장애)        │                      │
                         │                      │
                    election timeout 만료        │
                         │                      │
                    [Candidate T2]               │
                    자신에게 투표 (1/3)            │
                         │                      │
                         │── RequestVote(T2) ──→│
                         │                      │
                         │←── VoteGranted ──────│ (2/3 과반수!)
                         │                      │
                    [Leader T2] 🎉               │
                         │                      │
                         │──── Heartbeat ──────→│
                         │                      │
```

**Election Timeout의 중요성:**

```
Node B timeout: 150ms ~ 300ms (랜덤)
Node C timeout: 150ms ~ 300ms (랜덤)

랜덤 타임아웃으로 split vote 방지:
  - Node B timeout: 180ms → 먼저 Candidate 됨
  - Node C timeout: 250ms → Node B에게 투표

만약 동시에 Candidate가 되면 (split vote):
  - 둘 다 과반수 확보 실패
  - 새 term으로 재시도 (다시 랜덤 타임아웃)
```

### 3.3 Raft 로그 복제 과정

```
Client          Leader(A)         Follower(B)       Follower(C)
  │                │                   │                  │
  │── SET x=5 ───→│                   │                  │
  │                │                   │                  │
  │                │── AppendEntries ─→│                  │
  │                │── AppendEntries ──────────────────→  │
  │                │                   │                  │
  │                │   Log: [T1:x=5]   │                  │
  │                │   (uncommitted)   │                  │
  │                │                   │                  │
  │                │←── ACK ───────────│  Log: [T1:x=5]  │
  │                │                   │                  │
  │                │   과반수 확인 (2/3) │                  │
  │                │   COMMIT index 1  │                  │
  │                │                   │                  │
  │                │── AppendEntries ──────────────────→  │
  │                │   (commitIndex=1) │                  │
  │                │                   │                  │
  │                │                   │  ←── ACK ────────│
  │                │                   │                  │
  │←── OK ────────│                   │                  │
  │                │                   │                  │

로그 상태:
  Leader(A):   [T1:x=5 ✓]    (committed, applied)
  Follower(B): [T1:x=5 ✓]    (committed, applied)
  Follower(C): [T1:x=5 ✓]    (committed, applied)
```

---

## 4. CS 활용

### 4.1 분산 DB 선택 기준

```
질문 흐름:

Q1. 강한 일관성이 필요한가?
  ├─ YES → CP 시스템 (etcd, ZooKeeper, CockroachDB)
  │         └─ 금융 거래, 재고 관리, 분산 락
  └─ NO  → Q2로

Q2. 높은 쓰기 처리량이 필요한가?
  ├─ YES → AP 시스템 (Cassandra, DynamoDB)
  │         └─ 로그 수집, IoT 데이터, 소셜 피드
  └─ NO  → Q3로

Q3. 유연한 일관성 튜닝이 필요한가?
  ├─ YES → 튜닝 가능 시스템 (Cassandra CL 조정, DynamoDB strong read)
  └─ NO  → 단일 노드 DB로 충분할 수 있음
```

### 4.2 서비스 디스커버리 (etcd)

Kubernetes가 etcd를 사용하는 이유:

```
┌─────────────────────────────────────────┐
│            Kubernetes Cluster            │
│                                          │
│  ┌──────────┐  ┌──────────┐             │
│  │ API Server│──│  etcd    │ (CP 시스템)  │
│  └──────────┘  │ cluster  │             │
│       │        └──────────┘             │
│       │         Raft 합의               │
│       ▼                                  │
│  ┌──────────┐  ┌──────────┐             │
│  │ Scheduler │  │Controller│             │
│  └──────────┘  └──────────┘             │
└─────────────────────────────────────────┘

저장 데이터:
  - Pod 상태, Service 엔드포인트
  - ConfigMap, Secret
  - 클러스터 멤버십 정보

CP를 선택한 이유:
  - 잘못된 스케줄링보다 일시적 불가용이 나음
  - 두 노드가 동시에 같은 리소스를 리더로 인식하면 안 됨
```

### 4.3 분산 락

```
etcd를 이용한 분산 락 흐름:

Client A                    etcd (Raft)                Client B
  │                            │                          │
  │── Create(/lock/my-res, ──→│                          │
  │   lease=30s)               │                          │
  │←── OK (revision=100) ─────│                          │
  │   (락 획득 성공)            │                          │
  │                            │←── Create(/lock/my-res) ─│
  │                            │──── FAIL (key exists) ──→│
  │                            │                          │
  │   ... 작업 수행 ...         │     Watch(/lock/my-res)  │
  │                            │←─────────────────────────│
  │── Delete(/lock/my-res) ──→│                          │
  │                            │── Watch Event: DELETE ──→│
  │                            │                          │
  │                            │←── Create(/lock/my-res) ─│
  │                            │──── OK (revision=105) ──→│
  │                            │     (락 획득 성공)         │
```

CP 시스템이 분산 락에 필수인 이유:
- AP 시스템에서는 두 클라이언트가 동시에 락을 획득할 수 있음 (split-brain)
- 강한 일관성이 보장되어야 상호 배제(mutual exclusion)가 성립

---

## 5. 면접 질문 & 답변

### Q1. CAP 정리에서 CA 시스템이 존재할 수 없는 이유를 설명하세요.

**답변:**

분산 시스템에서 네트워크 파티션은 **물리적으로 불가피**합니다. 스위치 장애, 케이블 손상, 라우팅 오류 등은 반드시 발생합니다.

CA를 선택한다는 것은 "파티션이 발생하지 않는다"고 가정하는 것인데, 이는 분산 환경에서 비현실적입니다. 파티션이 발생하면 시스템은 반드시 C 또는 A 중 하나를 포기해야 합니다.

단일 노드 RDBMS(예: 단일 PostgreSQL)는 CA로 볼 수 있지만, 이는 분산 시스템이 아니므로 CAP 정리의 적용 범위 밖입니다.

따라서 실질적으로 분산 시스템의 선택지는 **CP 또는 AP**이며, PACELC 모델은 이를 더 세분화하여 정상 상태에서의 Latency vs Consistency 트레이드오프까지 고려합니다.

### Q2. Raft에서 split brain이 발생하지 않는 이유를 설명하세요.

**답변:**

Raft는 세 가지 메커니즘으로 split brain을 방지합니다:

1. **과반수 투표 (Majority Quorum)**: 리더가 되려면 과반수(N/2 + 1)의 투표가 필요합니다. N개 노드에서 과반수 집합은 반드시 겹치므로, 같은 term에서 두 리더가 동시에 선출될 수 없습니다.

2. **Term 번호**: 모든 RPC에 term이 포함됩니다. 노드가 자신보다 높은 term을 발견하면 즉시 Follower로 전환합니다. 이전 term의 리더가 파티션 복구 후 돌아와도 새 term의 리더를 인식하고 물러납니다.

3. **커밋 조건**: 로그 엔트리가 커밋되려면 과반수 노드에 복제되어야 합니다. 소수 파티션의 리더는 과반수를 확보할 수 없으므로 어떤 엔트리도 커밋할 수 없습니다.

```
예시: 5노드 클러스터, 과반수 = 3

파티션: [A, B] | [C, D, E]

A가 이전 리더여도:
  - A는 과반수(3) 확보 불가 → 쓰기 커밋 불가
  - C, D, E 중 새 리더 선출 → 정상 동작
  - 파티션 복구 시 A는 새 리더의 term을 보고 Follower 전환
```

### Q3. Eventual Consistency 환경에서 충돌(conflict)을 해결하는 전략들을 설명하세요.

**답변:**

AP 시스템에서 동시 쓰기 충돌을 해결하는 주요 전략:

1. **Last-Write-Wins (LWW)**
   - 타임스탬프가 가장 큰 값이 승리
   - 장점: 단순, 빠름
   - 단점: 시계 동기화 문제, 데이터 유실 가능
   - 사용: Cassandra

2. **Vector Clock / Version Vector**
   - 각 노드별 논리적 시계로 인과 관계 추적
   - 동시 쓰기 감지 가능 → 애플리케이션에 충돌 해결 위임
   - 사용: DynamoDB (초기), Riak

3. **CRDT (Conflict-free Replicated Data Type)**
   - 수학적으로 충돌이 불가능한 데이터 구조
   - 예: G-Counter(증가만 가능한 카운터), OR-Set
   - 장점: 자동 병합, 충돌 없음
   - 단점: 표현 가능한 데이터 타입 제한
   - 사용: Redis CRDT, Riak

4. **Application-level Resolution**
   - 충돌을 클라이언트에 노출하여 사용자가 해결
   - 사용: CouchDB (revision tree)

---

## 6. 핵심 질문 답변

> **네트워크 파티션 상황에서 CP 시스템과 AP 시스템은 각각 어떻게 동작하는가?**

### CP 시스템의 동작 (etcd 예시)

**상황:** 5노드 etcd 클러스터에서 네트워크 파티션 발생

```
[Node 1, Node 2]  ──X──  [Node 3(Leader), Node 4, Node 5]
   소수 파티션                    다수 파티션
```

**다수 파티션 (Node 3, 4, 5):**
- Node 3은 여전히 리더이며 과반수(3/5) 확보 가능
- 클라이언트의 읽기/쓰기 요청을 정상 처리
- 새로운 로그 엔트리를 Node 4, 5에 복제하고 커밋

**소수 파티션 (Node 1, 2):**
- Node 3의 heartbeat를 받지 못해 election timeout 발생
- Candidate로 전환하여 선거 시도하지만 과반수(3/5) 확보 불가
- 계속 선거를 재시도하며 term만 증가
- **클라이언트 요청을 거부** → 에러 반환 (가용성 포기)

**파티션 복구 후:**
- Node 1, 2는 높은 term의 리더(Node 3)를 발견하고 Follower로 전환
- 누락된 로그 엔트리를 Leader로부터 수신하여 동기화
- 일관성이 항상 유지됨 → 어떤 시점에서도 클라이언트는 stale 데이터를 읽지 않음

### AP 시스템의 동작 (Cassandra 예시)

**상황:** 5노드 Cassandra 클러스터 (RF=3, CL=ONE)에서 네트워크 파티션 발생

```
[Node 1, Node 2]  ──X──  [Node 3, Node 4, Node 5]
   소수 파티션                    다수 파티션
```

**다수 파티션 (Node 3, 4, 5):**
- 모든 노드가 독립적으로 읽기/쓰기 수락
- CL=ONE이므로 1개 노드 응답이면 클라이언트에 성공 반환
- 정상적으로 서비스 지속

**소수 파티션 (Node 1, 2):**
- **마찬가지로 읽기/쓰기를 수락** (가용성 유지)
- CL=ONE이므로 로컬 노드에서 바로 응답
- 다수 파티션과 다른 데이터를 가질 수 있음 (일관성 포기)
- Hinted Handoff 큐에 미전달 쓰기를 저장

**파티션 복구 후:**
- Hinted Handoff: 큐에 쌓인 쓰기를 대상 노드에 전달
- Read Repair: 읽기 시 여러 복제본 비교 → 불일치 시 최신 값으로 수정
- Anti-Entropy Repair: 백그라운드에서 Merkle Tree 비교로 전체 데이터 동기화
- 충돌 해결: 같은 키에 양쪽에서 쓰기가 발생했다면 **LWW(타임스탬프 기반)**로 하나를 선택, 나머지는 유실

### 핵심 차이 요약

```
              CP (etcd)                    AP (Cassandra)
파티션 시    소수 파티션 → 서비스 거부      모든 파티션 → 서비스 지속
일관성       항상 보장                      파티션 중 불일치 가능
가용성       소수 파티션 불가용              항상 가용
복구 후      로그 동기화 (데이터 유실 없음)   충돌 해결 (데이터 유실 가능)
적합 용도    분산 락, 설정 관리, 리더 선출    대규모 쓰기, 로그, 분석
```

> **결론:** CP는 "틀린 답을 주느니 차라리 응답하지 않겠다"는 철학이고, AP는 "정확하지 않더라도 일단 응답하겠다"는 철학이다. 어느 것이 더 나은지는 비즈니스 요구사항에 따라 결정된다.
