# 📚 CS & Frontend 학습 커리큘럼

CS 기초(71일) + 프론트엔드(63일), 총 134일 학습 자료입니다.

각 파일은 **핵심 질문 → 상세 개념 → 코드 예시 → 실무 활용 → 면접 Q&A → 핵심 답변** 구조로 구성되어 있습니다.

---

## 📁 구조

```
cs-study/
├── cs/          ← CS 기초 71일 (40,000줄+)
│   ├── day01 ~ day71
│   └── 복습 6일 포함
├── frontend/    ← 프론트엔드 63일 (21,000줄+)
│   ├── day01 ~ day63
│   └── 복습 6일 포함
└── README.md
```

---

## 🖥️ CS 커리큘럼 (71일)

### 수학/이론 (Day 1~3)
| Day | 파일 | 토픽 |
|-----|------|------|
| 1 | [이산수학](cs/day01-discrete-math.md) | 집합, 논리, 증명 기법 |
| 2 | [확률/통계](cs/day02-probability-statistics.md) | 확률, 조합론, 기대값, A/B 테스트 |
| 3 | [오토마타](cs/day03-automata.md) | FSM, 정규식 이론, 촘스키 계층 |

### 컴퓨터 구조 (Day 4~7)
| Day | 파일 | 토픽 |
|-----|------|------|
| 4 | [CPU 아키텍처](cs/day04-cpu-architecture.md) | CPU 동작, 명령어 사이클, 파이프라이닝 |
| 5 | [캐시 메모리](cs/day05-cache-memory.md) | 캐시, 메모리 계층, 지역성 원리 |
| 6 | [멀티코어](cs/day06-multicore.md) | MESI 프로토콜, 메모리 배리어, False Sharing |
| 7 | [부동소수점](cs/day07-floating-point.md) | IEEE 754, 문자 인코딩, CISC vs RISC |

### 자료구조 (Day 8~14)
| Day | 파일 | 토픽 |
|-----|------|------|
| 8 | [Array vs Linked List](cs/day08-array-vs-linkedlist.md) | 캐시 지역성 연결 |
| 9 | [HashMap / Bloom Filter](cs/day09-hashmap-bloomfilter.md) | 해시 충돌, 리사이징, 확률적 자료구조 |
| 10 | [Stack / Queue / Deque](cs/day10-stack-queue-deque.md) | 동작 원리, 상각 분석 |
| 11 | [**복습 1**](cs/day11-review-1.md) | Day 1~10 |
| 12 | [Tree / BST / 균형 트리](cs/day12-tree-bst.md) | AVL, Red-Black Tree |
| 13 | [Heap / 우선순위 큐](cs/day13-heap-priority-queue.md) | heapify O(n) 증명 |
| 14 | [Graph / Trie / Union-Find](cs/day14-graph-trie-unionfind.md) | 경로 압축, 랭크 합치기 |

### 알고리즘 (Day 15~24)
| Day | 파일 | 토픽 |
|-----|------|------|
| 15 | [복잡도 분석](cs/day15-complexity-analysis.md) | Big-O, 상각 분석 |
| 16 | [정렬](cs/day16-sorting.md) | Quick, Merge, Counting, 안정성 |
| 17 | [탐색](cs/day17-search-dfs-bfs.md) | Binary Search, DFS, BFS |
| 18 | [동적 프로그래밍](cs/day18-dynamic-programming.md) | 메모이제이션 vs 타뷸레이션 |
| 19 | [그리디 / 백트래킹](cs/day19-greedy-backtracking.md) | 탐욕적 선택, 상태 공간 트리 |
| 20 | [최단 경로](cs/day20-graph-shortest-path.md) | 다익스트라, 벨만-포드, 플로이드-워셜 |
| 21 | [위상 정렬 / MST](cs/day21-topological-sort-mst.md) | Kruskal, Prim |
| 22 | [**복습 2**](cs/day22-review-2.md) | Day 12~21 |
| 23 | [문자열 알고리즘](cs/day23-string-algorithms.md) | KMP, Rabin-Karp |
| 24 | [슬라이딩 윈도우 / 투 포인터](cs/day24-sliding-window-twopointer.md) | 비트마스킹 |

### OS (Day 25~30)
| Day | 파일 | 토픽 |
|-----|------|------|
| 25 | [프로세스 vs 스레드](cs/day25-process-thread.md) | 컨텍스트 스위칭 |
| 26 | [동시성](cs/day26-concurrency.md) | 뮤텍스, 세마포어, 데드락 |
| 27 | [가상 메모리](cs/day27-virtual-memory.md) | 페이징, 파일 시스템 |
| 28 | [I/O 모델](cs/day28-io-model.md) | epoll/kqueue, 시스템 콜 |
| 29 | [스케줄링 / IPC](cs/day29-scheduling-ipc.md) | Round Robin, 공유 메모리 |
| 30 | [Linux 격리](cs/day30-linux-isolation.md) | namespace, cgroup |

