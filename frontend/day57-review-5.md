# Day 57: 복습 — Day 47~56 총정리

## 📌 1줄 요약

| Day | 주제 | 1줄 요약 |
|-----|------|----------|
| 47 | React 심화 — Hooks 원리 | Hooks는 호출 순서 기반 링크드 리스트로 관리되며, 조건부 호출이 금지되는 이유가 여기에 있다. |
| 48 | React 심화 — 상태 관리 | 전역 상태는 서버 상태(React Query)와 클라이언트 상태(Zustand 등)를 분리하는 것이 핵심이다. |
| 49 | React 심화 — 렌더링 최적화 | React는 상태 변경 시 서브트리를 재렌더링하며, memo/useMemo/useCallback으로 불필요한 렌더를 방지한다. |
| 50 | React 심화 — Concurrent Features | Concurrent Mode는 렌더링을 중단·재개 가능하게 하여 UI 응답성을 높인다. |
| 51 | Next.js — SSR/SSG/ISR | SSR은 요청마다, SSG는 빌드 시, ISR은 주기적으로 페이지를 생성하며 용도에 따라 선택한다. |
| 52 | Next.js — App Router & RSC | Server Component는 JS 번들 없이 서버에서 렌더링되어 클라이언트 번들 크기를 줄인다. |
| 53 | TypeScript 심화 — 타입 시스템 | 제네릭, 조건부 타입, infer를 활용하면 타입 수준에서 로직을 표현할 수 있다. |
| 54 | TypeScript 심화 — 실전 패턴 | Discriminated Union과 Branded Type으로 런타임 에러를 컴파일 타임에 잡는다. |
| 55 | 테스팅 — 단위/통합 테스트 | 테스트는 구현이 아닌 행동을 검증해야 하며, Testing Library는 이 철학을 따른다. |
| 56 | 테스팅 — E2E & 테스트 전략 | E2E는 사용자 시나리오를 검증하고, 테스트 피라미드에 따라 단위 > 통합 > E2E 비율을 유지한다. |

---

## 🗺️ 개념 연결 지도

```
[Day 47: Hooks 원리]
    │
    ├── useState/useEffect → 클로저 + Fiber 노드
    │
    ▼
[Day 48: 상태 관리]
    │
    ├── 서버 상태 (React Query) ←── [Day 51-52: Next.js SSR/RSC]
    │                                     │
    ├── 클라이언트 상태 (Zustand)          │
    │                                     ▼
    ▼                              Server Component에서
[Day 49: 렌더링 최적화]            직접 데이터 fetch
    │
    ├── memo, useMemo, useCallback
    ├── 가상 DOM diffing
    │
    ▼
[Day 50: Concurrent Features]
    │
    ├── useTransition, Suspense
    ├── 렌더링 우선순위 제어
    │
    ▼
[Day 51: SSR/SSG/ISR] ──────► [Day 52: App Router & RSC]
    │                              │
    ├── getServerSideProps          ├── 'use client' 경계
    ├── getStaticProps              ├── Server Actions
    │                              │
    ▼                              ▼
[Day 53: TypeScript 타입 시스템] ◄── 타입 안전한 API 응답 처리
    │
    ├── 제네릭, 조건부 타입, infer
    │
    ▼
[Day 54: TypeScript 실전 패턴]
    │
    ├── Discriminated Union ──► [Day 48: 상태 관리] 액션 타입 정의
    ├── Branded Type ──────────► API 응답 ID 타입 안전성
    │
    ▼
[Day 55: 단위/통합 테스트]
    │
    ├── Jest + Testing Library
    ├── 행동 기반 테스트
    │
    ▼
[Day 56: E2E & 테스트 전략]
    │
    ├── Playwright/Cypress
    ├── 테스트 피라미드
    └── CI/CD 통합
```

---

## ✅ 자가 점검 체크리스트

### Day 47: Hooks 원리
- [ ] Hooks가 호출 순서에 의존하는 이유를 Fiber 구조로 설명할 수 있는가?
- [ ] useEffect의 클린업 함수 실행 시점을 정확히 아는가?
- [ ] 커스텀 Hook을 만들어 로직을 재사용할 수 있는가?

