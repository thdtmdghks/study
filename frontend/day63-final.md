# Day 63 - 마무리: Lighthouse 실전 감사, 크로스 브라우저 대응, 면접 정리

> 63일 프론트엔드 커리큘럼 최종일 — 체크리스트 중심 실전 정리

---

## 1. Lighthouse 실전 감사

### Performance 체크리스트

- [ ] LCP(Largest Contentful Paint) ≤ 2.5s
- [ ] FID(First Input Delay) ≤ 100ms / INP ≤ 200ms
- [ ] CLS(Cumulative Layout Shift) ≤ 0.1
- [ ] 이미지: WebP/AVIF 포맷, `width`/`height` 명시, lazy loading
- [ ] JS 번들 코드 스플리팅 및 트리 셰이킹 적용
- [ ] 폰트: `font-display: swap`, preload 적용
- [ ] 서드파티 스크립트 `async`/`defer` 처리

### Accessibility 체크리스트

- [ ] 모든 `<img>`에 `alt` 속성
- [ ] 폼 요소에 `<label>` 연결
- [ ] 색상 대비 비율 4.5:1 이상
- [ ] 키보드 탐색 가능 (탭 순서, 포커스 표시)
- [ ] ARIA 속성 올바르게 사용 (`role`, `aria-label` 등)
- [ ] 시맨틱 HTML 태그 사용 (`<nav>`, `<main>`, `<article>`)

### Best Practices 체크리스트

- [ ] HTTPS 사용
- [ ] 콘솔 에러 없음
- [ ] 취약한 JS 라이브러리 없음 (`npm audit`)
- [ ] CSP(Content Security Policy) 헤더 설정
- [ ] `document.write()` 미사용

### SEO 체크리스트

- [ ] `<title>`, `<meta name="description">` 존재
- [ ] `<meta name="viewport">` 설정
- [ ] 유효한 `robots.txt`, `sitemap.xml`
- [ ] 정규 URL(`<link rel="canonical">`)
- [ ] 구조화된 데이터(JSON-LD) 적용

### 흔한 감점 항목과 해결법

| 감점 항목 | 해결법 |
|---|---|
| 렌더 블로킹 리소스 | CSS/JS `async`, `defer`, 인라인 크리티컬 CSS |
| 미사용 JS/CSS | 코드 스플리팅, PurgeCSS |
| 이미지 크기 미최적화 | 반응형 이미지(`srcset`), 차세대 포맷 |
| 텍스트 압축 미적용 | gzip/Brotli 서버 설정 |
| CLS 발생 | 이미지/광고 영역 사전 크기 확보 |

### CI에서 Lighthouse 자동화

```yaml
# GitHub Actions 예시
- name: Lighthouse CI
  uses: treosh/lighthouse-ci-action@v11
  with:
    urls: |
      https://example.com/
    budgetPath: ./budget.json
    uploadArtifacts: true
```

- `budget.json`으로 성능 기준 설정 → 기준 미달 시 CI 실패 처리
- PR마다 자동 실행하여 성능 회귀 방지

---

## 2. 크로스 브라우저 대응

### 브라우저 호환성 확인