### 네트워크 (Day 31~37)
| Day | 파일 | 토픽 |
|-----|------|------|
| 31 | [TCP / UDP](cs/day31-tcp-udp.md) | 3-way handshake |
| 32 | [HTTP / TLS](cs/day32-http-tls.md) | HTTP 캐싱, TLS 핸드셰이크 |
| 33 | [**복습 3**](cs/day33-review-3.md) | Day 23~32 |
| 34 | [TCP 혼잡제어 / 소켓](cs/day34-tcp-congestion-socket.md) | CUBIC, BBR |
| 35 | [REST / gRPC / GraphQL](cs/day35-rest-grpc-graphql.md) | Protobuf, Avro |
| 36 | [DNS / WebSocket / CDN](cs/day36-dns-websocket-cdn.md) | 로드밸런싱, 프록시 |
| 37 | [네트워크 보안](cs/day37-network-security.md) | 방화벽, NAT, VPN |

### DB (Day 38~45)
| Day | 파일 | 토픽 |
|-----|------|------|
| 38 | [정규화 / 인덱스](cs/day38-normalization-index.md) | B-Tree, B+Tree |
| 39 | [트랜잭션 / MVCC](cs/day39-transaction-acid-mvcc.md) | ACID, 격리 수준, 락 |
| 40 | [쿼리 최적화](cs/day40-query-optimization.md) | EXPLAIN, N+1, 커넥션 풀 |
| 41 | [스토리지 엔진 / WAL](cs/day41-storage-engine-wal.md) | InnoDB, LSM Tree |
| 42 | [NoSQL / 샤딩](cs/day42-nosql-replication-sharding.md) | 레플리케이션, Consistent Hashing |
| 43 | [Redis](cs/day43-redis.md) | 캐시 전략, 분산 락 |
| 44 | [**복습 4**](cs/day44-review-4.md) | Day 34~43 |
| 45 | [풀텍스트 검색](cs/day45-fulltext-search.md) | 역인덱스, Elasticsearch |

### 언어 / 컴파일러 (Day 46~48)
| Day | 파일 | 토픽 |
|-----|------|------|
| 46 | [컴파일 vs 인터프리터](cs/day46-compile-vs-interpret.md) | JIT, 정적/동적 타입 |
| 47 | [GC / 메모리](cs/day47-gc-memory.md) | Generational GC, Rust 소유권 |
| 48 | [동시성 모델](cs/day48-concurrency-models.md) | 코루틴, 액터, CSP |

### 시스템 설계 (Day 49~58)
| Day | 파일 | 토픽 |
|-----|------|------|
| 49 | [확장 / 캐싱](cs/day49-scaling-caching.md) | 로드밸런서, 캐시 전략 |
| 50 | [메시지 큐](cs/day50-message-queue.md) | Kafka, 이벤트 드리븐 |
| 51 | [CAP / Raft](cs/day51-cap-consensus.md) | 일관성 모델, 합의 알고리즘 |
| 52 | [분산 트랜잭션 / Saga](cs/day52-distributed-transaction-saga.md) | 보상 트랜잭션 |
| 53 | [CQRS / 이벤트 소싱](cs/day53-cqrs-event-sourcing.md) | 스키마 진화 |
| 54 | [API 설계](cs/day54-api-design.md) | 멱등성, Rate Limiter |
| 55 | [장애 대응](cs/day55-fault-tolerance.md) | Circuit Breaker, Retry |
| 56 | [**복습 5**](cs/day56-review-5.md) | Day 45~55 |
| 57 | [실전 설계 1](cs/day57-system-design-practice-1.md) | URL 단축기, 채팅 |
| 58 | [실전 설계 2](cs/day58-system-design-practice-2.md) | 뉴스피드, 알림 |

### 설계 원칙 (Day 59~62)
| Day | 파일 | 토픽 |
|-----|------|------|
| 59 | [SOLID](cs/day59-solid.md) | 예시 중심 |
| 60 | [디자인 패턴](cs/day60-design-patterns-functional.md) | 함수형 대안 비교 |
| 61 | [DDD / 클린 아키텍처](cs/day61-ddd-clean-architecture.md) | 헥사고날 |
| 62 | [리팩토링](cs/day62-refactoring.md) | 코드 스멜 |