### Day 48: 상태 관리
- [ ] 서버 상태와 클라이언트 상태의 차이를 설명할 수 있는가?
- [ ] React Query의 staleTime과 cacheTime 차이를 아는가?
- [ ] Zustand/Jotai 등 경량 상태 관리 라이브러리의 동작 원리를 이해하는가?

### Day 49: 렌더링 최적화
- [ ] React.memo의 얕은 비교 동작을 설명할 수 있는가?
- [ ] useMemo와 useCallback의 적절한 사용 시점을 판단할 수 있는가?
- [ ] React DevTools Profiler로 불필요한 렌더링을 찾을 수 있는가?

### Day 50: Concurrent Features
- [ ] useTransition과 useDeferredValue의 차이를 설명할 수 있는가?
- [ ] Suspense의 동작 원리(Promise throw)를 이해하는가?
- [ ] startTransition이 긴급/비긴급 업데이트를 분리하는 방식을 아는가?

### Day 51: SSR/SSG/ISR
- [ ] SSR, SSG, ISR 각각의 적합한 사용 사례를 제시할 수 있는가?
- [ ] hydration 과정과 hydration mismatch 원인을 설명할 수 있는가?
- [ ] ISR의 revalidate 동작 방식을 이해하는가?

### Day 52: App Router & RSC
- [ ] Server Component와 Client Component의 경계를 올바르게 설정할 수 있는가?
- [ ] 'use client' 지시어의 의미와 영향 범위를 아는가?
- [ ] Server Actions의 동작 방식을 설명할 수 있는가?

### Day 53: TypeScript 타입 시스템
- [ ] 제네릭 제약 조건(extends)을 활용할 수 있는가?
- [ ] 조건부 타입과 infer로 타입을 추출할 수 있는가?
- [ ] Mapped Type과 Template Literal Type을 사용할 수 있는가?

### Day 54: TypeScript 실전 패턴
- [ ] Discriminated Union으로 안전한 분기 처리를 구현할 수 있는가?
- [ ] Branded Type의 필요성과 구현 방법을 아는가?
- [ ] satisfies 연산자의 용도를 설명할 수 있는가?

### Day 55: 단위/통합 테스트
- [ ] Testing Library의 쿼리 우선순위를 아는가?
- [ ] 비동기 테스트에서 waitFor/findBy를 올바르게 사용할 수 있는가?
- [ ] MSW로 API를 모킹하여 통합 테스트를 작성할 수 있는가?

### Day 56: E2E & 테스트 전략
- [ ] Playwright의 기본 테스트를 작성할 수 있는가?
- [ ] 테스트 피라미드의 각 계층별 역할을 설명할 수 있는가?
- [ ] CI에서 테스트를 자동화하는 방법을 아는가?

---

## 📚 보충 학습 가이드

### 취약 영역별 보충 자료

**Hooks 원리가 부족하다면:**
- React 소스코드의 `ReactFiberHooks.js` 읽기
- "Under the Hood of React Hooks" 시리즈 정독
- 직접 미니 useState 구현해보기

**상태 관리 선택이 어렵다면:**
- 프로젝트 규모별 상태 관리 의사결정 트리 만들기
- React Query + Zustand 조합으로 Todo 앱 구현
- 각 라이브러리의 번들 사이즈와 러닝 커브 비교

**렌더링 최적화 판단이 어렵다면:**
- React DevTools Profiler 실습 (Highlight Updates 켜기)
- 의도적으로 느린 컴포넌트를 만들고 최적화 적용해보기
- "Before You memo()" (Dan Abramov) 글 읽기

**TypeScript 타입 조작이 어렵다면:**
- type-challenges 저장소에서 easy → medium 풀기
- 실제 라이브러리(Zod, tRPC)의 타입 정의 읽기

**테스트 작성이 어렵다면:**
- Kent C. Dodds의 Testing Trophy 글 읽기
- 기존 프로젝트에 테스트 커버리지 50% 달성 도전

---

## 🧪 미니 퀴즈 10문제

### Q1. Hooks 호출 규칙
다음 코드의 문제점은?

```jsx
function Component({ show }) {
  if (show) {
    const [value, setValue] = useState('');
  }
  useEffect(() => { /* ... */ }, []);
}
```

### Q2. 서버 상태 vs 클라이언트 상태
React Query의 `staleTime: Infinity`로 설정하면 어떤 동작이 달라지는가?

