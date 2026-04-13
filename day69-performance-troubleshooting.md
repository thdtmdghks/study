# Day 69 - 실무: 성능 최적화, 트러블슈팅, 프로파일링

> 71일 CS 커리큘럼 - Day 69 | 실무에서 가장 중요한 성능 문제 해결 역량

---

## 1. 핵심 질문

> **"프로덕션 환경에서 병목 지점을 찾는 체계적인 접근법은 무엇인가?"**

성능 문제는 항상 "느리다"는 모호한 증상으로 시작된다. 감이 아닌 데이터 기반으로 병목을 좁혀가는 체계적 프레임워크가 필요하다.

---

## 2. 개념 설명

### 2.1 성능 최적화 3대 원칙

```
┌─────────────────────────────────────────────────┐
│            성능 최적화 원칙 피라미드              │
│                                                 │
│                 ▲ 측정 먼저                      │
│                / \  (Measure First)              │
│               /   \                              │
│              /─────\                             │
│             / 80/20 \                            │
│            /  법칙    \                           │
│           /───────────\                          │
│          / 조기 최적화  \                         │
│         /   경계 (Avoid) \                        │
│        /─────────────────\                       │
└─────────────────────────────────────────────────┘
```

#### 원칙 1: 측정 먼저 (Measure First)

- **추측하지 말고 측정하라** — "이 부분이 느릴 것 같다"는 대부분 틀린다
- 프로파일링 없이 최적화하면 오히려 코드 복잡도만 증가
- 베이스라인 측정 → 변경 → 재측정 사이클 반복

```
Before: Response Time = 2.3s
  → 프로파일링 결과: DB 쿼리 1.8s (78%)
After (쿼리 최적화): Response Time = 0.4s ✅
```

#### 원칙 2: 80/20 법칙 (파레토 원칙)

- 전체 성능 문제의 80%는 코드의 20%에서 발생
- **핫스팟(Hot Spot)** 을 찾아 집중 최적화
- 전체를 고르게 최적화하는 것은 비효율적

#### 원칙 3: 조기 최적화 경계

> *"Premature optimization is the root of all evil"* — Donald Knuth

- 먼저 올바르게 동작하는 코드를 작성
- 성능 문제가 실제로 발생했을 때 최적화
- 단, **아키텍처 수준의 결정**은 초기에 신중하게 (DB 선택, 캐시 전략 등)

---

### 2.2 프로파일링 (Profiling)

```
┌──────────────────────────────────────────────────────┐
│                  프로파일링 유형                       │
│                                                      │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │   CPU    │   │   Memory     │   │    I/O       │ │
│  │ Profiling│   │  Profiling   │   │  Profiling   │ │
│  ├──────────┤   ├──────────────┤   ├──────────────┤ │
│  │ 함수별   │   │ 힙 사용량    │   │ 디스크 I/O   │ │
│  │ 실행시간 │   │ 객체 할당    │   │ 네트워크 I/O │ │
│  │ 호출횟수 │   │ GC 빈도     │   │ DB 쿼리 시간 │ │
│  │ 콜스택   │   │ 메모리 누수  │   │ 파일 접근    │ │
│  └──────────┘   └──────────────┘   └──────────────┘ │
└──────────────────────────────────────────────────────┘
```

#### CPU 프로파일링

- **샘플링 방식**: 일정 간격으로 콜스택 스냅샷 (낮은 오버헤드)
- **계측 방식**: 모든 함수 진입/종료 기록 (정확하지만 느림)

```bash
# Java: async-profiler (프로덕션 사용 가능, 낮은 오버헤드)
./asprof -d 30 -f profile.html <PID>

# Python: py-spy (샘플링 기반)
py-spy record -o profile.svg --pid <PID>

# Go: pprof (내장)
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Node.js: --prof 플래그
node --prof app.js
node --prof-process isolate-*.log > processed.txt
```

#### 메모리 프로파일링

```bash
# Java: 힙 덤프 생성
jmap -dump:format=b,file=heap.hprof <PID>
# 또는 OOM 시 자동 덤프
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/

# Go: 메모리 프로파일
go tool pprof http://localhost:6060/debug/pprof/heap

# Python: tracemalloc
python -c "
import tracemalloc
tracemalloc.start()
# ... 코드 실행 ...
snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics('lineno')[:10]:
    print(stat)
"
```

