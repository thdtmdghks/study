# Day 43 - DB: Redis — 자료구조, 캐시 전략, 분산 락

> 71일 CS 커리큘럼 — Day 43

---

## 1. 핵심 질문

> **Cache Stampede가 발생하는 조건과 방지법은?**

→ 섹션 6에서 상세 답변

---

## 2. 개념 설명

### 2.1 Redis 기본: 인메모리, 단일 스레드, 왜 빠른가

Redis(Remote Dictionary Server)는 인메모리 키-값 저장소다.

**왜 빠른가?**

| 요소 | 설명 |
|------|------|
| 인메모리 | 모든 데이터를 RAM에 저장. 디스크 I/O 없음 |
| 단일 스레드 이벤트 루프 | 컨텍스트 스위칭 없음, 락 경합 없음 |
| I/O 멀티플렉싱 | `epoll`/`kqueue`로 수천 개 커넥션을 하나의 스레드로 처리 |
| 효율적 자료구조 | ziplist, intset 등 메모리 최적화된 내부 인코딩 |
| 커널 바이패스 없음 | 단순한 TCP 프로토콜(RESP)로 오버헤드 최소화 |

**단일 스레드의 의미:**

- 명령어 처리는 단일 스레드 (원자성 보장)
- Redis 6.0+부터 I/O 스레드는 멀티스레드 (네트워크 읽기/쓰기)
- `KEYS *` 같은 O(N) 명령은 전체 서버를 블로킹하므로 프로덕션에서 금지

```
# 평균 레이턴시 확인
redis-cli --latency
# 초당 처리량: 단일 인스턴스에서 10만~30만 ops/sec
```

### 2.2 자료구조

Redis는 단순 키-값 저장소가 아니라 **자료구조 서버**다.

#### String
가장 기본. 최대 512MB. 숫자, 문자열, 바이너리 모두 저장 가능.

```redis
SET user:1:name "홍길동"
GET user:1:name

# 원자적 증감
INCR page:views          # 1
INCRBY page:views 10     # 11

# TTL 설정
SET session:abc "data" EX 3600   # 1시간 후 만료
SETNX lock:order:123 "owner1"   # 키가 없을 때만 설정 (분산 락 기초)
```

#### List
양방향 연결 리스트. 큐/스택 구현에 적합.

```redis
LPUSH queue:tasks "task1" "task2"   # 왼쪽 삽입
RPOP queue:tasks                     # 오른쪽 꺼내기 (FIFO 큐)
BRPOP queue:tasks 30                 # 블로킹 팝 (30초 대기)
LRANGE queue:tasks 0 -1             # 전체 조회
```

#### Set
중복 없는 집합. 집합 연산(교집합, 합집합, 차집합) 지원.

```redis
SADD tags:post:1 "redis" "database" "cache"
SADD tags:post:2 "redis" "nosql"

SINTER tags:post:1 tags:post:2      # 교집합: "redis"
SUNION tags:post:1 tags:post:2      # 합집합
SISMEMBER tags:post:1 "redis"       # 멤버 확인: 1
SCARD tags:post:1                    # 원소 수: 3
```

#### Sorted Set (ZSet)
스코어 기반 정렬 집합. 리더보드, 랭킹에 최적.

```redis
ZADD leaderboard 1500 "player:A"
ZADD leaderboard 2300 "player:B"
ZADD leaderboard 1800 "player:C"

ZREVRANGE leaderboard 0 2 WITHSCORES   # 상위 3명 (내림차순)
ZRANK leaderboard "player:A"            # 순위 조회 (0-based)
ZINCRBY leaderboard 500 "player:A"      # 스코어 증가
```

#### Hash
필드-값 쌍의 맵. 객체 저장에 적합.

```redis
HSET user:1 name "홍길동" age 30 email "hong@example.com"
HGET user:1 name                    # "홍길동"
HGETALL user:1                      # 모든 필드-값
HINCRBY user:1 age 1                # 나이 증가
```

#### Bitmap
비트 단위 연산. 대규모 불리언 데이터에 메모리 효율적.

```redis
SETBIT daily:login:2024-01-15 1001 1   # 유저 1001 로그인 기록
GETBIT daily:login:2024-01-15 1001     # 1
BITCOUNT daily:login:2024-01-15        # 로그인 유저 수

# 3일 연속 로그인 유저
BITOP AND active:3days daily:login:2024-01-13 daily:login:2024-01-14 daily:login:2024-01-15
```

