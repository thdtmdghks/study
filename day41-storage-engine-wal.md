# Day 41 - DB: 스토리지 엔진, WAL, 장애 복구

> 71일 CS 커리큘럼 — Day 41

---

## 1. 핵심 질문

> **WAL(Write-Ahead Logging)이 데이터 무결성을 보장하는 원리는 무엇인가?**

데이터베이스가 크래시되더라도 커밋된 트랜잭션은 반드시 복구되고, 미완료 트랜잭션은 롤백되어야 한다.
WAL은 이 **내구성(Durability)** 과 **원자성(Atomicity)** 을 어떻게 동시에 달성하는가?

---

## 2. 개념 설명

### 2.1 스토리지 엔진

스토리지 엔진은 데이터를 디스크에 **어떻게 저장하고 읽는지** 결정하는 핵심 컴포넌트다.

#### InnoDB vs MyISAM

| 특성 | InnoDB | MyISAM |
|------|--------|--------|
| 트랜잭션 | ✅ ACID 완전 지원 | ❌ 미지원 |
| 잠금 수준 | 행 단위(Row-level) | 테이블 단위(Table-level) |
| 외래 키 | ✅ 지원 | ❌ 미지원 |
| 크래시 복구 | ✅ WAL 기반 자동 복구 | ❌ 수동 복구 필요 |
| 인덱스 구조 | Clustered Index (B+Tree) | Non-clustered Index |
| 버퍼 풀 | ✅ 자체 버퍼 풀 관리 | OS 파일 캐시 의존 |
| 전문 검색 | ✅ (5.6+) | ✅ |
| 적합 워크로드 | OLTP, 동시성 높은 환경 | 읽기 전용, 분석 |

```
InnoDB 아키텍처:
┌─────────────────────────────────────┐
│           InnoDB Engine             │
│  ┌───────────┐  ┌───────────────┐  │
│  │ Buffer    │  │ Redo Log      │  │
│  │ Pool      │  │ (WAL)         │  │
│  │ ┌───────┐ │  │ ┌───────────┐ │  │
│  │ │Dirty  │ │  │ │LSN: 1001 │ │  │
│  │ │Pages  │ │  │ │LSN: 1002 │ │  │
│  │ └───────┘ │  │ │LSN: 1003 │ │  │
│  └─────┬─────┘  │ └───────────┘ │  │
│        │        └───────┬───────┘  │
│        ▼                ▼          │
│  ┌──────────┐   ┌──────────────┐   │
│  │Tablespace│   │ Redo Log     │   │
│  │ (.ibd)   │   │ Files        │   │
│  └──────────┘   └──────────────┘   │
└─────────────────────────────────────┘
```

#### LSM Tree vs B-Tree

```
B-Tree (읽기 최적화):                    LSM Tree (쓰기 최적화):

    ┌───[50]───┐                         MemTable (메모리)
    │          │                         ┌──────────────┐
 [20,30]    [70,80]                      │ Key → Value  │
  / | \     / | \                        │ (정렬된 상태) │
 .. .. ..  .. .. ..                      └──────┬───────┘
                                                │ Flush
 • In-place 업데이트                      ┌──────▼───────┐
 • 읽기: O(log N)                        │  SSTable L0  │
 • 쓰기: 랜덤 I/O 발생                   ├──────────────┤
                                         │  SSTable L1  │
                                         ├──────────────┤
                                         │  SSTable L2  │
                                         └──────────────┘
                                          • Append-only 쓰기
                                          • 쓰기: O(1) 메모리
                                          • 읽기: 여러 레벨 탐색
```

| 특성 | B-Tree | LSM Tree |
|------|--------|----------|
| 쓰기 성능 | 느림 (랜덤 I/O) | 빠름 (순차 I/O) |
| 읽기 성능 | 빠름 (단일 경로) | 느림 (다중 레벨 탐색) |
| 공간 효율 | 보통 (페이지 단편화) | 높음 (컴팩션 후) |
| 쓰기 증폭 | 낮음 | 높음 (컴팩션) |
| 대표 DB | MySQL, PostgreSQL | RocksDB, Cassandra, LevelDB |
| 적합 워크로드 | 읽기 중심 OLTP | 쓰기 중심 워크로드 |