#### I/O 프로파일링

```bash
# Linux: 시스템 레벨 I/O 모니터링
iostat -x 1          # 디스크 I/O 통계
iotop                # 프로세스별 I/O 사용량
strace -e trace=read,write -p <PID>  # 시스템콜 추적

# 네트워크 I/O
ss -s                # 소켓 통계 요약
tcpdump -i eth0 -c 100  # 패킷 캡처
```

---

### 2.3 핵심 도구

#### 스레드 덤프 (Thread Dump)

JVM 기반 애플리케이션에서 모든 스레드의 현재 상태와 콜스택을 캡처한다.

```bash
# 스레드 덤프 생성
jstack <PID> > thread_dump.txt
# 또는
kill -3 <PID>  # SIGQUIT → stdout으로 출력
```

스레드 상태 분류:
```
┌─────────────┬──────────────────────────────────┐
│ 상태         │ 의미                              │
├─────────────┼──────────────────────────────────┤
│ RUNNABLE    │ CPU에서 실행 중 또는 실행 대기     │
│ BLOCKED     │ 모니터 락 획득 대기 (동기화 병목)  │
│ WAITING     │ 다른 스레드의 notify 대기          │
│ TIMED_WAIT  │ 타임아웃이 있는 대기               │
└─────────────┴──────────────────────────────────┘
```

#### 힙 덤프 (Heap Dump)

- JVM 힙 메모리의 전체 스냅샷
- Eclipse MAT, VisualVM으로 분석
- **Dominator Tree**: 메모리를 가장 많이 점유하는 객체 트리
- **Leak Suspects**: 자동 메모리 누수 후보 탐지

#### Flame Graph

```
┌─────────────────────────────────────────────────┐
│                  Flame Graph                     │
│                                                 │
│  ████████████████████████████████████████  main │
│  ██████████████████████  ████████  handleReq    │
│  ████████████  ████████  ████████  processData  │
│  ████████  ██  ██  ████  ██  ████  queryDB     │
│  ████  ██  ██  ██  ████  ██  ██    serialize   │
│                                                 │
│  X축 = 샘플 비율 (넓을수록 CPU 시간 많이 사용)  │
│  Y축 = 콜스택 깊이 (위로 갈수록 호출자)         │
│  색상 = 카테고리 (Java/커널/네이티브 등)         │
└─────────────────────────────────────────────────┘
```

읽는 법:
1. **가장 넓은 블록** = CPU 시간을 가장 많이 소비하는 함수
2. **평평한 꼭대기(plateau)** = 실제 작업을 수행하는 리프 함수
3. 아래에서 위로 읽으면 호출 경로 파악 가능

```bash
# async-profiler로 flame graph 생성
./asprof -d 30 -f flamegraph.html <PID>

# perf + FlameGraph (Linux)
perf record -g -p <PID> -- sleep 30
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > out.svg
```

#### APM (Application Performance Monitoring)

```
┌──────────────────────────────────────────────────┐
│              APM 아키텍처                         │
│                                                  │
│  App ──agent──→ Collector ──→ Storage ──→ UI     │
│   │                                     │        │
│   ├─ 트레이스 (분산 추적)                │        │
│   ├─ 메트릭 (응답시간, 에러율)           │        │
│   └─ 로그 (구조화된 로그)                │        │
│                                                  │
│  주요 도구:                                      │
│  • Datadog APM — 올인원, 비용 높음               │
│  • New Relic — 상세한 트랜잭션 추적              │
│  • Jaeger/Zipkin — 오픈소스 분산 추적            │
│  • Grafana + Tempo — 오픈소스 스택               │
└──────────────────────────────────────────────────┘
```

---

### 2.4 병목 분석: CPU / I/O / Memory Bound 판별