#### HyperLogLog
확률적 자료구조. 고유 원소 수 추정. 오차 0.81%, 메모리 12KB 고정.

```redis
PFADD visitors:2024-01-15 "user:1" "user:2" "user:3"
PFADD visitors:2024-01-15 "user:1"   # 중복 무시
PFCOUNT visitors:2024-01-15          # 약 3

# 여러 날 합산
PFMERGE visitors:week visitors:2024-01-15 visitors:2024-01-16
```

#### Stream
로그/이벤트 스트리밍. Kafka와 유사한 컨슈머 그룹 지원.

```redis
XADD events * type "order" amount 50000
XADD events * type "payment" amount 50000

# 컨슈머 그룹 생성
XGROUP CREATE events order-processors $ MKSTREAM

# 컨슈머가 메시지 읽기
XREADGROUP GROUP order-processors consumer1 COUNT 10 BLOCK 5000 STREAMS events >

# 처리 완료 확인
XACK events order-processors "1234567890-0"
```

### 2.3 캐시 전략

#### Cache-Aside (Lazy Loading)
애플리케이션이 직접 캐시를 관리. 가장 일반적.

```
읽기: 캐시 확인 → 미스 시 DB 조회 → 캐시에 저장 → 반환
쓰기: DB에 쓰기 → 캐시 무효화(삭제)
```

| 장점 | 단점 |
|------|------|
| 필요한 데이터만 캐싱 | 첫 요청은 항상 캐시 미스 |
| 캐시 장애 시 DB로 폴백 가능 | 캐시-DB 간 일시적 불일치 가능 |

#### Read-Through
캐시 라이브러리/프록시가 DB 조회를 대행.

```
읽기: 캐시에 요청 → 미스 시 캐시가 직접 DB 조회 → 저장 → 반환
```

- Cache-Aside와 유사하나 로직이 캐시 레이어에 캡슐화됨
- 애플리케이션 코드가 단순해짐

#### Write-Through
쓰기 시 캐시와 DB에 동시에 기록.

```
쓰기: 캐시에 쓰기 → 캐시가 DB에 동기적으로 쓰기
```

| 장점 | 단점 |
|------|------|
| 캐시-DB 일관성 보장 | 쓰기 레이턴시 증가 (2번 쓰기) |
| 읽기 시 항상 캐시 히트 | 사용하지 않는 데이터도 캐싱 |

#### Write-Behind (Write-Back)
쓰기를 캐시에만 하고, DB 반영은 비동기로 배치 처리.

```
쓰기: 캐시에 쓰기 → 큐에 적재 → 비동기로 DB에 배치 쓰기
```

| 장점 | 단점 |
|------|------|
| 쓰기 성능 극대화 | 캐시 장애 시 데이터 유실 위험 |
| DB 부하 감소 (배치) | 구현 복잡도 높음 |

#### 전략 선택 가이드

| 시나리오 | 추천 전략 |
|----------|-----------|
| 읽기 많고 쓰기 적음 | Cache-Aside |
| 읽기/쓰기 균형, 일관성 중요 | Read-Through + Write-Through |
| 쓰기 폭주, 약간의 유실 허용 | Write-Behind |

### 2.4 캐시 문제

#### Cache Stampede (Thundering Herd)

**현상:** 인기 키의 TTL 만료 시 수백~수천 요청이 동시에 DB를 조회.

```
[요청 1] → 캐시 미스 → DB 조회
[요청 2] → 캐시 미스 → DB 조회   ← 동시에 수백 개
[요청 3] → 캐시 미스 → DB 조회
...
→ DB 과부하 → 장애 전파
```

**해결법:** 섹션 6에서 상세 설명.

#### Cache Penetration

**현상:** 존재하지 않는 키를 반복 요청 → 매번 DB 조회 (캐시에 저장할 값이 없으므로).

**해결법:**
1. **Null 캐싱:** 존재하지 않는 키에 대해 빈 값을 짧은 TTL로 캐싱
2. **Bloom Filter:** 요청 전에 블룸 필터로 존재 여부 사전 확인

```redis
# Null 캐싱
SET user:99999 "" EX 60   # 빈 값, 60초 TTL
```

#### Cache Avalanche

**현상:** 대량의 캐시 키가 동시에 만료 → DB에 갑작스러운 부하 폭증.

**해결법:**
1. **TTL 분산:** 기본 TTL + 랜덤 오프셋
2. **다단계 캐시:** L1(로컬) + L2(Redis) 캐시
3. **캐시 워밍:** 서버 시작 시 주요 데이터 미리 로드

