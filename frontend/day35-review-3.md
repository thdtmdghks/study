# Day 35: 복습 Day 23~34

---

## 1. 1줄 요약

| Day | 주제 | 1줄 요약 |
|-----|------|----------|
| 23 | 상태 관리 심화 | 전역 상태는 서버 상태(TanStack Query)와 클라이언트 상태(Zustand 등)를 분리하여 관리한다 |
| 24 | React 렌더링 최적화 | `React.memo`, `useMemo`, `useCallback`은 참조 동일성 기반으로 불필요한 리렌더링을 방지한다 |
| 25 | Virtual DOM과 재조정 | React는 Virtual DOM diffing으로 최소한의 실제 DOM 변경만 수행하며, key는 리스트 재조정의 핵심이다 |
| 26 | React Hooks 심화 | `useRef`는 렌더링 없이 값을 유지하고, Custom Hook으로 로직을 재사용 가능한 단위로 추출한다 |
| 27 | 컴포넌트 패턴 | Compound, Render Props, HOC 패턴으로 유연하고 재사용 가능한 컴포넌트를 설계한다 |
| 28 | TypeScript + React | 제네릭 컴포넌트, discriminated union, 타입 가드로 타입 안전한 React 코드를 작성한다 |
| 29 | 복습 Day 19~28 | 중간 복습 — 상태 관리부터 TypeScript 통합까지의 개념을 연결하고 점검한다 |
| 30 | 테스트 기초 | Jest + React Testing Library로 사용자 관점의 테스트를 작성하며, 구현이 아닌 행동을 테스트한다 |
| 31 | 테스트 심화 | MSW로 API를 모킹하고, 커스텀 훅 테스트와 통합 테스트로 실제 사용 시나리오를 검증한다 |
| 32 | 접근성(a11y) | 시맨틱 HTML, ARIA, 키보드 내비게이션, 색상 대비로 모든 사용자가 접근 가능한 UI를 만든다 |
| 33 | Suspense & Error Boundary | Suspense로 로딩을, Error Boundary로 렌더링 에러를 선언적으로 처리하고 Sentry로 모니터링한다 |
| 34 | React 19 | `use` hook, Actions, `useOptimistic`, `useFormStatus`로 비동기/폼 처리를 선언적으로 개선한다 |

---

## 2. 개념 연결 지도

```
상태 관리 (Day 23)
  ├── 서버 상태 → TanStack Query → Suspense 통합 (Day 33)
  ├── 클라이언트 상태 → Zustand/Jotai
  └── 폼 상태 → React 19 Actions (Day 34)
        ├── useOptimistic → 낙관적 업데이트
        ├── useFormStatus → 폼 pending 상태
        └── useActionState → 액션 결과 관리

렌더링 최적화 (Day 24)
  ├── memo/useMemo/useCallback → 참조 동일성
  ├── Virtual DOM & 재조정 (Day 25) → key의 역할
  └── Suspense (Day 33) → startTransition으로 깜빡임 방지

Hooks 심화 (Day 26)
  ├── useRef → DOM 접근, 값 유지
  ├── Custom Hook → 로직 재사용
  │     └── 테스트 (Day 31) → renderHook
  └── use hook (Day 34) → 조건부 호출 가능

컴포넌트 패턴 (Day 27)
  ├── Compound → Context 기반 암묵적 상태 공유
  ├── Render Props → 유연한 렌더링 위임
  └── TypeScript 통합 (Day 28) → 제네릭, discriminated union

테스트 (Day 30~31)
  ├── RTL → 사용자 행동 기반 테스트
  ├── MSW → API 모킹
  └── 접근성 테스트 (Day 32) → jest-axe

에러 처리 (Day 33)
  ├── Error Boundary → 렌더링 에러
  ├── try/catch → 이벤트 핸들러 에러
  ├── 전역 핸들러 → 비동기 에러
  └── Sentry → 통합 모니터링
```

---

## 3. 자가 점검

### 상태 관리 & 렌더링 (Day 23~25)

- [ ] 서버 상태와 클라이언트 상태를 분리해야 하는 이유를 설명할 수 있는가?
- [ ] `useMemo`와 `useCallback`의 차이를 정확히 아는가?
- [ ] Virtual DOM diffing에서 key가 왜 중요한지 설명할 수 있는가?
- [ ] 불필요한 리렌더링을 React DevTools로 확인할 수 있는가?

### Hooks & 패턴 (Day 26~28)

- [ ] `useRef`와 `useState`의 차이를 설명할 수 있는가?
- [ ] Custom Hook을 직접 만들어 본 경험이 있는가?
- [ ] Compound Component 패턴을 구현할 수 있는가?
- [ ] TypeScript에서 제네릭 컴포넌트를 작성할 수 있는가?

### 테스트 & 접근성 (Day 30~32)

- [ ] `getByRole`과 `getByTestId`의 우선순위를 아는가?
- [ ] MSW로 API 모킹 테스트를 작성할 수 있는가?
- [ ] ARIA 속성의 올바른 사용법을 아는가?
- [ ] 키보드만으로 폼을 완성할 수 있도록 구현할 수 있는가?

### Suspense & React 19 (Day 33~34)

- [ ] Error Boundary가 잡지 못하는 에러 유형을 아는가?
- [ ] Suspense와 Error Boundary를 함께 사용하는 패턴을 구현할 수 있는가?
- [ ] `use` hook이 기존 `useContext`와 다른 점을 설명할 수 있는가?
- [ ] `useFormStatus`가 반드시 자식 컴포넌트에서 호출되어야 하는 이유를 아는가?

---

## 4. 보충 학습

### 약한 영역별 추천 학습