```
                    성능 문제 발생
                         │
                         ▼
              ┌─────────────────────┐
              │  시스템 메트릭 확인   │
              │  (top, vmstat, etc) │
              └─────────┬───────────┘
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
     CPU 사용률     I/O Wait      메모리 사용
      > 80%?        > 20%?       Swap 발생?
           │            │            │
           ▼            ▼            ▼
     ┌──────────┐ ┌──────────┐ ┌──────────────┐
     │CPU Bound │ │I/O Bound │ │Memory Bound  │
     ├──────────┤ ├──────────┤ ├──────────────┤
     │알고리즘  │ │DB 쿼리   │ │메모리 누수   │
     │비효율    │ │디스크 접근│ │과도한 캐싱   │
     │무한루프  │ │네트워크  │ │큰 객체 할당  │
     │과도한 GC │ │대기      │ │GC 오버헤드   │
     └──────────┘ └──────────┘ └──────────────┘
```

#### 판별 명령어

```bash
# 1단계: 전체 시스템 상태 확인
top -bn1 | head -20
# → %CPU, %MEM, load average 확인

# 2단계: CPU vs I/O 판별
vmstat 1 5
# us(user) + sy(system) 높으면 → CPU bound
# wa(I/O wait) 높으면 → I/O bound

# 3단계: 메모리 상태
free -h
# available이 낮고 swap 사용 중이면 → Memory bound

# 4단계: 프로세스별 상세
pidstat -u -d -r -p <PID> 1
# -u: CPU, -d: disk I/O, -r: memory
```

---

### 2.5 트러블슈팅 방법론

#### 로그 분석

```bash
# 에러 빈도 집계
grep -c "ERROR" app.log

# 시간대별 에러 분포
grep "ERROR" app.log | awk '{print $1}' | cut -d: -f1-2 | sort | uniq -c

# 슬로우 요청 추출 (응답시간 > 3초)
grep "response_time" access.log | awk -F'=' '$NF > 3000 {print}'

# 구조화 로그(JSON) 분석 with jq
cat app.log | jq 'select(.level=="ERROR") | {time, message, trace_id}'
```

#### 메트릭 기반 진단 — RED/USE 방법론

```
┌──────────────────────────────────────────────────┐
│  RED Method (서비스 관점)                         │
│  ├─ Rate:   초당 요청 수 (처리량)                │
│  ├─ Errors: 에러율 (실패 비율)                   │
│  └─ Duration: 응답 시간 (지연)                   │
│                                                  │
│  USE Method (리소스 관점)                         │
│  ├─ Utilization: 리소스 사용률                   │
│  ├─ Saturation: 대기 큐 길이                     │
│  └─ Errors: 리소스 에러 수                       │
└──────────────────────────────────────────────────┘
```

#### 재현 방법

1. **환경 격리**: 스테이징에서 프로덕션 트래픽 미러링
2. **트래픽 리플레이**: GoReplay, tcpreplay로 실제 트래픽 재현
3. **부하 테스트**: 점진적 부하 증가로 임계점 탐색
4. **카오스 엔지니어링**: 의도적 장애 주입 (Chaos Monkey, Litmus)

---

### 2.6 벤치마킹

#### 마이크로 벤치마크 vs 매크로 벤치마크

```
┌─────────────────┬────────────────────────────────┐
│ 마이크로         │ 매크로                          │
├─────────────────┼────────────────────────────────┤
│ 함수/메서드 단위 │ 전체 시스템/API 단위            │
│ ns~μs 측정      │ ms~s 측정                       │
│ JMH, BenchmarkDotNet │ k6, wrk, Gatling          │
│ JIT 워밍업 필요  │ 실제 환경과 유사                │
│ 격리된 성능 측정 │ E2E 성능 측정                   │
└─────────────────┴────────────────────────────────┘
```

#### JMH (Java Microbenchmark Harness)

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 1)
@Fork(1)
public class SortBenchmark {

    @Benchmark
    public void arraySort(Blackhole bh) {
        int[] arr = generateArray(10000);
        Arrays.sort(arr);
        bh.consume(arr);
    }

    @Benchmark
    public void parallelSort(Blackhole bh) {
        int[] arr = generateArray(10000);
        Arrays.parallelSort(arr);
        bh.consume(arr);
    }
}
```

#### k6 (HTTP 부하 테스트)

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },   // ramp up
    { duration: '3m', target: 50 },   // steady
    { duration: '1m', target: 200 },  // spike
    { duration: '1m', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% < 500ms
    http_req_failed: ['rate<0.01'],    // 에러율 < 1%
  },
};

export default function () {
  const res = http.get('http://api.example.com/users');
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}
```