- [ ] [Can I Use](https://caniuse.com)에서 사용 API/CSS 속성 지원 범위 확인
- [ ] `package.json`에 `browserslist` 설정
  ```json
  "browserslist": ["> 0.5%", "last 2 versions", "not dead"]
  ```
- [ ] `npx browserslist`로 타겟 브라우저 목록 확인

### 폴리필 / 트랜스파일

- [ ] Babel `@babel/preset-env` + `targets` 설정으로 필요한 변환만 적용
- [ ] `core-js`로 런타임 폴리필 (`useBuiltIns: 'usage'`)
- [ ] 최신 문법(Optional Chaining, Nullish Coalescing 등) 변환 확인

### CSS 프리픽스

- [ ] PostCSS + Autoprefixer 설정
  ```js
  // postcss.config.js
  module.exports = { plugins: [require('autoprefixer')] }
  ```
- [ ] `browserslist` 기반 자동 프리픽스 추가

### 테스트 전략

- [ ] Playwright 다중 브라우저 테스트 (Chromium, Firefox, WebKit)
  ```js
  // playwright.config.ts
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
  ]
  ```
- [ ] BrowserStack / Sauce Labs로 실제 디바이스 테스트
- [ ] 주요 브라우저: Chrome, Safari, Firefox, Edge (모바일 포함)

---

## 3. 프론트엔드 면접 정리

### 카테고리별 핵심 질문

**HTML/CSS**
- 시맨틱 태그의 중요성과 예시
- Box Model, BFC(Block Formatting Context)
- Flexbox vs Grid 차이와 사용 시점
- 반응형 디자인 구현 방법 (미디어 쿼리, clamp, 컨테이너 쿼리)

**JavaScript**
- 클로저, 스코프 체인, 호이스팅
- 이벤트 루프, 마이크로태스크 vs 매크로태스크
- `this` 바인딩 규칙 (call, apply, bind, 화살표 함수)
- 프로토타입 체인과 상속
- Promise, async/await 에러 처리

**TypeScript**
- `type` vs `interface` 차이
- 제네릭 활용 패턴
- 유틸리티 타입 (`Partial`, `Pick`, `Omit`, `Record`)
- 타입 가드와 타입 좁히기

**React**
- Virtual DOM 동작 원리와 재조정(Reconciliation)
- `useState` vs `useReducer` 선택 기준
- `useEffect` 클린업과 의존성 배열
- `useMemo`, `useCallback`, `React.memo` 최적화 전략
- 상태 관리 라이브러리 비교 (Context, Zustand, Redux 등)

**성능**
- Core Web Vitals (LCP, FID/INP, CLS) 설명과 개선법
- 코드 스플리팅, 레이지 로딩
- 디바운스 vs 쓰로틀
- 가상화(Virtualization) 기법

**보안**
- XSS 방어 (입력 이스케이프, CSP)
- CSRF 방어 (토큰, SameSite 쿠키)
- CORS 동작 원리
- HTTPS, 쿠키 보안 속성 (`HttpOnly`, `Secure`, `SameSite`)

### 코딩 테스트 대비 팁

- [ ] 자료구조: 배열, 해시맵, 스택/큐, 트리 기본 구현
- [ ] 알고리즘: 정렬, 이진 탐색, DFS/BFS, 투 포인터
- [ ] DOM 조작 문제: 디바운스/쓰로틀 직접 구현, 이벤트 위임
- [ ] 비동기 문제: Promise.all 구현, 순차 실행, 재시도 로직
- [ ] 매일 1~2문제 꾸준히 풀기 (LeetCode, 프로그래머스)

### 포트폴리오 준비 가이드

- [ ] 프로젝트 2~3개 (개인 + 팀 프로젝트 혼합)
- [ ] README에 기술 스택, 아키텍처 다이어그램, 핵심 기능 설명
- [ ] 배포된 라이브 데모 링크 필수
- [ ] 성능 최적화 전/후 비교 수치 포함
- [ ] Git 커밋 히스토리 정리 (의미 있는 커밋 메시지)
- [ ] 기술 블로그 운영 (트러블슈팅, 학습 기록)

---

## 4. 63일 커리큘럼 전체 요약 및 다음 단계

### 커리큘럼 전체 요약

| 구간 | 주제 |
|---|---|
| Day 1~6 | HTML/CSS 기초 (시맨틱, 접근성, Box Model, Flexbox/Grid, 반응형, 애니메이션) |
| Day 7~10 | JavaScript 핵심 (실행 컨텍스트, this, 이벤트 루프, Promise) |
| Day 12~13 | ES6+, 모듈 시스템 |
| Day 14~16 | TypeScript |
| Day 17~21 | DOM, 브라우저 렌더링, JS 엔진, 메모리 |
| Day 23~28 | 스토리지, React 기초, CSS 도구 |
| Day 29~34 | React 심화 (Fiber, 패턴, 최적화, Suspense, React 19) |
| Day 36~42 | 데이터 페칭, 상태 관리, 라우팅, Next.js |
| Day 43~48 | 성능 최적화 (CWV, 코드 스플리팅, 이미지, Worker, SW) |
| Day 49~56 | 빌드 도구, 디자인 시스템, 테스팅, CI/CD |
| Day 58~61 | 설계, 보안, i18n |
| Day 63 | 최종 정리 |

### 다음 단계 학습 가이드

- [ ] **심화 React**: React Server Components, Suspense 패턴 심화
- [ ] **메타 프레임워크**: Next.js App Router 실전 프로젝트
- [ ] **상태 관리 심화**: 서버 상태(TanStack Query) + 클라이언트 상태 분리 패턴
- [ ] **모노레포**: Turborepo / Nx로 대규모 프로젝트 관리
- [ ] **마이크로 프론트엔드**: Module Federation 실습
- [ ] **WebAssembly**: 성능 크리티컬 영역 활용
- [ ] **오픈소스 기여**: 관심 라이브러리 이슈/PR 참여
- [ ] **실전 프로젝트**: 기획 → 설계 → 개발 → 배포 → 운영 전 과정 경험

---

> 🎉 63일간의 프론트엔드 학습을 완주했습니다. 꾸준한 복습과 실전 프로젝트 적용이 핵심입니다.