| 약한 영역 | 보충 자료 | 실습 |
|-----------|-----------|------|
| 상태 관리 | TanStack Query 공식 문서 | Todo 앱에 서버 상태 분리 적용 |
| 렌더링 최적화 | React DevTools Profiler 사용법 | 기존 프로젝트에서 불필요한 리렌더링 찾아 최적화 |
| Virtual DOM | React 소스 코드의 reconciler | key를 잘못 사용한 예제 디버깅 |
| Custom Hook | Kent C. Dodds의 Epic React | useDebounce, useFetch 직접 구현 |
| 컴포넌트 패턴 | Headless UI 라이브러리 코드 분석 | Compound 패턴으로 Accordion 구현 |
| TypeScript | Matt Pocock의 Total TypeScript | 기존 JS 컴포넌트를 TS로 마이그레이션 |
| 테스트 | Testing Library 공식 가이드 | 기존 프로젝트에 테스트 커버리지 추가 |
| 접근성 | WebAIM 체크리스트 | axe DevTools로 기존 페이지 감사 |
| Error Boundary | Sentry 공식 React 가이드 | 에러 시나리오별 처리 구현 |
| React 19 | React 19 공식 블로그 포스트 | 기존 폼을 Actions로 리팩토링 |

---

## 5. 미니 퀴즈 (10문제)

### Q1. `useMemo`와 `React.memo`의 차이는?

<details>
<summary>정답</summary>

- `useMemo`: hook. 계산 결과 값을 메모이제이션한다.
- `React.memo`: HOC. 컴포넌트의 props가 변경되지 않으면 리렌더링을 건너뛴다.
- `useMemo`는 값, `React.memo`는 컴포넌트 단위의 메모이제이션이다.
</details>

### Q2. Virtual DOM에서 리스트 렌더링 시 `key`로 index를 사용하면 안 되는 이유는?

<details>
<summary>정답</summary>

리스트 항목이 추가/삭제/재정렬될 때 index 기반 key는 항목과 key의 매핑이 변경되어, React가 잘못된 컴포넌트를 재사용하거나 상태가 꼬일 수 있다. 고유한 식별자를 key로 사용해야 한다.
</details>

### Q3. `useRef`로 관리하는 값이 변경되어도 리렌더링이 발생하지 않는 이유는?

<details>
<summary>정답</summary>

`useRef`는 `.current` 속성을 가진 일반 객체를 반환하며, 이 값의 변경은 React의 상태 업데이트 메커니즘을 거치지 않기 때문이다. React는 ref 변경을 추적하지 않는다.
</details>

### Q4. Error Boundary가 잡을 수 없는 에러 유형 3가지는?

<details>
<summary>정답</summary>

1. 이벤트 핸들러 내부 에러
2. 비동기 코드 에러 (setTimeout, Promise)
3. Error Boundary 자체에서 발생한 에러

(추가: SSR 에러도 잡지 못한다)
</details>

### Q5. React 19의 `use` hook이 기존 hook 규칙을 깨는 부분은?

<details>
<summary>정답</summary>

`use`는 조건문(if)이나 반복문(for) 안에서 호출할 수 있다. 기존 hook은 컴포넌트 최상위에서만 호출해야 하는 규칙이 있었지만, `use`는 이 제약에서 자유롭다.
</details>

### Q6. `useFormStatus`를 폼과 같은 컴포넌트에서 호출하면 어떻게 되는가?

<details>
<summary>정답</summary>

동작하지 않는다. `useFormStatus`는 부모 `<form>`의 상태를 읽는 hook이므로, 반드시 `<form>` 내부의 자식 컴포넌트에서 호출해야 한다. 같은 컴포넌트의 form 상태는 읽지 못한다.
</details>

### Q7. MSW(Mock Service Worker)가 테스트에서 유용한 이유는?

<details>
<summary>정답</summary>

네트워크 레벨에서 요청을 가로채므로 실제 fetch/axios 코드를 수정하지 않고 API를 모킹할 수 있다. 테스트 코드가 구현 세부사항에 의존하지 않아 리팩토링에 강하다.
</details>

### Q8. Compound Component 패턴에서 Context를 사용하는 이유는?

<details>
<summary>정답</summary>

부모-자식 간 상태를 props drilling 없이 암묵적으로 공유하기 위해서다. 사용자는 컴포넌트 조합만으로 UI를 구성하고, 내부 상태 관리는 Context를 통해 자동으로 이루어진다.
</details>

### Q9. `aria-live="polite"`와 `aria-live="assertive"`의 차이는?

<details>
<summary>정답</summary>

- `polite`: 스크린 리더가 현재 읽고 있는 내용을 마친 후 변경 사항을 알린다.
- `assertive`: 현재 읽고 있는 내용을 즉시 중단하고 변경 사항을 알린다.
- 대부분의 경우 `polite`를 사용하고, 긴급한 알림에만 `assertive`를 사용한다.
</details>

### Q10. `useOptimistic`에서 서버 요청이 실패하면 어떻게 되는가?

<details>
<summary>정답</summary>

자동으로 낙관적 업데이트 이전 상태로 롤백된다. `useOptimistic`은 액션이 진행 중일 때만 낙관적 상태를 유지하고, 액션이 완료(성공/실패)되면 원래 상태(첫 번째 인자)로 돌아간다.
</details>

---

## 복습 전략

1. **1줄 요약**을 보고 각 Day의 핵심을 떠올려본다
2. **자가 점검**에서 체크하지 못한 항목을 해당 Day로 돌아가 복습한다
3. **미니 퀴즈**를 풀고, 틀린 문제의 관련 개념을 다시 학습한다
4. **개념 연결 지도**를 참고하여 개별 개념이 아닌 전체 흐름을 이해한다