**트레이드오프 핵심:**
- B-Tree: **읽기 최적화** → 데이터를 제자리(in-place)에서 업데이트, 탐색 경로가 짧음
- LSM Tree: **쓰기 최적화** → 메모리에 먼저 쓰고 배치로 디스크에 플러시, 순차 I/O 활용

---

### 2.2 WAL (Write-Ahead Logging)

WAL의 핵심 원칙: **데이터 페이지를 수정하기 전에, 반드시 로그를 먼저 디스크에 기록한다.**

#### WAL 원칙 (Write-Ahead Logging Protocol)

1. **Redo 규칙**: 커밋된 트랜잭션의 변경 사항은 데이터 페이지가 디스크에 쓰이기 전에 로그가 먼저 디스크에 기록되어야 한다
2. **Undo 규칙**: 더티 페이지가 디스크에 쓰이기 전에, 해당 변경의 Undo 로그가 먼저 디스크에 기록되어야 한다
3. **커밋 시점**: 트랜잭션 커밋 시 모든 로그 레코드가 디스크에 플러시되어야 한다 (`fsync`)

```
WAL 쓰기 순서:

  트랜잭션 T1: UPDATE account SET balance = 500 WHERE id = 1

  ① 로그 버퍼에 Redo/Undo 레코드 기록
     ┌─────────────────────────────────────┐
     │ Log Buffer (메모리)                 │
     │ LSN=1001: <T1, page5, old=1000,    │
     │           new=500, UNDO/REDO>       │
     └──────────────┬──────────────────────┘
                    │ ② fsync (로그 먼저!)
                    ▼
     ┌─────────────────────────────────────┐
     │ WAL File (디스크) ← 순차 쓰기       │
     │ [LSN:1001][LSN:1002][LSN:1003]...  │
     └─────────────────────────────────────┘

  ③ 버퍼 풀의 데이터 페이지 수정 (메모리)
     ┌─────────────────────────────────────┐
     │ Buffer Pool                         │
     │ Page 5: balance = 500 (Dirty)       │
     └─────────────────────────────────────┘

  ④ 나중에 체크포인트 시 Dirty Page 플러시
     → 데이터 파일에 반영 (랜덤 I/O)
```

#### 로그 구조

```
WAL 로그 레코드 구조:
┌──────┬──────┬────────┬──────────┬──────────┬──────────┬──────────┐
│ LSN  │ TxID │  Type  │ Page ID  │ Offset   │ Before   │ After    │
│      │      │        │          │          │ Image    │ Image    │
├──────┼──────┼────────┼──────────┼──────────┼──────────┼──────────┤
│ 1001 │ T1   │ UPDATE │ Page 5   │ 120      │ 1000     │ 500      │
│ 1002 │ T1   │ COMMIT │ -        │ -        │ -        │ -        │
│ 1003 │ T2   │ INSERT │ Page 8   │ 200      │ NULL     │ {row}    │
│ 1004 │ T2   │ ABORT  │ -        │ -        │ -        │ -        │
└──────┴──────┴────────┴──────────┴──────────┴──────────┴──────────┘
```

- **LSN (Log Sequence Number)**: 로그 레코드의 고유 식별자, 단조 증가
- **Redo 로그**: 변경 후 값(After Image) → 크래시 후 커밋된 변경 재적용
- **Undo 로그**: 변경 전 값(Before Image) → 미완료 트랜잭션 롤백

#### 체크포인트 (Checkpoint)

체크포인트는 **복구 시작 지점**을 설정하여 복구 시간을 단축한다.

```
WAL 타임라인과 체크포인트:

  LSN: 1000    1050    1100    1150    1200    1250
  ──────┼────────┼───────┼───────┼───────┼───────┼──→
        │        │       │       │       │       │
     [Chkpt]  [T1     [T2    [Chkpt] [T3    [Crash]
      Start   Begin]  Begin]         Begin]
        │                       │               │
        └── 이전 로그: 안전 ──┘               │
                                │               │
                                └─ 복구 범위 ──┘
                                  (Redo/Undo 대상)
```

- **Fuzzy Checkpoint**: 체크포인트 중에도 트랜잭션 계속 수행 가능 (InnoDB 방식)
- **Sharp Checkpoint**: 모든 Dirty Page 플러시 후 체크포인트 기록 (셧다운 시)

