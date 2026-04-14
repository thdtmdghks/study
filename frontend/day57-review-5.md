# Day 57: 복습 — Day 47~56 총정리

## 📌 1줄 요약

| Day | 주제 | 1줄 요약 |
|-----|------|----------|
| 47 | Web Worker, 디바운스/스로틀, rAF, V8 심화 | Web Worker로 메인 스레드 블로킹을 방지하고, 디바운스/스로틀/rAF로 고빈도 이벤트를 제어한다. |
| 48 | Service Worker, 캐시 전략, WebSocket/SSE | Service Worker는 오프라인 캐시와 푸시 알림을 가능하게 하고, WebSocket/SSE는 실시간 통신을 담당한다. |
| 49 | Webpack 핵심 개념 | Entry → Loader → Plugin → Output 파이프라인으로 모듈을 번들링하고, 코드 스플리팅으로 최적화한다. |
| 50 | Vite, HMR | Vite는 ESM 기반 dev 서버로 빠른 시작과 HMR을 제공하며, 프로덕션은 Rollup으로 번들링한다. |
| 51 | 패키지 관리, 모노레포, ESLint | npm/pnpm의 의존성 관리 방식을 이해하고, 모노레포와 ESLint로 코드 품질을 유지한다. |
| 52 | 디자인 시스템, 디자인 토큰, 접근성 실전 | 디자인 토큰으로 일관된 UI를 구축하고, 접근성(a11y)을 실전에서 적용한다. |
| 53 | 테스팅 전략, 테스팅 트로피 | 테스팅 트로피는 통합 테스트를 중심에 두며, 정적 분석 → 단위 → 통합 → E2E 순으로 구성된다. |
| 54 | Vitest, React Testing Library | Vitest는 Vite 기반 테스트 러너이고, RTL은 사용자 행동 중심으로 컴포넌트를 테스트한다. |
| 55 | Playwright, Storybook, E2E | Playwright로 크로스 브라우저 E2E 테스트를 수행하고, Storybook으로 컴포넌트를 독립 개발·문서화한다. |
| 56 | GitHub Actions, CI/CD | GitHub Actions로 린트·테스트·빌드·배포를 자동화하여 지속적 통합/배포 파이프라인을 구축한다. |

---

## 🗺️ 개념 연결 지도

```
[Day 47: Web Worker / 디바운스·스로틀 / rAF / V8]
    │
    ├── Web Worker ──► [Day 48: Service Worker] (Worker 확장)
    ├── rAF ──────────► 애니메이션 최적화 ──► [Day 50: HMR] (빠른 피드백)
    │
    ▼
[Day 48: Service Worker / 캐시 전략 / WebSocket·SSE]
    │
    ├── 캐시 전략 ──► [Day 49: Webpack] 빌드 산출물 캐싱
    ├── WebSocket/SSE ──► 실시간 데이터 ──► [Day 56: CI/CD] 배포 알림
    │
    ▼
[Day 49: Webpack 핵심 개념]
    │
    ├── Loader/Plugin 체계
    ├── 코드 스플리팅, 트리 셰이킹
    │
    ▼
[Day 50: Vite / HMR]
    │
    ├── ESM 기반 dev 서버 ◄── Webpack 대비 빠른 시작
    ├── HMR ──► [Day 54: Vitest] (Vite 기반 테스트)
    │
    ▼
[Day 51: 패키지 관리 / 모노레포 / ESLint]
    │
    ├── pnpm ──► [Day 52: 디자인 시스템] 패키지로 배포
    ├── ESLint ──► [Day 53: 테스팅 전략] 정적 분석 계층
    │
    ▼
[Day 52: 디자인 시스템 / 디자인 토큰 / 접근성]
    │
    ├── 디자인 토큰 ──► 일관된 UI
    ├── 접근성 ──► [Day 55: Storybook] a11y 애드온
    │
    ▼
[Day 53: 테스팅 전략 / 테스팅 트로피]
    │
    ├── 정적 분석 ◄── ESLint/TypeScript
    ├── 단위·통합 ──► [Day 54: Vitest + RTL]
    ├── E2E ────────► [Day 55: Playwright]
    │
    ▼
[Day 54: Vitest / React Testing Library]
    │
    ├── Vitest ◄── Vite 생태계
    ├── RTL ──► 행동 기반 테스트
    │
    ▼
[Day 55: Playwright / Storybook / E2E]
    │
    ├── Playwright ──► [Day 56: CI/CD] 자동화
    ├── Storybook ──► 컴포넌트 문서화 + 시각적 테스트
    │
    ▼
[Day 56: GitHub Actions / CI/CD]
    │
    └── lint → test → build → deploy 파이프라인
```

