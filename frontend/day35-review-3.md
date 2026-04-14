# Day 35: 복습 — Day 23~34

---

## 1. 1줄 요약 테이블

| Day | 주제 | 1줄 요약 |
|-----|------|----------|
| 23 | 브라우저 스토리지 | Cookie는 서버 전송용(4KB), localStorage는 영구 저장(5MB), IndexedDB는 대용량 비동기 저장소이다 |
| 24 | React 기초 | JSX는 `createElement`로 변환되고, Props를 통한 단방향 데이터 흐름이 React의 핵심 원칙이다 |
| 25 | useState·useEffect | useState는 배칭으로 리렌더를 최소화하고, useEffect는 의존성 배열을 `Object.is`로 얕은 비교한다 |
| 26 | useRef·useReducer·Custom Hooks | useRef는 렌더링 없이 값을 유지하고, Custom Hook으로 상태+로직을 재사용 단위로 추출한다 |
| 27 | 제어/비제어·폼 처리 | 제어 컴포넌트는 React 상태가 진실 공급원이고, 비제어 컴포넌트는 DOM이 값을 관리한다 |
| 28 | CSS 도구 비교 | CSS Modules는 로컬 스코프, Tailwind는 유틸리티 클래스, CSS-in-JS는 런타임/제로런타임으로 나뉜다 |
| 29 | Fiber·재조정·Virtual DOM | Fiber는 작업을 청크로 분할하여 중단/재개 가능하게 하고, key 기반 O(n) diffing을 수행한다 |
| 30 | 합성 패턴·Headless UI·접근성 | children/render props/compound 패턴으로 합성하고, Headless UI로 로직과 스타일을 분리한다 |
| 31 | Context API·리렌더링 최적화 | Context는 prop drilling을 해결하지만, 값 변경 시 모든 소비자가 리렌더되므로 분리·메모이제이션이 필요하다 |
| 32 | React.memo·useMemo·useCallback | 메모이제이션은 비교 비용이 있으므로 무조건 적용하지 말고, 실제 병목에만 선별적으로 사용한다 |
| 33 | Suspense·Error Boundary·Sentry | Suspense로 로딩을, Error Boundary로 렌더링 에러를 선언적으로 처리하고 Sentry로 모니터링한다 |
| 34 | React 19 | `use` hook으로 Promise/Context를 읽고, Actions로 폼 처리를 선언적으로, `useOptimistic`으로 낙관적 UI를 구현한다 |

---

## 2. 개념 연결 지도

```
[브라우저 스토리지 (Day23)]
  ├── Cookie → HttpOnly/Secure → 보안
  ├── localStorage → 클라이언트 상태 영속화
  └── IndexedDB → 대용량 오프라인 데이터
                    │
[React 기초 (Day24)] ─── JSX → 컴포넌트 → Props
        │
        ▼
[Hooks 기초 (Day25)] ─── useState + useEffect
        │
        ├──→ [Hooks 심화 (Day26)] ─── useRef, useReducer, Custom Hooks
        │           │
        │           ▼
        └──→ [폼 처리 (Day27)] ─── 제어 vs 비제어 컴포넌트
                                        │
[CSS 도구 (Day28)] ─── Modules / Tailwind / CSS-in-JS
                                        │
[Fiber·재조정 (Day29)] ─── Virtual DOM diffing ← key의 역할
        │
        ▼
[합성 패턴 (Day30)] ─── children / compound / Headless UI
        │                       │
        ▼                       ▼
[Context API (Day31)] ──→ [메모이제이션 (Day32)]
  prop drilling 해결         React.memo / useMemo / useCallback
        │                       │
        ▼                       ▼
[Suspense·Error Boundary (Day33)] ─── 선언적 로딩/에러 처리
        │
        ▼
[React 19 (Day34)] ─── use hook, Actions, useOptimistic
  └── Suspense 통합 (use + Suspense)
```

---

## 3. 자가 점검 체크리스트

- [ ] Cookie, localStorage, sessionStorage, IndexedDB의 용량·수명·서버 전송 여부를 비교할 수 있다
- [ ] HttpOnly, Secure, SameSite 쿠키 속성의 보안 역할을 설명할 수 있다
- [ ] JSX가 `createElement`로 변환되는 과정을 설명할 수 있다
- [ ] Props의 단방향 흐름과 불변성 원칙을 설명할 수 있다
- [ ] useState의 배칭(batching) 동작과 함수형 업데이트의 차이를 안다
- [ ] useEffect의 의존성 배열 동작(빈 배열, 생략, 값 포함)을 구분할 수 있다
- [ ] useRef의 두 가지 용도(DOM 접근, 렌더링 없는 값 유지)를 설명할 수 있다
- [ ] Custom Hook 설계 원칙(use 접두사, 단일 책임, UI 미포함)을 안다
- [ ] 제어 컴포넌트와 비제어 컴포넌트의 적합한 사용 시점을 구분할 수 있다
- [ ] CSS Modules, Tailwind, CSS-in-JS의 장단점을 비교할 수 있다
- [ ] Fiber 아키텍처가 기존 Stack Reconciler 대비 개선한 점을 설명할 수 있다
- [ ] React의 O(n) diffing 알고리즘의 두 가지 휴리스틱을 안다
- [ ] children, render props, compound 패턴을 각각 구현할 수 있다
- [ ] Context 값 변경 시 리렌더링 범위와 최적화 방법을 설명할 수 있다
- [ ] React.memo, useMemo, useCallback의 차이와 남용 시 부작용을 안다
- [ ] Suspense의 동작 원리(Promise throw)를 설명할 수 있다
- [ ] Error Boundary가 포착하지 못하는 에러 유형을 나열할 수 있다
- [ ] React 19의 `use` hook이 기존 useEffect 데이터 페칭과 다른 점을 설명할 수 있다
- [ ] `<form action={fn}>` 패턴과 `useOptimistic`의 동작을 설명할 수 있다
- [ ] `useFormStatus`가 어떤 컴포넌트에서 사용 가능한지 안다

