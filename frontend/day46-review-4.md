# Day 46: 복습 — Day 36~45

---

## 1줄 요약

| Day | 주제 | 1줄 요약 |
|-----|------|---------|
| 36 | 상태 관리 심화 | Redux는 단방향 플럭스 패턴, Zustand는 구독 기반 경량 스토어, 서버 상태는 React Query로 분리한다. |
| 37 | React 심화 패턴 | Compound/Render Props/HOC 패턴으로 컴포넌트 재사용성을 높이고, 에러 바운더리로 선언적 에러 처리를 한다. |
| 38 | TypeScript 심화 | 제네릭·조건부 타입·매핑 타입으로 타입 수준 프로그래밍을 하고, 타입 가드로 런타임 안전성을 확보한다. |
| 39 | 테스팅 | 테스트 피라미드(단위→통합→E2E) 구조를 따르고, RTL은 사용자 관점, Cypress/Playwright는 실제 브라우저 테스트를 수행한다. |
| 40 | 번들러·빌드 | Webpack은 로더/플러그인 기반, Vite는 ESM 네이티브 dev + Rollup 프로덕션 빌드로 DX를 극대화한다. |
| 41 | 복습 Day 31~40 | 중간 복습 — 상태 관리, 패턴, TS, 테스팅, 번들러 개념 연결. |
| 42 | 성능 측정·Core Web Vitals | LCP·FID·CLS가 Core Web Vitals이며, Lighthouse/DevTools로 측정하고 병목을 진단한다. |
| 43 | 렌더링 최적화 | React.memo/useMemo/useCallback으로 불필요한 리렌더를 방지하고, 가상화로 대량 리스트를 처리한다. |
| 44 | 코드 스플리팅·트리 셰이킹 | lazy/Suspense로 라우트별 분할, 트리 셰이킹은 ESM의 정적 분석에 의존하며 사이드 이펙트 관리가 핵심이다. |
| 45 | 이미지·폰트 최적화 | srcset/sizes로 반응형 이미지를 제공하고, font-display/서브셋/프리로드로 폰트 로딩을 최적화한다. |

---

## 개념 연결 지도

```
[상태 관리 (D36)] ──→ [React 패턴 (D37)] ──→ [TypeScript (D38)]
       │                      │                       │
       │                      ▼                       ▼
       │              [테스팅 (D39)] ←── 타입 안전한 테스트
       │                      │
       ▼                      ▼
[렌더링 최적화 (D43)] ←── [번들러 (D40)]
       │                      │
       ▼                      ▼
[Core Web Vitals (D42)] ← [코드 스플리팅 (D44)]
       │                      │
       ▼                      ▼
[이미지·폰트 최적화 (D45)] ──→ 성능 종합
```

**핵심 연결:**
- **상태 관리 → 렌더링 최적화**: 전역 상태 구독 범위가 리렌더 범위를 결정 (Zustand selector, Redux useSelector).
- **번들러 → 코드 스플리팅**: Webpack/Vite의 청크 분할이 lazy/Suspense의 기반.
- **TypeScript → 테스팅**: 타입 시스템이 테스트 커버리지를 보완 (컴파일 타임 검증).
- **Core Web Vitals → 이미지/폰트**: LCP는 이미지 최적화, CLS는 폰트/이미지 레이아웃 시프트와 직결.
- **렌더링 최적화 → Core Web Vitals**: 불필요한 리렌더 방지가 INP(Interaction to Next Paint) 개선.

---

## 자가 점검

### 상태 관리 (Day 36)
- [ ] Redux의 3원칙(단일 스토어, 읽기 전용 상태, 순수 리듀서)을 설명할 수 있는가?
- [ ] 서버 상태와 클라이언트 상태의 차이를 설명할 수 있는가?
- [ ] React Query의 staleTime과 cacheTime 차이를 아는가?

### React 패턴 (Day 37)
- [ ] Compound Component 패턴을 Context로 구현할 수 있는가?
- [ ] HOC와 커스텀 훅의 차이와 각각의 적합한 사용처를 아는가?
- [ ] Error Boundary의 동작 원리와 한계를 설명할 수 있는가?

### TypeScript (Day 38)
- [ ] 제네릭 제약 조건(`extends`)을 활용할 수 있는가?
- [ ] 조건부 타입과 `infer` 키워드를 이해하는가?
- [ ] `Partial`, `Pick`, `Omit` 등 유틸리티 타입을 적절히 사용할 수 있는가?

### 테스팅 (Day 39)
- [ ] 테스트 피라미드의 각 계층 역할을 설명할 수 있는가?
- [ ] RTL에서 `getByRole` 우선 사용 이유를 아는가?
- [ ] 모킹의 장단점과 과도한 모킹의 위험을 이해하는가?

### 번들러 (Day 40)
- [ ] Webpack의 로더와 플러그인 차이를 설명할 수 있는가?
- [ ] Vite가 개발 서버에서 빠른 이유를 설명할 수 있는가?
- [ ] HMR의 동작 원리를 이해하는가?

### Core Web Vitals (Day 42)
- [ ] LCP, FID(INP), CLS 각각의 측정 대상과 기준값을 아는가?
- [ ] Lighthouse 점수 개선 전략을 3가지 이상 말할 수 있는가?

### 렌더링 최적화 (Day 43)
- [ ] React.memo의 얕은 비교 동작을 이해하는가?
- [ ] useMemo와 useCallback의 차이와 남용 시 문제를 아는가?
- [ ] 가상화(windowing)의 원리를 설명할 수 있는가?