```python
import random
base_ttl = 3600
jitter = random.randint(0, 300)  # 0~5분 랜덤
redis.set(key, value, ex=base_ttl + jitter)
```

### 2.5 분산 락: Redlock 알고리즘

단일 Redis 인스턴스의 `SETNX` 기반 락은 페일오버 시 안전하지 않다. Redlock은 N개(보통 5개) 독립 Redis 인스턴스를 사용.

**Redlock 절차:**
1. 현재 시간 기록
2. N개 인스턴스에 순차적으로 락 획득 시도 (짧은 타임아웃)
3. 과반수(N/2+1) 이상에서 락 획득 + 경과 시간 < 락 유효 시간 → 성공
4. 실패 시 모든 인스턴스에서 락 해제

```redis
# 단일 인스턴스 락 (기본)
SET lock:order:123 "uuid-owner" NX PX 30000

# 해제 (Lua 스크립트로 원자적 확인+삭제)
# KEYS[1] = lock:order:123, ARGV[1] = uuid-owner
EVAL "if redis.call('get',KEYS[1]) == ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end" 1 lock:order:123 uuid-owner
```

**Martin Kleppmann의 비판 (2016):**
- GC 일시 정지, 네트워크 지연으로 락이 만료된 후에도 클라이언트가 작업을 계속할 수 있음
- **Fencing Token** 없이는 안전하지 않음: 락 획득 시 단조 증가하는 토큰을 발급하고, 리소스 접근 시 토큰을 검증해야 함
- 시계 동기화(NTP)에 의존하는 것은 분산 시스템에서 위험

**결론:** 효율성(efficiency)을 위한 락은 단일 인스턴스로 충분. 정확성(correctness)이 필요하면 ZooKeeper/etcd 같은 합의 기반 시스템 사용.

### 2.6 Redis Cluster

**해시 슬롯:**
- 전체 키 공간을 16384개 슬롯으로 분할
- 키의 슬롯 = `CRC16(key) % 16384`
- 각 마스터 노드가 슬롯의 일부를 담당

```redis
CLUSTER KEYSLOT "user:1"    # 슬롯 번호 확인

# 해시 태그: 같은 슬롯에 배치 강제
SET {user:1}:name "홍길동"
SET {user:1}:age 30
# {user:1} 부분만으로 슬롯 계산 → 같은 노드에 저장
```

**페일오버:**
1. 슬레이브가 마스터의 하트비트 감지 실패
2. 클러스터 내 과반수 마스터가 해당 마스터를 `PFAIL` → `FAIL`로 판정
3. 해당 마스터의 슬레이브 중 하나가 자동 승격
4. 슬롯 재할당, 클라이언트에 `MOVED` 리다이렉션

### 2.7 영속성: RDB vs AOF

| 항목 | RDB (Snapshot) | AOF (Append Only File) |
|------|----------------|------------------------|
| 방식 | 특정 시점 전체 스냅샷 | 모든 쓰기 명령을 로그로 기록 |
| 파일 크기 | 작음 (압축) | 큼 (명령어 텍스트) |
| 복구 속도 | 빠름 | 느림 (명령 재실행) |
| 데이터 유실 | 마지막 스냅샷 이후 유실 | fsync 정책에 따라 최소화 |
| 성능 영향 | fork() 시 순간 부하 | 지속적 I/O (everysec 권장) |

```
# redis.conf
save 900 1        # 900초 내 1개 이상 변경 시 RDB 저장
save 300 10
save 60 10000

appendonly yes
appendfsync everysec   # 1초마다 fsync (권장)
```

**실무 권장:** RDB + AOF 동시 사용. RDB로 빠른 복구, AOF로 데이터 유실 최소화.

---

## 3. 예시

### 3.1 Cache-Aside 구현

```python
import redis, json

r = redis.Redis()

def get_user(user_id):
    key = f"user:{user_id}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)
    
    user = db.query("SELECT * FROM users WHERE id = %s", user_id)
    if user:
        r.set(key, json.dumps(user), ex=3600)
    else:
        r.set(key, "", ex=60)  # null 캐싱
    return user

def update_user(user_id, data):
    db.execute("UPDATE users SET ... WHERE id = %s", user_id)
    r.delete(f"user:{user_id}")  # 캐시 무효화
```

### 3.2 Redlock 구현