```bash
# 실행
k6 run load-test.js

# wrk (간단한 HTTP 벤치마크)
wrk -t12 -c400 -d30s http://localhost:8080/api/users
```

---

### 2.7 GC 튜닝

#### GC 로그 활성화 및 분석

```bash
# Java 11+ GC 로그 활성화
java -Xlog:gc*:file=gc.log:time,uptime,level,tags \
     -XX:+UseG1GC \
     -Xms4g -Xmx4g \
     -jar app.jar
```

#### GC 로그 핵심 지표

```
┌──────────────────┬──────────────────────────────┐
│ 지표              │ 정상 범위                     │
├──────────────────┼──────────────────────────────┤
│ GC 빈도          │ Young GC: 수초 간격           │
│                  │ Full GC: 거의 없어야 함       │
│ GC Pause Time    │ < 200ms (G1GC 기준)          │
│ GC Overhead      │ < 5% (전체 시간 대비)         │
│ Heap After GC    │ 꾸준히 증가하면 메모리 누수    │
│ Promotion Rate   │ 급증 시 Old Gen 압박          │
└──────────────────┴──────────────────────────────┘
```

#### 주요 튜닝 파라미터

```bash
# G1GC 튜닝 예시
java \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=200 \       # 목표 pause time
  -XX:G1HeapRegionSize=16m \       # 리전 크기 (힙의 1/2048~1/1)
  -XX:InitiatingHeapOccupancyPercent=45 \  # Mixed GC 시작 임계값
  -XX:G1ReservePercent=10 \        # 예비 공간
  -Xms8g -Xmx8g \                 # 힙 크기 고정 (GC 오버헤드 감소)
  -jar app.jar

# ZGC (초저지연, Java 15+)
java -XX:+UseZGC -Xmx16g -jar app.jar
# → pause time < 1ms, 대용량 힙에 적합
```

#### GC 분석 도구

```bash
# GCViewer (오프라인 분석)
java -jar gcviewer.jar gc.log

# GCEasy (온라인) — https://gceasy.io 에 gc.log 업로드
# → 자동으로 문제점 진단 및 튜닝 권장사항 제공
```

---

### 2.8 DB 성능 최적화

#### 슬로우 쿼리 분석

```sql
-- MySQL: 슬로우 쿼리 로그 활성화
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- 1초 이상

-- 실행 계획 분석
EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id)
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.created_at > '2024-01-01'
GROUP BY u.name;
```

EXPLAIN 결과 핵심 확인 사항:
```
┌──────────────┬──────────────────────────────────┐
│ 항목          │ 주의 사항                         │
├──────────────┼──────────────────────────────────┤
│ type         │ ALL(풀스캔) → 인덱스 필요         │
│ rows         │ 예상 스캔 행 수 (클수록 느림)      │
│ Extra        │ Using filesort → 정렬 최적화 필요 │
│              │ Using temporary → 임시 테이블 사용 │
│ key          │ NULL이면 인덱스 미사용             │
└──────────────┴──────────────────────────────────┘
```

#### 커넥션 풀 튜닝

```yaml
# HikariCP 설정 예시 (Spring Boot)
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # 동시 커넥션 수
      minimum-idle: 5              # 최소 유휴 커넥션
      connection-timeout: 3000     # 커넥션 획득 대기 (ms)
      idle-timeout: 600000         # 유휴 커넥션 유지 시간
      max-lifetime: 1800000        # 커넥션 최대 수명
      leak-detection-threshold: 60000  # 누수 감지 임계값
```

커넥션 풀 크기 공식 (PostgreSQL 권장):
```
pool_size = (core_count * 2) + effective_spindle_count

예: 4코어 서버, SSD 1개
   → pool_size = (4 * 2) + 1 = 9
   → 실제로는 10~20 사이에서 부하 테스트로 결정
```

---

## 3. 실전 예시

### 예시 1: Flame Graph로 CPU 병목 찾기