### 코드 스플리팅 (Day 44)
- [ ] 동적 import()의 동작 원리를 설명할 수 있는가?
- [ ] 트리 셰이킹이 실패하는 경우를 아는가?
- [ ] sideEffects 필드의 역할을 이해하는가?

### 이미지·폰트 최적화 (Day 45)
- [ ] srcset의 `w` 서술자와 `x` 서술자 차이를 설명할 수 있는가?
- [ ] font-display 각 값의 동작을 구분할 수 있는가?
- [ ] 폰트 서브셋과 unicode-range의 관계를 아는가?

---

## 보충 학습

### 상태 관리 보충
- Zustand의 `persist` 미들웨어로 로컬 스토리지 연동 실습
- Jotai/Recoil 등 원자적 상태 관리 라이브러리 비교

### TypeScript 보충
- `satisfies` 연산자 (TS 4.9+) 활용법
- 템플릿 리터럴 타입으로 문자열 패턴 타입 만들기

### 성능 보충
- Chrome DevTools Performance 탭으로 실제 프로파일링 실습
- `React.Profiler`로 컴포넌트별 렌더 시간 측정
- Bundle Analyzer로 번들 구성 시각화

### 테스팅 보충
- MSW(Mock Service Worker)로 API 모킹 실습
- 시각적 회귀 테스트 (Chromatic, Percy)

---

## 미니 퀴즈 (10문제)

### Q1. Redux에서 상태를 변경하는 유일한 방법은?
<details>
<summary>정답</summary>
액션(Action)을 디스패치(dispatch)하는 것. 리듀서는 이전 상태와 액션을 받아 새 상태를 반환하는 순수 함수여야 한다.
</details>

### Q2. React Query의 `staleTime: Infinity`로 설정하면 어떤 동작이 달라지는가?
<details>
<summary>정답</summary>
데이터가 영원히 fresh 상태로 유지되어, 윈도우 포커스·컴포넌트 마운트 시 자동 리페치가 발생하지 않는다. 수동으로 `invalidateQueries`를 호출해야 갱신된다.
</details>

### Q3. Error Boundary가 잡지 못하는 에러 유형 2가지는?
<details>
<summary>정답</summary>
1) 이벤트 핸들러 내부 에러, 2) 비동기 코드(setTimeout, Promise) 에러. Error Boundary는 렌더링 과정, 생명주기 메서드, 생성자에서 발생하는 에러만 포착한다.
</details>

### Q4. 다음 TypeScript 코드의 결과 타입은?
```typescript
type Result = string extends any ? 'yes' : 'no';
```
<details>
<summary>정답</summary>
`'yes'`. `string`은 `any`를 extends하므로 조건이 참이다. 단, 유니온 분배는 naked 타입 파라미터에서만 발생하므로 여기서는 분배되지 않는다.
</details>

### Q5. Vite 개발 서버가 Webpack보다 빠른 핵심 이유는?
<details>
<summary>정답</summary>
Vite는 번들링 없이 브라우저의 네이티브 ESM을 활용하여 요청된 모듈만 변환(esbuild)하여 제공한다. Webpack은 전체 의존성 그래프를 번들링한 후 서빙하므로 초기 시작이 느리다.
</details>

### Q6. CLS(Cumulative Layout Shift)를 유발하는 대표적 원인 3가지는?
<details>
<summary>정답</summary>
1) 크기가 지정되지 않은 이미지/비디오, 2) 동적으로 삽입되는 콘텐츠(광고, 배너), 3) FOUT/FOIT를 유발하는 웹폰트 로딩. `width`/`height` 명시, `font-display` 설정, 콘텐츠 영역 사전 확보로 방지한다.
</details>

### Q7. `React.memo`로 감싼 컴포넌트가 여전히 리렌더되는 경우는?
<details>
<summary>정답</summary>
props로 매 렌더마다 새로 생성되는 객체/배열/함수를 전달할 때. 얕은 비교(===)에서 참조가 달라지므로 리렌더된다. `useMemo`/`useCallback`으로 참조를 안정화해야 한다.
</details>

### Q8. 트리 셰이킹이 동작하려면 반드시 필요한 모듈 시스템은?
<details>
<summary>정답</summary>
ES Modules (import/export). ESM의 정적 구조 덕분에 빌드 타임에 사용되지 않는 export를 분석·제거할 수 있다. CommonJS(require)는 동적이므로 트리 셰이킹이 불가능하다.
</details>

### Q9. `<img>` 태그의 `srcset`에서 `w` 서술자와 `x` 서술자를 동시에 사용할 수 있는가?
<details>
<summary>정답</summary>
사용할 수 없다. 하나의 `srcset` 속성에서 `w` 서술자와 `x` 서술자는 혼용 불가하다. `w`는 반응형 이미지(sizes와 함께), `x`는 고정 크기 이미지에 사용한다.
</details>

### Q10. `font-display: optional`과 `font-display: swap`의 핵심 차이는?
<details>
<summary>정답</summary>
`swap`은 폴백 폰트를 즉시 보여준 뒤 웹폰트 로드 완료 시 교체(FOUT 발생). `optional`은 100ms 내 로드되지 않으면 해당 페이지 뷰에서는 폴백을 유지하고, 다음 방문 시 캐시된 폰트를 사용한다. `optional`은 레이아웃 시프트를 완전히 방지한다.
</details>