---

## ✅ 자가 점검 체크리스트

### Day 47: Web Worker, 디바운스/스로틀, rAF, V8 심화
- [ ] Web Worker와 메인 스레드 간 통신 방식(postMessage)을 설명할 수 있는가?
- [ ] 디바운스와 스로틀의 차이와 각각의 적합한 사용 사례를 아는가?
- [ ] requestAnimationFrame이 setTimeout보다 애니메이션에 적합한 이유를 설명할 수 있는가?
- [ ] V8의 히든 클래스, 인라인 캐싱 등 최적화 원리를 이해하는가?

### Day 48: Service Worker, 캐시 전략, WebSocket/SSE
- [ ] Service Worker의 생명주기(install → activate → fetch)를 설명할 수 있는가?
- [ ] Cache First, Network First, Stale-While-Revalidate 전략의 차이를 아는가?
- [ ] WebSocket과 SSE의 차이점과 각각의 적합한 사용 사례를 설명할 수 있는가?

### Day 49: Webpack 핵심 개념
- [ ] Entry, Output, Loader, Plugin의 역할을 각각 설명할 수 있는가?
- [ ] 코드 스플리팅과 트리 셰이킹의 원리를 이해하는가?
- [ ] Loader와 Plugin의 차이를 설명할 수 있는가?

### Day 50: Vite, HMR
- [ ] Vite가 Webpack보다 dev 서버 시작이 빠른 이유를 설명할 수 있는가?
- [ ] HMR의 동작 원리와 상태 보존 방식을 이해하는가?
- [ ] Vite의 프로덕션 빌드가 Rollup을 사용하는 이유를 아는가?

### Day 51: 패키지 관리, 모노레포, ESLint
- [ ] npm과 pnpm의 node_modules 구조 차이를 설명할 수 있는가?
- [ ] 모노레포의 장점과 도구(Turborepo, Nx 등)를 이해하는가?
- [ ] ESLint 설정 파일을 작성하고 커스텀 규칙을 적용할 수 있는가?

### Day 52: 디자인 시스템, 디자인 토큰, 접근성 실전
- [ ] 디자인 토큰의 개념과 계층 구조(global → semantic → component)를 설명할 수 있는가?
- [ ] WCAG 기준의 색상 대비, 키보드 내비게이션을 실전에서 적용할 수 있는가?
- [ ] 디자인 시스템의 구성 요소(토큰, 컴포넌트, 문서)를 이해하는가?

### Day 53: 테스팅 전략, 테스팅 트로피
- [ ] 테스팅 트로피와 테스팅 피라미드의 차이를 설명할 수 있는가?
- [ ] 각 테스트 계층(정적 분석, 단위, 통합, E2E)의 역할과 비용을 아는가?
- [ ] 테스트 커버리지와 테스트 신뢰도의 관계를 이해하는가?

### Day 54: Vitest, React Testing Library
- [ ] Vitest의 주요 API(describe, it, expect)를 사용할 수 있는가?
- [ ] RTL의 쿼리 우선순위(getByRole > getByText > getByTestId)를 아는가?
- [ ] userEvent로 사용자 인터랙션을 시뮬레이션할 수 있는가?

### Day 55: Playwright, Storybook, E2E
- [ ] Playwright로 기본 E2E 테스트를 작성할 수 있는가?
- [ ] Storybook의 Story 작성법과 활용 방법을 아는가?
- [ ] 시각적 회귀 테스트의 개념을 이해하는가?

### Day 56: GitHub Actions, CI/CD
- [ ] GitHub Actions 워크플로우 YAML을 작성할 수 있는가?
- [ ] CI와 CD의 차이를 설명할 수 있는가?
- [ ] 캐싱, 병렬 실행 등 CI 최적화 기법을 아는가?

---

## 📚 보충 학습 가이드

### 취약 영역별 보충 자료

**Web Worker / 비동기 최적화가 부족하다면:**
- Web Worker로 이미지 처리 또는 대용량 데이터 정렬 구현해보기
- 디바운스/스로틀을 직접 구현하고 검색 입력에 적용
- rAF 기반 스크롤 애니메이션 만들어보기

**Service Worker / 캐시 전략이 어렵다면:**
- Workbox 라이브러리로 캐시 전략 실습
- PWA 튜토리얼을 따라 오프라인 지원 앱 만들기

**번들러(Webpack/Vite)가 어렵다면:**
- Webpack 설정을 처음부터 직접 작성해보기 (CRA 없이)
- Vite 플러그인 하나를 직접 만들어보기
- 번들 분석 도구(webpack-bundle-analyzer, rollup-plugin-visualizer)로 번들 크기 분석