```python
import time, uuid, redis

class Redlock:
    def __init__(self, instances):
        self.instances = [redis.Redis(host=h, port=p) for h, p in instances]
        self.quorum = len(self.instances) // 2 + 1
    
    def acquire(self, resource, ttl=30000):
        val = str(uuid.uuid4())
        acquired, start = 0, time.monotonic()
        for inst in self.instances:
            try:
                if inst.set(resource, val, nx=True, px=ttl):
                    acquired += 1
            except redis.RedisError:
                pass
        elapsed = (time.monotonic() - start) * 1000
        if acquired >= self.quorum and elapsed < ttl:
            return val
        self._release_all(resource, val)
        return None
    
    def release(self, resource, val):
        self._release_all(resource, val)
    
    def _release_all(self, resource, val):
        lua = 'if redis.call("get",KEYS[1])==ARGV[1] then return redis.call("del",KEYS[1]) else return 0 end'
        for inst in self.instances:
            try:
                inst.eval(lua, 1, resource, val)
            except redis.RedisError:
                pass
```

---

## 4. CS 활용

### 4.1 세션 저장소

```redis
# 로그인 시
SET session:abc123 '{"user_id":1,"role":"admin"}' EX 1800

# 요청마다 세션 확인 + TTL 갱신
GET session:abc123
EXPIRE session:abc123 1800
```

- 수평 확장 시 서버 간 세션 공유 문제 해결
- Sticky Session 불필요

### 4.2 리더보드

```redis
# 점수 업데이트
ZINCRBY game:leaderboard 100 "player:42"

# 상위 10명
ZREVRANGE game:leaderboard 0 9 WITHSCORES

# 내 순위 (0-based)
ZREVRANK game:leaderboard "player:42"
```

- O(log N) 삽입/조회. 수백만 유저도 밀리초 응답.

### 4.3 Rate Limiter (Sliding Window)

```redis
# Lua 스크립트: 슬라이딩 윈도우 Rate Limiter
EVAL "
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count < limit then
  redis.call('ZADD', key, now, now .. math.random())
  redis.call('EXPIRE', key, math.ceil(window / 1000))
  return 1
end
return 0
" 1 rate:user:42 1705300000000 60000 100
```

### 4.4 메시지 큐 (Stream 기반)

```redis
# 프로듀서
XADD orders * product "laptop" qty 1

# 컨슈머 그룹 생성
XGROUP CREATE orders order-group $ MKSTREAM

# 컨슈머 읽기
XREADGROUP GROUP order-group worker1 COUNT 5 BLOCK 2000 STREAMS orders >

# 처리 완료
XACK orders order-group "1705300000000-0"

# 미처리 메시지 확인
XPENDING orders order-group
```

---

## 5. 면접 질문 & 답변

### Q1. Redis가 단일 스레드인데 왜 빠른가?

Redis의 병목은 CPU가 아니라 네트워크 I/O와 메모리 접근이다. 단일 스레드로 명령을 처리하면 락 경합과 컨텍스트 스위칭이 없어 오버헤드가 최소화된다. I/O 멀티플렉싱(`epoll`)으로 수만 개 커넥션을 효율적으로 처리하고, 모든 데이터가 메모리에 있어 디스크 I/O가 없다. 또한 ziplist, intset 등 메모리 최적화된 내부 인코딩을 사용한다. Redis 6.0부터는 네트워크 I/O만 멀티스레드로 처리하여 처리량을 더 높였다.

### Q2. Cache-Aside에서 캐시와 DB 간 불일치는 어떻게 해결하는가?

Cache-Aside의 쓰기 패턴은 "DB 업데이트 → 캐시 삭제"다. 캐시를 갱신(update)하지 않고 삭제(invalidate)하는 이유는 동시 쓰기 시 순서 역전 문제를 방지하기 위해서다. 그럼에도 극히 드문 경쟁 조건이 존재한다: 읽기 미스 → DB 조회 → (이 사이에 다른 쓰기 발생) → 오래된 값을 캐시에 저장. 이를 완화하려면 짧은 TTL 설정, 쓰기 시 지연 삭제(double delete), 또는 CDC(Change Data Capture) 기반 캐시 무효화를 사용한다.

### Q3. Redlock의 한계와 대안은?