### DevOps / 보안 / 실무 (Day 63~71)
| Day | 파일 | 토픽 |
|-----|------|------|
| 63 | [Docker / K8s / CI/CD](cs/day63-docker-k8s-cicd.md) | 배포 전략 |
| 64 | [서비스 메시 / 파이프라인](cs/day64-service-mesh-pipeline.md) | Istio, CDC |
| 65 | [모니터링](cs/day65-observability.md) | 로깅, 메트릭, 트레이싱 |
| 66 | [암호학](cs/day66-cryptography.md) | 대칭키/비대칭키, bcrypt |
| 67 | [인증 / 인가](cs/day67-auth.md) | OAuth, JWT, SSO |
| 68 | [OWASP / CORS](cs/day68-owasp-cors.md) | XSS, CSRF, CSP |
| 69 | [성능 / 트러블슈팅](cs/day69-performance-troubleshooting.md) | 프로파일링 |
| 70 | [**복습 6**](cs/day70-review-6.md) | Day 57~69 |
| 71 | [마무리](cs/day71-final.md) | Git, 코드 리뷰, 테스트, 행동 면접 |

---

## 🌐 프론트엔드 커리큘럼 (63일)

### HTML / CSS (Day 1~6)
| Day | 파일 | 토픽 |
|-----|------|------|
| 1 | [시맨틱 HTML](frontend/day01-semantic-html.md) | 문서 구조, 메타 태그, SEO |
| 2 | [폼 / 접근성](frontend/day02-forms-accessibility.md) | WAI-ARIA, 키보드 내비게이션 |
| 3 | [Box Model / Specificity](frontend/day03-box-model-specificity.md) | 캐스케이드 |
| 4 | [Flexbox / Grid](frontend/day04-flexbox-grid.md) | 레이아웃 알고리즘 |
| 5 | [반응형 디자인](frontend/day05-responsive-design.md) | Container Queries, 모바일 퍼스트 |
| 6 | [CSS 애니메이션](frontend/day06-css-animation.md) | transition, keyframe, transform |

### JavaScript (Day 7~13)
| Day | 파일 | 토픽 |
|-----|------|------|
| 7 | [실행 컨텍스트 / 클로저](frontend/day07-execution-context-closure.md) | 스코프 체인 |
| 8 | [this / 프로토타입](frontend/day08-this-prototype.md) | class 문법 |
| 9 | [이벤트 루프](frontend/day09-event-loop.md) | 마이크로/매크로 태스크 |
| 10 | [Promise / async-await](frontend/day10-promise-async.md) | 에러 핸들링 |
| 11 | [**복습 1**](frontend/day11-review-1.md) | Day 1~10 |
| 12 | [ES6+](frontend/day12-es6-plus.md) | 구조분해, 이터레이터, 제너레이터 |
| 13 | [모듈 시스템](frontend/day13-module-system.md) | ESM vs CJS |

### TypeScript (Day 14~16)
| Day | 파일 | 토픽 |
|-----|------|------|
| 14 | [TS 기초](frontend/day14-typescript-basics.md) | interface vs type, 유니온 |
| 15 | [TS 심화](frontend/day15-typescript-advanced.md) | 제네릭, 유틸리티 타입 |
| 16 | [타입 가드](frontend/day16-typescript-guards.md) | 판별 유니온, infer |

### DOM / 브라우저 (Day 17~23)
| Day | 파일 | 토픽 |
|-----|------|------|
| 17 | [DOM / 이벤트](frontend/day17-dom-events.md) | 이벤트 위임, 버블링 |
| 18 | [렌더링 파이프라인](frontend/day18-rendering-pipeline.md) | DOM → Paint → Composite |
| 19 | [리플로우 / GPU 가속](frontend/day19-reflow-repaint-gpu.md) | will-change |
| 20 | [JS 엔진 개요](frontend/day20-js-engine-overview.md) | V8, 싱글 스레드 |
| 21 | [메모리 / GC](frontend/day21-memory-gc.md) | 누수 패턴, WeakRef |
| 22 | [**복습 2**](frontend/day22-review-2.md) | Day 12~21 |
| 23 | [브라우저 스토리지](frontend/day23-browser-storage.md) | Cookie, IndexedDB |

### React 기초 (Day 24~28)
| Day | 파일 | 토픽 |
|-----|------|------|
| 24 | [React 기초](frontend/day24-react-basics.md) | JSX, Props, 단방향 흐름 |
| 25 | [useState / useEffect](frontend/day25-react-hooks-basic.md) | 생명주기 |
| 26 | [useRef / Custom Hooks](frontend/day26-react-hooks-advanced.md) | useReducer |
| 27 | [폼 처리](frontend/day27-react-forms.md) | 제어/비제어 컴포넌트 |
| 28 | [CSS 도구](frontend/day28-css-tools.md) | Modules, Tailwind, CSS-in-JS |