**테스팅이 어렵다면:**
- Kent C. Dodds의 Testing Trophy 글 정독
- 기존 프로젝트에 Vitest + RTL로 테스트 추가해보기
- Playwright로 로그인 → 대시보드 시나리오 E2E 테스트 작성

**CI/CD가 어렵다면:**
- 개인 프로젝트에 GitHub Actions로 lint → test → deploy 파이프라인 구축
- GitHub Actions 마켓플레이스에서 유용한 액션 탐색

---

## 🧪 미니 퀴즈 10문제

### Q1. Web Worker
Web Worker에서 DOM에 직접 접근할 수 없는 이유는?

### Q2. 디바운스 vs 스로틀
검색 입력 자동완성에는 디바운스와 스로틀 중 어느 것이 적합하고, 그 이유는?

### Q3. Service Worker 캐시 전략
Stale-While-Revalidate 전략의 동작 방식을 설명하라.

### Q4. Webpack vs Vite
Vite의 dev 서버가 Webpack보다 빠른 핵심 이유는?

### Q5. HMR
HMR(Hot Module Replacement)이 전체 페이지 리로드보다 유리한 점 2가지는?

### Q6. pnpm
pnpm이 npm보다 디스크 공간을 절약하는 원리는?

### Q7. 테스팅 트로피
테스팅 트로피에서 통합 테스트를 가장 큰 비중으로 두는 이유는?

### Q8. React Testing Library
다음 중 RTL의 쿼리 우선순위가 가장 높은 것은?
- (a) getByTestId
- (b) getByText
- (c) getByRole
- (d) getByPlaceholderText

### Q9. Playwright
Playwright가 Cypress 대비 갖는 주요 장점 2가지는?

### Q10. GitHub Actions
GitHub Actions에서 `actions/cache`를 사용하는 이유는?

---

## ✅ 정답

### A1.
Web Worker는 메인 스레드와 별도의 스레드에서 실행되며, DOM은 스레드 안전하지 않아 메인 스레드에서만 접근 가능하다. Worker는 postMessage를 통해 메인 스레드와 데이터를 주고받는 방식으로 통신한다.

### A2.
디바운스가 적합하다. 사용자가 타이핑을 멈춘 후 일정 시간이 지나면 API를 호출하므로, 타이핑 중 불필요한 요청을 방지한다. 스로틀은 일정 간격으로 실행하므로 타이핑 중에도 요청이 발생하여 비효율적이다.

### A3.
캐시된 응답을 즉시 반환(Stale)하면서, 동시에 백그라운드에서 네트워크 요청을 보내 캐시를 갱신(Revalidate)한다. 사용자는 빠른 응답을 받고, 다음 요청부터 최신 데이터를 사용하게 된다.

### A4.
Vite는 개발 시 번들링하지 않고 브라우저의 네이티브 ESM을 활용하여 요청된 모듈만 변환·제공한다. Webpack은 전체 의존성 그래프를 번들링한 후 서빙하므로 프로젝트가 클수록 시작이 느려진다.

### A5.
1. 애플리케이션 상태(폼 입력, 스크롤 위치 등)가 유지되어 개발 흐름이 끊기지 않는다.
2. 변경된 모듈만 교체하므로 전체 리로드보다 훨씬 빠르다.

### A6.
pnpm은 content-addressable store에 패키지를 한 번만 저장하고, 각 프로젝트의 node_modules에는 하드 링크(또는 심볼릭 링크)를 생성한다. 동일 패키지를 여러 프로젝트에서 사용해도 디스크에 한 벌만 존재한다.

### A7.
통합 테스트는 여러 모듈이 함께 동작하는 것을 검증하므로 비용 대비 신뢰도가 가장 높다. 단위 테스트는 개별 함수만 검증하여 통합 시 문제를 놓칠 수 있고, E2E는 느리고 불안정하다.

### A8.
**(c) getByRole** — 접근성 트리 기반으로 요소를 찾아 실제 사용자 경험에 가장 가깝다. 우선순위: getByRole > getByText > getByPlaceholderText > getByTestId.

### A9.
1. 크로스 브라우저 지원 — Chromium, Firefox, WebKit 모두 네이티브로 지원한다.
2. 멀티 탭/멀티 컨텍스트 — 여러 브라우저 컨텍스트를 동시에 제어할 수 있다.

### A10.
node_modules나 빌드 캐시를 워크플로우 실행 간에 재사용하여 의존성 설치 시간을 단축하고 CI 실행 속도를 높이기 위해서다.