Redlock은 N개 독립 Redis 인스턴스에서 과반수 락을 획득하는 알고리즘이다. Martin Kleppmann은 GC 일시 정지나 네트워크 지연으로 클라이언트가 락 만료를 인지하지 못한 채 작업을 계속할 수 있다고 비판했다. 또한 시스템 시계에 의존하는 점도 문제다. 정확성이 중요한 경우 fencing token 패턴을 적용하거나, ZooKeeper/etcd 같은 합의 기반 분산 코디네이터를 사용해야 한다. 단순히 중복 작업 방지(효율성) 목적이라면 단일 Redis 인스턴스의 `SET NX PX`로 충분하다.

---

## 6. 핵심 질문 답변: Cache Stampede

### Cache Stampede란?

인기 있는 캐시 키의 TTL이 만료되는 순간, 해당 키를 요청하는 수백~수천 개의 동시 요청이 모두 캐시 미스를 경험하고 동시에 DB를 조회하는 현상이다. **Thundering Herd Problem**이라고도 한다.

### 발생 조건

1. **높은 동시 요청:** 해당 키에 대한 QPS가 높음
2. **TTL 만료:** 캐시 키가 만료되는 정확한 시점
3. **느린 DB 조회:** 캐시 재생성에 시간이 걸림 (그 사이 더 많은 요청이 미스)

### 4가지 방지법

#### 1. 뮤텍스 락 (Locking)

캐시 미스 시 하나의 요청만 DB를 조회하고, 나머지는 대기.

```python
def get_with_lock(key):
    val = r.get(key)
    if val:
        return val
    lock_key = f"lock:{key}"
    if r.set(lock_key, "1", nx=True, ex=10):
        val = db.query(key)
        r.set(key, val, ex=3600)
        r.delete(lock_key)
        return val
    time.sleep(0.05)
    return r.get(key) or get_with_lock(key)  # 재시도
```

- 장점: DB 요청을 1개로 제한
- 단점: 대기 시간 발생, 락 홀더 실패 시 데드락 위험

#### 2. 논리적 만료 (Logical Expiration)

TTL을 설정하지 않고, 값 안에 만료 시간을 저장. 만료 시 백그라운드에서 갱신.

```python
def get_with_logical_expiry(key):
    data = json.loads(r.get(key))  # TTL 없이 영구 저장
    if time.time() < data["expires_at"]:
        return data["value"]
    # 만료됨 → 백그라운드 갱신, 일단 오래된 값 반환
    if r.set(f"lock:{key}", "1", nx=True, ex=10):
        threading.Thread(target=refresh_cache, args=(key,)).start()
    return data["value"]  # stale 데이터 반환
```

- 장점: 대기 없음, 항상 즉시 응답
- 단점: 짧은 시간 동안 오래된 데이터 반환 가능

#### 3. 확률적 조기 갱신 (Probabilistic Early Expiration / XFetch)

만료 전에 확률적으로 미리 캐시를 갱신. 만료 시점에 가까울수록 갱신 확률 증가.

```python
import math, random

def xfetch(key, ttl, beta=1.0):
    data = json.loads(r.get(key))
    remaining = data["expires_at"] - time.time()
    # delta = 마지막 계산 소요 시간
    if remaining - data["delta"] * beta * math.log(random.random()) > 0:
        return data["value"]
    # 조기 갱신 트리거
    val, delta = timed_db_query(key)
    r.set(key, json.dumps({"value": val, "expires_at": time.time() + ttl, "delta": delta}))
    return val
```

- 장점: 락 없이 stampede 방지, 수학적으로 최적
- 단점: 구현 복잡도

#### 4. TTL 분산 + 캐시 워밍

가장 단순한 방법. 키마다 TTL에 랜덤 지터를 추가하여 동시 만료 방지.

```python
base_ttl = 3600
jitter = random.randint(0, 600)
r.set(key, value, ex=base_ttl + jitter)
```

- 서버 시작 시 인기 키를 미리 로드(캐시 워밍)하여 콜드 스타트 방지
- 장점: 구현 간단
- 단점: 개별 인기 키의 stampede는 완전히 방지하지 못함

### 정리

| 방법 | Stale 데이터 | 구현 난이도 | 효과 |
|------|-------------|------------|------|
| 뮤텍스 락 | 없음 | 중 | 높음 |
| 논리적 만료 | 짧은 시간 가능 | 중 | 높음 |
| XFetch (확률적) | 거의 없음 | 상 | 매우 높음 |
| TTL 분산 | 없음 | 하 | 중 |

실무에서는 **뮤텍스 락 + TTL 분산**을 조합하여 사용하는 것이 가장 일반적이다.