### React 심화 (Day 29~34)
| Day | 파일 | 토픽 |
|-----|------|------|
| 29 | [Fiber / 재조정](frontend/day29-fiber-reconciliation.md) | Virtual DOM diffing |
| 30 | [합성 패턴 / 접근성](frontend/day30-composition-a11y.md) | Headless UI |
| 31 | [Context / 리렌더링](frontend/day31-context-rerender.md) | 최적화 패턴 |
| 32 | [React.memo / useMemo](frontend/day32-react-memo.md) | useCallback |
| 33 | [Suspense / Error Boundary](frontend/day33-suspense-error.md) | Sentry |
| 34 | [React 19](frontend/day34-react19.md) | use, Actions, useOptimistic |
| 35 | [**복습 3**](frontend/day35-review-3.md) | Day 23~34 |

### 데이터 / 상태 / 라우팅 (Day 36~42)
| Day | 파일 | 토픽 |
|-----|------|------|
| 36 | [fetch 심화](frontend/day36-data-fetching.md) | AbortController, REST vs GraphQL |
| 37 | [상태 설계](frontend/day37-state-design.md) | 서버 상태 vs 클라이언트 상태 |
| 38 | [Zustand / Jotai](frontend/day38-state-management.md) | 외부 상태 관리 |
| 39 | [TanStack Query](frontend/day39-tanstack-query.md) | 캐시, 낙관적 업데이트 |
| 40 | [SPA 라우팅](frontend/day40-routing.md) | React Router, View Transitions |
| 41 | [Next.js 기초](frontend/day41-nextjs-basics.md) | SSR/SSG/ISR, 서버 컴포넌트 |
| 42 | [Next.js 심화](frontend/day42-nextjs-advanced.md) | Server Actions, 캐싱 |

### 성능 최적화 (Day 43~48)
| Day | 파일 | 토픽 |
|-----|------|------|
| 43 | [Core Web Vitals](frontend/day43-core-web-vitals.md) | LCP, INP, CLS |
| 44 | [코드 스플리팅](frontend/day44-code-splitting.md) | 트리 쉐이킹, 가상화 |
| 45 | [이미지 / 폰트](frontend/day45-image-font-optimization.md) | WebP, srcset, font-display |
| 46 | [**복습 4**](frontend/day46-review-4.md) | Day 36~45 |
| 47 | [Web Worker / V8 심화](frontend/day47-web-worker-perf.md) | 디바운스, rAF |
| 48 | [Service Worker](frontend/day48-service-worker.md) | 캐시 전략, WebSocket/SSE |

### 빌드 / 도구 (Day 49~52)
| Day | 파일 | 토픽 |
|-----|------|------|
| 49 | [Webpack](frontend/day49-webpack.md) | 로더, 플러그인, 번들링 |
| 50 | [Vite](frontend/day50-vite.md) | ESBuild, HMR |
| 51 | [패키지 / 모노레포](frontend/day51-package-monorepo.md) | pnpm, Turborepo, ESLint |
| 52 | [디자인 시스템](frontend/day52-design-system.md) | 디자인 토큰, 접근성 실전 |

### 테스팅 / CI/CD (Day 53~56)
| Day | 파일 | 토픽 |
|-----|------|------|
| 53 | [테스팅 전략](frontend/day53-testing-strategy.md) | 테스팅 트로피 |
| 54 | [단위 / 컴포넌트 테스트](frontend/day54-unit-component-test.md) | Vitest, RTL |
| 55 | [E2E / Storybook](frontend/day55-e2e-storybook.md) | Playwright |
| 56 | [CI/CD](frontend/day56-cicd.md) | GitHub Actions, Vercel |
| 57 | [**복습 5**](frontend/day57-review-5.md) | Day 47~56 |

### 설계 / 보안 / 마무리 (Day 58~63)
| Day | 파일 | 토픽 |
|-----|------|------|
| 58 | [프로젝트 구조](frontend/day58-project-architecture.md) | Feature-based |
| 59 | [XSS / CSRF / CSP](frontend/day59-xss-csrf.md) | 보안 |
| 60 | [CORS / 인증](frontend/day60-cors-auth.md) | JWT, OAuth, PKCE |
| 61 | [i18n / RTL](frontend/day61-i18n.md) | 국제화, Intl API |
| 62 | [**복습 6**](frontend/day62-review-6.md) | Day 58~61 |
| 63 | [마무리](frontend/day63-final.md) | Lighthouse, 크로스 브라우저, 면접 |

---

## 📖 사용법

**GitHub에서 바로 읽기** — 마크다운이 자동 렌더링됩니다.

**Obsidian (오프라인)** — 레포를 클론하고 Vault로 열면 됩니다.
```bash
git clone https://github.com/<계정>/cs-study.git
# Obsidian → Open folder as vault → cs-study 선택
```

**노션 임포트** — Import → Markdown → 폴더 선택

---

## 📊 통계

| 항목 | 수치 |
|------|------|
| CS | 71개 파일 / 40,000줄+ |
| 프론트엔드 | 63개 파일 / 21,000줄+ |
| 총 | 134개 파일 / 62,000줄+ |
| 면접 Q&A | 350개+ |
| 복습 퀴즈 | 120문제+ |