---

### 2.3 장애 복구: ARIES 알고리즘

ARIES(Algorithm for Recovery and Isolation Exploiting Semantics)는 WAL 기반 복구의 표준 알고리즘이다.

#### 3단계 복구 과정

```
ARIES 복구 흐름:

  ┌─────────────────────────────────────────────────────┐
  │              Phase 1: 분석 (Analysis)                │
  │  • 마지막 체크포인트부터 로그 끝까지 스캔            │
  │  • Dirty Page Table (DPT) 재구성                    │
  │  • Active Transaction Table (ATT) 재구성            │
  │  → 어떤 페이지가 Dirty인지, 어떤 Tx가 활성인지 파악  │
  └──────────────────────┬──────────────────────────────┘
                         ▼
  ┌─────────────────────────────────────────────────────┐
  │              Phase 2: Redo (재실행)                  │
  │  • 체크포인트 시점부터 로그 끝까지 순방향 스캔       │
  │  • DPT에 있는 모든 변경을 무조건 재적용              │
  │  • 커밋/미커밋 구분 없이 모두 Redo                   │
  │  → "Repeating History" 원칙                         │
  └──────────────────────┬──────────────────────────────┘
                         ▼
  ┌─────────────────────────────────────────────────────┐
  │              Phase 3: Undo (취소)                    │
  │  • ATT에서 미완료(커밋 안 된) 트랜잭션 식별          │
  │  • 로그를 역방향으로 스캔하며 Undo 수행              │
  │  • Undo 작업도 로그에 기록 (CLR: Compensation Log)  │
  │  → 원자성 보장                                      │
  └─────────────────────────────────────────────────────┘
```

#### 크래시 복구 상세 시나리오

```
크래시 시점의 트랜잭션 상태:

  시간 →
  T1: ──[Begin]──[Write A]──[Write B]──[Commit]──────────
  T2: ──────────[Begin]──[Write C]──[Write D]──────[Crash!]
  T3: ──────────────────[Begin]──[Write E]──[Commit]──
                                                    ↑
                                                  크래시

  복구 결과:
  • T1: Commit 완료 → Redo ✅ (변경 유지)
  • T2: Commit 미완료 → Redo 후 Undo ↩️ (변경 취소)
  • T3: Commit 완료 → Redo ✅ (변경 유지)
```

---

### 2.4 버퍼 풀 (Buffer Pool)

버퍼 풀은 디스크 I/O를 줄이기 위해 **데이터 페이지를 메모리에 캐싱**하는 영역이다.

```
버퍼 풀 구조:
┌─────────────────────────────────────────────┐
│                Buffer Pool                   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Page 1  │ │ Page 5  │ │ Page 12 │  ...  │
│  │ Clean   │ │ Dirty ● │ │ Dirty ● │       │
│  └─────────┘ └─────────┘ └─────────┘       │
│                                              │
│  LRU List: [Page12] → [Page5] → [Page1]    │
│  Flush List: [Page5(LSN:1001)]              │
│              [Page12(LSN:1003)]              │
└─────────────────────────────────────────────┘
```

#### Dirty Page & 플러시 전략

- **Dirty Page**: 메모리에서 수정되었지만 아직 디스크에 반영되지 않은 페이지
- **Flush List**: Dirty Page를 LSN 순서로 관리, 오래된 것부터 플러시
- **플러시 트리거**:
  - Redo 로그 공간 부족 시 (Adaptive Flushing)
  - 버퍼 풀 여유 공간 부족 시 (LRU Flushing)
  - 체크포인트 시
  - 정상 셧다운 시

#### Double Write Buffer

InnoDB의 **Partial Write(부분 쓰기)** 문제 해결 메커니즘:

```
문제: 16KB 페이지 쓰기 중 크래시 → 4KB만 기록됨 (Torn Page)

Double Write Buffer 동작:
                                    
  ① Dirty Pages를 Double Write Buffer에 순차 기록
  ┌──────────────────────────────────┐
  │ Double Write Buffer (2MB, 디스크) │
  │ [Page5][Page12][Page20]...       │
  └──────────────┬───────────────────┘
                 │ ② fsync
                 ▼
  ③ 실제 테이블스페이스 위치에 랜덤 쓰기
  ┌──────────────────────────────────┐
  │ Tablespace (.ibd)               │
  │ ....[Page5]....[Page12]....     │
  └──────────────────────────────────┘

  크래시 복구 시:
  • Torn Page 감지 → Double Write Buffer에서 정상 복사본 복원
  • 그 후 WAL Redo 적용
```