```
시나리오: API 응답시간이 평균 800ms → 3.2s로 증가

1. flame graph 생성
   $ ./asprof -d 60 -f flame.html <PID>

2. 분석 결과:
   ┌──────────────────────────────────────────────┐
   │ ██████████████████████████████████████ main   │
   │ ████████████████████████████  handleRequest   │
   │ ████████████████████████  processOrder        │
   │ ██████████████████████  validateCoupon  ← 72% │
   │ ████████████████████  RegExp.match            │
   └──────────────────────────────────────────────┘

3. 원인: validateCoupon()에서 복잡한 정규식 백트래킹
   → ReDoS(Regular Expression DoS) 패턴 발견

4. 해결: 정규식을 단순화하고 입력 길이 제한 추가
   Before: /^(a+)+$/   ← 지수적 백트래킹
   After:  /^a+$/      ← O(n) 매칭
   결과: 3.2s → 0.5s ✅
```

### 예시 2: 스레드 덤프 분석으로 데드락 발견

```
시나리오: 서버가 간헐적으로 응답 불가 상태

1. 스레드 덤프 수집 (3회, 5초 간격)
   $ for i in 1 2 3; do jstack <PID> > dump_$i.txt; sleep 5; done

2. 분석: BLOCKED 상태 스레드 다수 발견

   "http-nio-8080-exec-15" BLOCKED
     waiting to lock <0x00000007b> (a com.example.OrderService)
     locked <0x00000007a> (a com.example.InventoryService)

   "http-nio-8080-exec-22" BLOCKED
     waiting to lock <0x00000007a> (a com.example.InventoryService)
     locked <0x00000007b> (a com.example.OrderService)

3. 원인: OrderService ↔ InventoryService 간 순환 락
4. 해결: 락 획득 순서 통일 (항상 Inventory → Order 순)
```

### 예시 3: 실제 병목 해결 — N+1 쿼리 문제

```
시나리오: 주문 목록 API가 데이터 증가와 함께 급격히 느려짐

1. APM 트레이스 확인:
   GET /api/orders (2.8s)
   ├─ SELECT * FROM orders LIMIT 100          (5ms)
   ├─ SELECT * FROM users WHERE id = 1        (3ms)  ×100
   ├─ SELECT * FROM products WHERE id = ...   (3ms)  ×100
   └─ 총 DB 쿼리: 201개

2. 원인: ORM의 Lazy Loading으로 N+1 쿼리 발생

3. 해결:
   Before (N+1):
     orders = Order.findAll(limit: 100)
     orders.each { |o| o.user.name }  // 100번 추가 쿼리

   After (Eager Loading + JOIN):
     SELECT o.*, u.name, p.name
     FROM orders o
     JOIN users u ON o.user_id = u.id
     JOIN products p ON o.product_id = p.id
     LIMIT 100;

   결과: 201 쿼리 → 1 쿼리, 2.8s → 45ms ✅
```

---

## 4. CS 활용

### 4.1 장애 대응 프로세스

```
┌─────────────────────────────────────────────────────┐
│              장애 대응 5단계                          │
│                                                     │
│  1. 감지 (Detect)                                   │
│     └─ 알림 수신 (PagerDuty, Slack)                 │
│     └─ 영향 범위 파악                                │
│                                                     │
│  2. 대응 (Respond)                                  │
│     └─ 온콜 엔지니어 투입                            │
│     └─ 전쟁방(War Room) 개설                        │
│     └─ 상태 페이지 업데이트                          │
│                                                     │
│  3. 완화 (Mitigate)                                 │
│     └─ 롤백 / 트래픽 전환 / 스케일업                │
│     └─ 근본 원인 해결보다 서비스 복구 우선           │
│                                                     │
│  4. 해결 (Resolve)                                  │
│     └─ 근본 원인 분석 및 수정                        │
│     └─ 배포 및 검증                                  │
│                                                     │
│  5. 회고 (Postmortem)                               │
│     └─ 타임라인 정리                                 │
│     └─ 근본 원인 문서화                              │
│     └─ 재발 방지 액션 아이템 도출                    │
│     └─ 비난 없는 문화 (Blameless)                   │
└─────────────────────────────────────────────────────┘
```

### 4.2 성능 테스트 자동화

```yaml
# CI/CD 파이프라인에 성능 테스트 통합 (GitHub Actions 예시)
name: Performance Test
on:
  pull_request:
    branches: [main]

jobs:
  perf-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Start application
        run: docker-compose up -d
      - name: Run k6 load test
        uses: grafana/k6-action@v0.3.1
        with:
          filename: tests/load-test.js
      - name: Check results
        run: |
          # p95 응답시간이 임계값 초과 시 PR 실패
          if [ $(cat results.json | jq '.p95') -gt 500 ]; then
            echo "Performance regression detected!"
            exit 1
          fi
```