### Q3. 렌더링 최적화
`React.memo`로 감싼 컴포넌트가 여전히 리렌더링되는 경우 2가지를 설명하라.

### Q4. Concurrent Features
`useTransition`과 `useDeferredValue`의 핵심 차이는?

### Q5. SSR vs SSG
뉴스 사이트의 메인 페이지와 About 페이지에 각각 어떤 렌더링 전략이 적합한가?

### Q6. Server Component
다음 중 Server Component에서 사용할 수 없는 것은?
- (a) async/await
- (b) useState
- (c) 데이터베이스 직접 쿼리
- (d) 다른 Server Component import

### Q7. TypeScript 조건부 타입
다음 타입의 결과는?

```typescript
type ExtractReturn<T> = T extends (...args: any[]) => infer R ? R : never;
type Result = ExtractReturn<(x: number) => string>;
```

### Q8. Discriminated Union
다음 코드에서 TypeScript가 에러를 잡아주는 이유는?

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number };

function area(s: Shape) {
  if (s.kind === 'circle') {
    return s.side * s.side; // Error!
  }
}
```

### Q9. Testing Library 쿼리 우선순위
`getByTestId`보다 `getByRole`을 우선 사용해야 하는 이유는?

### Q10. E2E 테스트
테스트 피라미드에서 E2E 테스트를 가장 적게 유지해야 하는 이유 2가지는?

---

## ✅ 정답

### A1.
조건문 안에서 Hook을 호출하면 렌더링마다 Hook 호출 순서가 달라질 수 있다. React는 Hook을 호출 순서(인덱스)로 관리하므로, 순서가 바뀌면 상태가 꼬인다. Hook은 항상 컴포넌트 최상위에서 호출해야 한다.

### A2.
`staleTime: Infinity`로 설정하면 캐시된 데이터가 절대 stale(오래됨) 상태가 되지 않는다. 따라서 윈도우 포커스, 컴포넌트 마운트 시 자동 refetch가 발생하지 않는다. 수동으로 `invalidateQueries`를 호출해야만 새 데이터를 가져온다.

### A3.
1. props로 매 렌더마다 새로운 객체/배열/함수 참조가 전달되는 경우 (얕은 비교 실패)
2. 컴포넌트 내부에서 useContext를 사용하고, 해당 Context 값이 변경된 경우 (memo를 우회)

### A4.
- `useTransition`: 상태 업데이트를 트리거하는 쪽에서 사용. `startTransition`으로 감싼 setState를 비긴급으로 표시.
- `useDeferredValue`: 값을 소비하는 쪽에서 사용. 전달받은 값의 업데이트를 지연시켜 이전 값을 잠시 유지.

### A5.
- 메인 페이지: ISR (뉴스는 자주 업데이트되지만 실시간일 필요는 없으므로 `revalidate: 60` 등으로 주기적 갱신)
- About 페이지: SSG (거의 변경되지 않는 정적 콘텐츠이므로 빌드 시 생성)

### A6.
**(b) useState** — Server Component는 서버에서 실행되므로 클라이언트 상태(useState, useEffect 등)를 사용할 수 없다.

### A7.
`Result`는 `string`이다. `ExtractReturn`은 함수 타입의 반환 타입을 `infer R`로 추출한다. `(x: number) => string`의 반환 타입이 `string`이므로 결과는 `string`.

### A8.
`s.kind === 'circle'`로 좁혀진 블록 안에서 `s`의 타입은 `{ kind: 'circle'; radius: number }`이다. 이 타입에는 `side` 프로퍼티가 존재하지 않으므로 TypeScript가 컴파일 에러를 발생시킨다. 이것이 Discriminated Union의 타입 좁히기(narrowing) 효과다.

### A9.
`getByRole`은 접근성 트리를 기반으로 요소를 찾으므로, 실제 사용자(스크린 리더 포함)가 인식하는 방식과 동일하게 테스트한다. `getByTestId`는 구현 세부사항(data-testid 속성)에 의존하므로 접근성을 검증하지 못하고, 사용자 경험과 괴리가 생긴다.

### A10.
1. 실행 속도가 느려 피드백 루프가 길어진다 (브라우저 구동, 네트워크 요청 등).
2. 외부 의존성(API, DB, 브라우저)이 많아 flaky(불안정) 테스트가 발생하기 쉽다.