---

## 3. 예시

### 3.1 WAL 쓰기 과정 시각화

```
트랜잭션: 계좌 A에서 B로 500원 이체

Step 1: BEGIN TRANSACTION
  Log Buffer: [LSN:100, T1, BEGIN]

Step 2: UPDATE accounts SET balance = balance - 500 WHERE id = 'A'
  Log Buffer: [LSN:101, T1, UPDATE, PageA, old=1000, new=500]
  Buffer Pool: PageA.balance = 500 (Dirty ●)

Step 3: UPDATE accounts SET balance = balance + 500 WHERE id = 'B'
  Log Buffer: [LSN:102, T1, UPDATE, PageB, old=2000, new=2500]
  Buffer Pool: PageB.balance = 2500 (Dirty ●)

Step 4: COMMIT
  ┌──────────────────────────────────────────┐
  │ ① Log Buffer → WAL 파일 (fsync)          │
  │    [LSN:100][LSN:101][LSN:102][COMMIT]   │
  │    ↑ 순차 쓰기 (빠름!)                    │
  │                                           │
  │ ② 클라이언트에 "COMMIT OK" 응답           │
  │    → 이 시점에서 내구성 보장됨             │
  │                                           │
  │ ③ Dirty Page는 나중에 비동기 플러시        │
  │    PageA, PageB → 디스크 (랜덤 I/O)       │
  └──────────────────────────────────────────┘
```

### 3.2 크래시 복구 시나리오

```
시나리오: Step 4의 ②까지 완료 후 크래시 (Dirty Page 미플러시)

  WAL 파일 (디스크):
  [LSN:100, BEGIN][LSN:101, A→500][LSN:102, B→2500][COMMIT T1]
  
  데이터 파일 (디스크) — 아직 옛날 값:
  PageA.balance = 1000  (구 값)
  PageB.balance = 2000  (구 값)

  ─── DB 재시작 ───

  Phase 1 (분석):
    → T1은 COMMIT 기록 있음 → Redo 대상
    → DPT: {PageA, PageB}

  Phase 2 (Redo):
    → LSN:101 적용: PageA.balance = 1000 → 500 ✅
    → LSN:102 적용: PageB.balance = 2000 → 2500 ✅

  Phase 3 (Undo):
    → 미완료 트랜잭션 없음 → 스킵

  결과: 이체 트랜잭션 완벽 복구! 💰
```

### 3.3 LSM Tree 컴팩션 과정

```
LSM Tree 컴팩션 (Leveled Compaction):

  쓰기 요청 → MemTable (메모리, 정렬)
                  │
                  │ MemTable 가득 참
                  ▼
  Level 0:  [SST-a] [SST-b] [SST-c]    ← 범위 겹침 허용
                  │
                  │ L0 파일 수 초과 → Compaction 트리거
                  ▼
  Level 1:  [SST-1: a~f] [SST-2: g~m] [SST-3: n~z]
                  │
                  │ L1 크기 초과 → L2와 병합
                  ▼
  Level 2:  [SST-A: a~c] [SST-B: d~f] [SST-C: g~i] ...

  컴팩션 과정 (L0 → L1 예시):
  ┌─────────────┐     ┌─────────────┐
  │ SST-a (L0)  │     │ SST-1 (L1)  │
  │ key1: v2    │     │ key1: v1    │
  │ key3: v1    │     │ key2: v1    │
  └──────┬──────┘     └──────┬──────┘
         │    Merge Sort     │
         └────────┬──────────┘
                  ▼
         ┌─────────────┐
         │ 새 SST (L1) │
         │ key1: v2 ←── 최신 값 유지
         │ key2: v1    │
         │ key3: v1    │
         └─────────────┘
  • 삭제된 키(Tombstone)도 이 과정에서 제거
  • 쓰기 증폭: 같은 데이터가 여러 번 재기록됨
```

---

## 4. CS 활용

### 4.1 PostgreSQL WAL