---

## 4. 보충 학습 포인트

- **스토리지 ↔ 보안**: localStorage는 XSS에 취약하므로 민감 데이터는 HttpOnly 쿠키에 저장. IndexedDB도 동일 출처 정책을 따름
- **useState ↔ useReducer 선택 기준**: 상태 전환 로직이 복잡하거나 이전 상태에 의존하는 경우 useReducer가 적합
- **Fiber ↔ Suspense 연결**: Fiber의 작업 중단/재개 능력이 Suspense의 비동기 렌더링을 가능하게 함
- **Context ↔ 외부 상태 관리**: Context는 저빈도 변경(테마, 로케일)에 적합하고, 고빈도 변경은 Zustand/Jotai 등 외부 라이브러리가 유리
- **메모이제이션 비용**: React.memo의 props 비교 비용 vs 리렌더링 비용을 저울질해야 함. 원시값 props만 받는 컴포넌트는 메모이제이션 불필요
- **React 19 ↔ 기존 패턴 비교**: `use` hook은 Suspense와 통합되어 useEffect + useState 로딩 패턴을 대체. Actions는 `onSubmit` 핸들러의 수동 상태 관리를 제거

---

## 5. 미니 퀴즈 (10문제)

**Q1.** localStorage와 sessionStorage의 수명 차이는?

**Q2.** 다음 코드에서 `count`의 최종 값은?
```jsx
const [count, setCount] = useState(0);
const handleClick = () => {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
};
```

**Q3.** useEffect의 cleanup 함수는 언제 실행되는가?

**Q4.** useRef로 생성한 값이 변경되어도 리렌더링이 발생하지 않는 이유는?

**Q5.** 제어 컴포넌트에서 `value`만 설정하고 `onChange`를 빠뜨리면 어떤 문제가 발생하는가?

**Q6.** CSS Modules가 클래스명 충돌을 방지하는 원리는?

**Q7.** React의 재조정에서 리스트에 `key`를 사용하지 않으면(또는 index를 key로 쓰면) 발생하는 문제는?

**Q8.** Context Provider의 `value`에 매 렌더마다 새 객체를 전달하면 어떤 문제가 생기는가?

**Q9.** Error Boundary가 포착할 수 없는 에러 유형 2가지는?

**Q10.** React 19의 `useOptimistic`은 어떤 UX 문제를 해결하는가?

---

### 정답

**A1.** localStorage는 명시적으로 삭제하기 전까지 영구 저장되고, sessionStorage는 탭/창이 닫히면 삭제된다.

**A2.** `1` — 세 번의 `setCount(count + 1)`은 모두 같은 렌더링의 `count`(0)를 참조하므로 `setCount(1)`이 세 번 호출된다. 함수형 업데이트 `setCount(prev => prev + 1)`을 써야 3이 된다.

**A3.** 컴포넌트가 언마운트될 때, 그리고 의존성이 변경되어 이펙트가 재실행되기 직전에 이전 이펙트의 cleanup이 실행된다.

**A4.** useRef는 `.current` 프로퍼티를 가진 일반 객체를 반환하며, `.current` 변경은 React의 상태 시스템을 거치지 않으므로 리렌더링을 트리거하지 않는다.

**A5.** 입력 필드가 읽기 전용이 되어 사용자가 타이핑해도 값이 변경되지 않는다. React가 상태값으로 입력을 고정하기 때문이다.

**A6.** 빌드 시 클래스명을 `[파일명]_[클래스명]_[해시]` 형태로 자동 변환하여 고유한 로컬 스코프를 생성한다.

**A7.** 요소 순서가 변경될 때 React가 올바르게 매칭하지 못해 불필요한 DOM 재생성이 발생하고, 입력 필드의 상태가 엉뚱한 요소에 남는 등의 버그가 생긴다.

**A8.** 매 렌더마다 새 참조가 생성되므로 모든 Context 소비자가 불필요하게 리렌더된다. `useMemo`로 value를 메모이제이션해야 한다.

**A9.** (1) 이벤트 핸들러 내부의 에러, (2) 비동기 코드(setTimeout, Promise)의 에러. Error Boundary는 렌더링/생명주기/생성자 에러만 포착한다.

**A10.** 서버 응답을 기다리는 동안 UI가 멈춰 보이는 문제를 해결한다. 뮤테이션 요청 즉시 예상 결과를 UI에 반영(낙관적 업데이트)하고, 실패 시 자동으로 이전 상태로 롤백한다.