### 4.3 용량 계획 (Capacity Planning)

```
현재 상태 분석:
  • 일일 요청: 1,000만
  • 피크 RPS: 500
  • 평균 응답시간: 120ms
  • CPU 사용률 피크: 65%

성장 예측 (6개월 후):
  • 예상 일일 요청: 3,000만 (3배)
  • 예상 피크 RPS: 1,500

필요 리소스 계산:
  현재: 4대 서버 × 65% = 피크 시 여유 35%
  6개월 후: 1,500 / 500 × 4 = 12대 필요
  안전 마진(30%): 12 × 1.3 ≈ 16대

  → Auto Scaling 설정: min=8, max=20, target CPU=60%
```

---

## 5. 면접 질문 & 답변

### Q1. 프로덕션에서 API 응답시간이 갑자기 느려졌습니다. 어떻게 원인을 찾겠습니까?

**A:**

단계적으로 범위를 좁혀갑니다.

1. **영향 범위 확인**: 특정 API만인지, 전체인지 파악 (APM 대시보드)
2. **시스템 리소스 확인**: CPU/메모리/디스크/네트워크 중 어디가 포화인지 (`top`, `vmstat`, `iostat`)
3. **변경 이력 확인**: 최근 배포, 설정 변경, 트래픽 변화 확인
4. **의존성 확인**: DB 응답시간, 외부 API 응답시간, 캐시 히트율 확인
5. **상세 분석**:
   - CPU bound → 프로파일링 (flame graph)
   - I/O bound → 슬로우 쿼리 로그, 커넥션 풀 상태
   - Memory bound → 힙 덤프, GC 로그
6. **재현 및 검증**: 스테이징에서 재현 후 수정 사항 검증

핵심은 **추측이 아닌 데이터 기반**으로 판단하고, **가장 가능성 높은 원인부터** 확인하는 것입니다.

---

### Q2. 메모리 누수를 어떻게 탐지하고 해결하겠습니까?

**A:**

**탐지 방법:**
- GC 로그에서 Full GC 후에도 힙 사용량이 계속 증가하는 패턴 확인
- APM에서 힙 메모리 그래프가 톱니 모양이 아닌 우상향 추세
- OOM 발생 시 자동 힙 덤프 설정 (`-XX:+HeapDumpOnOutOfMemoryError`)

**분석 방법:**
1. 힙 덤프를 Eclipse MAT로 분석
2. Dominator Tree에서 비정상적으로 큰 객체 확인
3. Leak Suspects 리포트로 GC Root까지의 참조 체인 추적

**흔한 원인과 해결:**
- **컬렉션에 계속 추가만 하고 제거 안 함** → WeakReference 사용 또는 크기 제한
- **이벤트 리스너 해제 안 함** → close/dispose 패턴 적용
- **캐시 크기 제한 없음** → LRU 캐시 + TTL 설정
- **ThreadLocal 정리 안 함** → try-finally에서 remove() 호출

---

### Q3. CPU bound와 I/O bound 작업의 최적화 전략 차이를 설명해주세요.

**A:**

```
┌──────────────┬─────────────────────┬─────────────────────┐
│              │ CPU Bound           │ I/O Bound           │
├──────────────┼─────────────────────┼─────────────────────┤
│ 특징         │ 연산이 병목          │ 대기 시간이 병목     │
│ CPU 사용률   │ 높음 (>80%)         │ 낮음                │
│ I/O Wait     │ 낮음                │ 높음 (>20%)         │
├──────────────┼─────────────────────┼─────────────────────┤
│ 스레드 전략  │ 코어 수 = 스레드 수  │ 스레드 수 >> 코어 수 │
│ 최적화       │ 알고리즘 개선        │ 비동기 I/O          │
│              │ 병렬 처리           │ 배치 처리            │
│              │ 캐싱               │ 커넥션 풀            │
│              │ SIMD/벡터화         │ 캐싱                │
│ 스케일링     │ Scale Up (더 빠른CPU)│ Scale Out (더 많은 노드)│
│ 비동기 효과  │ 제한적              │ 매우 효과적          │
└──────────────┴─────────────────────┴─────────────────────┘
```