```
PostgreSQL WAL 아키텍처:

  클라이언트 → Backend Process
                    │
                    ▼
              Shared Buffers (버퍼 풀)
                    │
                    ├──→ WAL Buffer → WAL Segment Files
                    │         (pg_wal/ 디렉토리)
                    │         • 16MB 단위 세그먼트
                    │         • 순환 재사용
                    │
                    └──→ bgwriter / checkpointer
                              → Data Files
```

- **pg_wal**: WAL 세그먼트 파일 저장 디렉토리
- **wal_level**: `minimal` / `replica` / `logical` — 복제 수준 설정
- **Streaming Replication**: WAL 레코드를 실시간으로 Standby에 전송
- **Point-in-Time Recovery (PITR)**: WAL 아카이브를 이용한 특정 시점 복구

### 4.2 RocksDB (LSM Tree 기반)

```
RocksDB 아키텍처:

  Write Request
       │
       ▼
  ┌──────────┐    ┌──────────────┐
  │ MemTable │    │ WAL (Journal)│  ← 내구성 보장
  │ (Active) │    └──────────────┘
  └────┬─────┘
       │ Immutable로 전환
       ▼
  ┌──────────┐
  │ MemTable │ → Flush → SST File (L0)
  │(Immutable)│
  └──────────┘
```

- Facebook이 LevelDB를 포크하여 개발
- **Column Family**: 논리적 데이터 분리 단위
- **Bloom Filter**: 읽기 시 불필요한 SST 파일 탐색 방지
- **Block Cache**: 자주 읽는 데이터 블록 메모리 캐싱
- 활용: MySQL(MyRocks), TiKV, CockroachDB의 스토리지 엔진

### 4.3 로그 기반 시스템: Apache Kafka

Kafka는 WAL의 개념을 **메시징 시스템 전체 아키텍처**로 확장한 사례다.

```
Kafka의 로그 구조:

  Partition 0:
  ┌────┬────┬────┬────┬────┬────┐
  │ 0  │ 1  │ 2  │ 3  │ 4  │ 5  │ → Offset (= LSN과 유사)
  └────┴────┴────┴────┴────┴────┘
  Append-only, Immutable, 순차 I/O

  공통점:
  • Append-only 순차 쓰기 → 높은 처리량
  • Offset 기반 순서 보장 (= LSN)
  • 로그 보존 정책 (= 체크포인트 후 로그 삭제)
  • Consumer Offset = 복구 시작 지점 (= Checkpoint)
```

---

## 5. 면접 질문 & 답변

### Q1. WAL은 왜 데이터 파일에 직접 쓰지 않고 로그를 먼저 쓰는가?

**A:**
WAL이 로그를 먼저 쓰는 이유는 **성능**과 **안전성** 두 가지다.

1. **성능**: WAL은 **순차 쓰기(Sequential I/O)** 다. 데이터 파일의 실제 페이지 위치에 쓰는 것은 **랜덤 I/O**로, HDD 기준 100배 이상 느리다. 로그를 순차적으로 빠르게 기록한 뒤, 데이터 페이지는 나중에 배치로 플러시하면 전체 처리량이 크게 향상된다.

2. **안전성**: 크래시 시 로그만 있으면 모든 커밋된 변경을 재구성할 수 있다. 데이터 파일에 직접 쓰다가 크래시되면 **부분 업데이트(Partial Update)** 상태가 되어 일관성이 깨진다. WAL은 "로그에 있으면 복구 가능, 없으면 없던 일"이라는 명확한 기준을 제공한다.

3. **그룹 커밋(Group Commit)**: 여러 트랜잭션의 로그를 모아서 한 번에 `fsync`하여 디스크 I/O 횟수를 줄일 수 있다.

---

### Q2. ARIES 알고리즘에서 Redo 단계가 커밋되지 않은 트랜잭션도 재실행하는 이유는?

**A:**
ARIES의 Redo 단계는 **"Repeating History"** 원칙을 따른다. 커밋 여부와 관계없이 모든 변경을 재적용하는 이유:

1. **물리적 일관성 복원**: 크래시 시점의 정확한 데이터베이스 상태를 먼저 재현해야 한다. 일부 Dirty Page는 디스크에 플러시되었고 일부는 아닐 수 있어, 선택적 Redo는 불일치를 유발한다.

2. **Undo의 전제 조건**: Undo 단계에서 미완료 트랜잭션을 롤백하려면, 해당 트랜잭션의 변경이 메모리에 존재해야 한다. Redo로 모든 변경을 복원한 뒤에야 정확한 Undo가 가능하다.

3. **CLR(Compensation Log Record)**: Undo 중에도 로그를 기록하므로, Undo 도중 재크래시가 발생해도 안전하게 복구를 이어갈 수 있다.

---

### Q3. LSM Tree에서 쓰기 증폭(Write Amplification)이란 무엇이며, 어떻게 완화하는가?

**A:**
**쓰기 증폭**은 사용자가 1바이트를 쓸 때 실제 디스크에는 N바이트가 기록되는 현상이다.

- **원인**: LSM Tree의 컴팩션 과정에서 같은 데이터가 L0 → L1 → L2 → ... 로 반복 재기록된다. Leveled Compaction 기준 쓰기 증폭은 약 `O(레벨 수 × 레벨 크기 비율)`이다.

- **완화 방법**:
  - **Tiered Compaction**: 같은 레벨 내 여러 SST를 허용하여 컴팩션 빈도를 줄임 (Cassandra 기본)
  - **레벨 크기 비율 조정**: `level_compaction_dynamic_level_bytes` 등으로 비율 최적화
  - **Key-Value 분리**: 큰 Value는 별도 로그에 저장하고 LSM에는 포인터만 유지 (WiscKey, BlobDB)
  - **Bloom Filter**: 불필요한 읽기를 줄여 간접적으로 컴팩션 부하 감소

---

## 6. 핵심 질문 답변

> **WAL이 데이터 무결성을 보장하는 원리**

### 순차 쓰기 vs 랜덤 쓰기의 성능 차이

```
디스크 I/O 성능 비교:

  순차 쓰기 (WAL):          랜덤 쓰기 (데이터 파일):
  ┌──┬──┬──┬──┬──┐          ┌──┐   ┌──┐      ┌──┐
  │L1│L2│L3│L4│L5│          │P5│   │P2│      │P8│
  └──┴──┴──┴──┴──┘          └──┘   └──┘      └──┘
  → 연속된 위치에 기록        → 디스크 헤드 이동 필요

  HDD: 순차 ~200MB/s vs 랜덤 ~1MB/s (200배 차이)
  SSD: 순차 ~500MB/s vs 랜덤 ~50MB/s (10배 차이)
```

### WAL의 복구 보장 원리

WAL이 데이터 무결성을 보장하는 메커니즘은 다음과 같다:

1. **Write-Ahead 원칙**: 데이터 변경 전 로그를 먼저 디스크에 기록한다. 이로써 크래시 후에도 로그를 통해 모든 커밋된 변경을 재구성할 수 있다.

2. **순차 쓰기의 원자성**: WAL 레코드는 작은 단위로 순차 기록되므로, 부분 쓰기 가능성이 극히 낮다. 체크섬으로 손상된 레코드를 감지한다.

3. **Redo + Undo 이중 보장**:
   - Redo 로그: 커밋된 트랜잭션의 변경을 재적용 → **내구성(Durability)**
   - Undo 로그: 미완료 트랜잭션의 변경을 취소 → **원자성(Atomicity)**

4. **체크포인트**: 주기적으로 Dirty Page를 플러시하고 복구 시작점을 기록하여, 복구 시간을 제한한다.

```
WAL 복구 보장 요약:

  정상 운영:
  [로그 기록] → [커밋 응답] → [비동기 페이지 플러시]
       ↑              ↑
    안전 보장점     클라이언트 확인

  크래시 복구:
  [WAL 스캔] → [Redo: 커밋된 것 재적용] → [Undo: 미완료 것 취소]
                        ↓                          ↓
                   내구성 보장                  원자성 보장
```

**결론**: WAL은 "비싼 랜덤 I/O를 싼 순차 I/O로 대체"하면서도, 로그의 완전성을 통해 어떤 크래시 시나리오에서든 데이터 일관성을 복구할 수 있는 메커니즘이다. 이것이 거의 모든 현대 데이터베이스가 WAL을 채택하는 이유다.