CPU bound는 실제 연산을 줄이는 것이 핵심이고, I/O bound는 대기 시간 동안 다른 작업을 처리하는 것이 핵심입니다. 실무에서는 대부분의 웹 서비스가 I/O bound이므로 비동기 처리와 캐싱이 가장 효과적인 최적화 전략입니다.

---

## 6. 핵심 질문 답변: 체계적 병목 분석 5단계 프레임워크

> **"병목 지점을 찾는 체계적인 접근법은?"**

### 5단계 프레임워크: MIDAS

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   M ─ Measure (측정)        현재 상태를 수치로 파악      │
│   I ─ Identify (식별)       병목 유형 판별               │
│   D ─ Drill-down (심층분석)  근본 원인까지 파고들기       │
│   A ─ Act (조치)            최적화 적용                  │
│   S ─ Sustain (유지)        모니터링 및 회귀 방지         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### 1단계: Measure (측정) — 베이스라인 확립

현재 성능을 객관적 수치로 파악한다. 감이 아닌 데이터로 시작.

- **무엇을 측정하나?**
  - 응답시간 (p50, p95, p99)
  - 처리량 (RPS)
  - 에러율
  - 리소스 사용률 (CPU, Memory, Disk, Network)
- **어떻게 측정하나?**
  - APM 대시보드 확인
  - `top`, `vmstat`, `iostat` 등 시스템 명령어
  - 애플리케이션 메트릭 (Prometheus + Grafana)
- **핵심**: "느리다"를 "p95 응답시간이 3초"로 정량화

#### 2단계: Identify (식별) — 병목 유형 판별

수집한 메트릭으로 병목이 어디인지 분류한다.

```
CPU 사용률 높음?     → CPU Bound    → 프로파일링으로 핫스팟 탐색
I/O Wait 높음?      → I/O Bound    → DB/네트워크/디스크 중 어디인지
메모리 부족/GC 과다? → Memory Bound → 힙 분석, GC 로그 확인
모두 정상?          → 외부 의존성   → 외부 API, DNS, CDN 확인
```

#### 3단계: Drill-down (심층 분석) — 근본 원인 도달

식별된 영역을 깊이 파고든다.

- **CPU Bound**: flame graph로 어떤 함수가 CPU를 소비하는지 확인
- **I/O Bound**: 슬로우 쿼리 로그, 커넥션 풀 대기 시간, 외부 API 응답시간
- **Memory Bound**: 힙 덤프 분석, 객체 할당 추적, GC 로그 패턴
- **동시성 문제**: 스레드 덤프에서 BLOCKED/WAITING 스레드 분석

#### 4단계: Act (조치) — 최적화 적용

근본 원인에 맞는 최적화를 적용한다.

| 원인 | 조치 |
|------|------|
| 비효율 알고리즘 | 알고리즘/자료구조 개선 |
| N+1 쿼리 | Eager Loading, JOIN 쿼리 |
| 인덱스 미사용 | 적절한 인덱스 추가 |
| 메모리 누수 | 참조 해제, 캐시 크기 제한 |
| GC 오버헤드 | GC 튜닝, 객체 할당 감소 |
| 동기화 병목 | 락 범위 축소, 비동기 전환 |
| 외부 API 지연 | 타임아웃 설정, 서킷 브레이커, 캐싱 |

#### 5단계: Sustain (유지) — 모니터링 및 회귀 방지

최적화 효과를 지속적으로 유지한다.

- **Before/After 비교**: 최적화 전후 메트릭 비교 문서화
- **알림 설정**: 성능 임계값 초과 시 자동 알림
- **CI/CD 성능 테스트**: PR마다 성능 회귀 자동 감지
- **정기 리뷰**: 월간 성능 리뷰로 추세 모니터링
- **용량 계획**: 성장에 따른 리소스 사전 확보

```
핵심 요약:
  추측 ✗ → 측정 ✓
  전체 최적화 ✗ → 핫스팟 집중 ✓
  한 번 수정 ✗ → 지속 모니터링 ✓
```

---

> **Day 69 완료** — 성능 최적화는 "감"이 아닌 "데이터"로 하는 것이다. 측정 → 분석 → 조치 → 검증 사이클을 반복하라.
