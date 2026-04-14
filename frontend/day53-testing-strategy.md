# Day 53: 테스팅 전략 — 테스팅 트로피, 무엇을 테스트할 것인가

## 핵심 질문
> 프론트엔드에서 테스트 ROI가 가장 높은 영역은?

**통합 테스트(Integration Test)**가 가장 높은 ROI를 제공한다. 여러 컴포넌트가 함께 동작하는 사용자 시나리오를 검증하므로, 단위 테스트보다 넓은 범위를 커버하면서도 E2E 테스트보다 빠르고 안정적이다.

---

## 1. 테스팅 트로피 vs 테스팅 피라미드

### 테스팅 피라미드 (전통적 모델)

```
        /  E2E  \          ← 적게
       /  통합   \         ← 중간
      /   단위    \        ← 많이
```

전통적 백엔드 중심 모델로, 단위 테스트를 가장 많이 작성하라고 권장한다.

### 테스팅 트로피 (Kent C. Dodds 제안)

```
         🏆
        / E2E \            ← 소수의 핵심 플로우
      /  통합   \          ← 가장 많이 ★
     /   단위    \         ← 필요한 만큼
    |  정적 분석  |        ← 기본 토대
```

| 계층 | 도구 예시 | 특징 |
|------|----------|------|
| 정적 분석 | TypeScript, ESLint | 타입 오류·코드 스타일 자동 검출 |
| 단위 테스트 | Vitest, Jest | 순수 함수·유틸리티 로직 검증 |
| 통합 테스트 | RTL + Vitest | 컴포넌트 조합·사용자 인터랙션 검증 |
| E2E 테스트 | Playwright, Cypress | 실제 브라우저에서 전체 플로우 검증 |

### 왜 통합 테스트 중심인가?

```
비용 효율성 = 발견하는 버그 수 / (작성 시간 + 유지보수 비용)
```

- 단위 테스트: 빠르지만 컴포넌트 간 연결 버그를 못 잡음
- E2E 테스트: 넓은 범위지만 느리고 깨지기 쉬움
- **통합 테스트**: 사용자 관점에서 여러 컴포넌트를 함께 테스트 → 최적의 균형

---

## 2. 테스트 유형 상세

### 2-1. 단위 테스트 (Unit Test)

개별 함수나 모듈을 격리하여 테스트한다.

```typescript
// utils/formatPrice.ts
export function formatPrice(price: number): string {
  return `${price.toLocaleString()}원`;
}

// utils/formatPrice.test.ts
import { formatPrice } from './formatPrice';

test('가격을 한국 원화 형식으로 포맷한다', () => {
  expect(formatPrice(1000)).toBe('1,000원');
  expect(formatPrice(0)).toBe('0원');
});
```

**적합한 대상**: 순수 함수, 유틸리티, 커스텀 훅의 로직 부분

### 2-2. 통합 테스트 (Integration Test)

여러 컴포넌트가 함께 동작하는 시나리오를 테스트한다.

```tsx
// features/cart/CartPage.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CartPage } from './CartPage';

test('상품 수량 변경 시 총 금액이 업데이트된다', async () => {
  const user = userEvent.setup();
  render(<CartPage />);

  const quantityInput = screen.getByRole('spinbutton', { name: /수량/ });
  await user.clear(quantityInput);
  await user.type(quantityInput, '3');

  expect(screen.getByText(/총 금액: 30,000원/)).toBeInTheDocument();
});
```

**적합한 대상**: 폼 제출 플로우, 상태 변경에 따른 UI 업데이트, API 호출 후 렌더링

### 2-3. E2E 테스트 (End-to-End Test)

실제 브라우저에서 전체 애플리케이션 플로우를 테스트한다.

```typescript
// e2e/checkout.spec.ts
import { test, expect } from '@playwright/test';

test('결제 플로우 전체를 완료한다', async ({ page }) => {
  await page.goto('/products');
  await page.getByRole('button', { name: '장바구니 담기' }).first().click();
  await page.getByRole('link', { name: '장바구니' }).click();
  await page.getByRole('button', { name: '결제하기' }).click();

  await expect(page.getByText('주문이 완료되었습니다')).toBeVisible();
});
```

**적합한 대상**: 핵심 비즈니스 플로우 (로그인, 결제, 회원가입)

---

## 3. 무엇을 테스트할 것인가

### 핵심 원칙: 사용자 행동 기반 테스트

> "테스트가 소프트웨어 사용 방식과 닮을수록, 더 큰 신뢰를 준다."  
> — Kent C. Dodds

### ❌ 구현 세부사항 테스트 (나쁜 예)

```tsx
// 내부 상태를 직접 검사 — 리팩토링하면 깨진다
test('버튼 클릭 시 isOpen 상태가 true가 된다', () => {
  const { result } = renderHook(() => useToggle());
  act(() => result.current.toggle());
  expect(result.current.isOpen).toBe(true);
});
```

### ✅ 사용자 행동 기반 테스트 (좋은 예)

```tsx
test('버튼 클릭 시 드롭다운 메뉴가 표시된다', async () => {
  const user = userEvent.setup();
  render(<Dropdown />);

  await user.click(screen.getByRole('button', { name: '메뉴 열기' }));

  expect(screen.getByRole('menu')).toBeVisible();
});
```

### 테스트 대상 선정 가이드

| 테스트 O | 테스트 X |
|----------|----------|
| 사용자가 보는 텍스트·요소 | 내부 상태 변수명 |
| 사용자 인터랙션 결과 | 컴포넌트 내부 메서드 호출 |
| 접근성 속성 (role, label) | CSS 클래스명 |
| API 호출 후 화면 변화 | 특정 함수 호출 횟수 (대부분) |
| 에러 상태 표시 | 구현 라이브러리 내부 동작 |

---

## 4. 테스트 커버리지

### 커버리지의 의미

```bash
vitest run --coverage
```

```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   82.5  |    75.3  |   88.1  |   83.2  |
 src/utils          |   95.0  |    90.0  |  100.0  |   95.0  |
 src/components     |   78.0  |    68.0  |   82.0  |   79.0  |
--------------------|---------|----------|---------|---------|
```

| 지표 | 설명 |
|------|------|
| Statements | 실행된 구문 비율 |
| Branches | 조건문 분기 커버 비율 |
| Functions | 호출된 함수 비율 |
| Lines | 실행된 라인 비율 |

### 커버리지 목표 설정

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      thresholds: {
        statements: 80,
        branches: 75,
        functions: 80,
        lines: 80,
      },
    },
  },
});
```

**주의사항**:
- 100% 커버리지 ≠ 버그 없음 (의미 없는 테스트로도 달성 가능)
- 커버리지는 "테스트되지 않은 코드"를 찾는 도구로 활용
- 핵심 비즈니스 로직은 높은 커버리지, UI 레이아웃은 낮아도 무방

---

## 5. 테스트 더블 (Test Double)

외부 의존성을 대체하여 테스트를 격리하는 객체들이다.

### 5-1. Mock (모의 객체)

호출 여부와 인자를 기록하고, 반환값을 지정한다.

```typescript
import { vi } from 'vitest';

const mockNavigate = vi.fn();
vi.mock('react-router-dom', () => ({
  useNavigate: () => mockNavigate,
}));

test('로그인 성공 시 홈으로 이동한다', async () => {
  await login({ email: 'user@example.com', password: 'pass1234' });
  expect(mockNavigate).toHaveBeenCalledWith('/home');
});
```

### 5-2. Stub (스텁)

미리 정해진 값을 반환한다. 호출 기록에는 관심 없다.

```typescript
vi.mock('./api', () => ({
  fetchUser: () => Promise.resolve({ id: 1, name: '홍길동' }),
}));
```

### 5-3. Spy (스파이)

원래 구현을 유지하면서 호출을 감시한다.

```typescript
const consoleSpy = vi.spyOn(console, 'error');

render(<BrokenComponent />);

expect(consoleSpy).toHaveBeenCalledWith(
  expect.stringContaining('에러가 발생했습니다')
);
consoleSpy.mockRestore();
```

### 5-4. Fake (페이크)

실제 동작하는 간소화된 구현체이다.

```typescript
class FakeStorage {
  private store = new Map<string, string>();
  getItem(key: string) { return this.store.get(key) ?? null; }
  setItem(key: string, value: string) { this.store.set(key, value); }
  removeItem(key: string) { this.store.delete(key); }
  clear() { this.store.clear(); }
}
```

### 테스트 더블 비교 요약

| 종류 | 반환값 지정 | 호출 기록 | 실제 구현 |
|------|:---------:|:--------:|:--------:|
| Mock | ✅ | ✅ | ❌ |
| Stub | ✅ | ❌ | ❌ |
| Spy  | 선택적 | ✅ | ✅ (기본) |
| Fake | — | ❌ | ✅ (간소화) |

---

## 핵심 요약

| 개념 | 핵심 포인트 |
|------|-----------|
| 테스팅 트로피 | 통합 테스트 중심, 정적 분석이 기반 |
| 테스트 대상 | 사용자 행동 기반, 구현 세부사항 X |
| 커버리지 | 도구일 뿐, 목표가 아님 |
| 테스트 더블 | Mock/Stub/Spy/Fake — 상황에 맞게 선택 |
| ROI 최적화 | 정적 분석 → 통합 테스트 → 단위 → E2E 순으로 투자 |

---

## 면접 질문 & 답변

### Q1. 테스팅 트로피에서 통합 테스트를 가장 많이 작성하라고 권장하는 이유는?

통합 테스트는 여러 컴포넌트가 함께 동작하는 사용자 시나리오를 검증하므로, 단위 테스트보다 넓은 범위의 버그를 잡으면서도 E2E보다 빠르고 안정적이다. 예를 들어 "폼 입력 → 제출 → 결과 표시" 플로우를 하나의 통합 테스트로 검증하면, 컴포넌트 간 props 전달 오류, 상태 업데이트 누락, 조건부 렌더링 버그를 모두 잡을 수 있다. 단위 테스트만으로는 개별 함수가 정상이어도 조합 시 발생하는 버그를 놓치고, E2E만으로는 실행 시간과 유지보수 비용이 과도해진다.

### Q2. "무엇을 테스트할 것인가"를 결정하는 기준은?

핵심 기준은 **사용자가 보고 상호작용하는 것**을 테스트하는 것이다. 화면에 표시되는 텍스트, 버튼 클릭 후 나타나는 결과, 에러 메시지 표시 여부 등이 테스트 대상이다. 반면 내부 상태 변수명, 컴포넌트 메서드 호출 횟수, CSS 클래스명 등 구현 세부사항은 테스트하지 않는다. 구현 세부사항을 테스트하면 리팩토링할 때마다 테스트가 깨져서 오히려 개발 속도를 저하시킨다.

### Q3. Mock, Stub, Spy, Fake의 차이와 각각 언제 사용하는가?

**Mock**은 반환값을 지정하고 호출 여부·인자를 기록한다. `useNavigate`가 특정 경로로 호출되었는지 검증할 때 사용한다. **Stub**은 미리 정해진 값만 반환하고 호출 기록에는 관심 없다. API 응답을 고정값으로 대체할 때 적합하다. **Spy**는 원래 구현을 유지하면서 호출을 감시한다. `console.error`가 호출되었는지 확인하되 실제 동작도 유지하고 싶을 때 쓴다. **Fake**는 실제 동작하는 간소화된 구현체로, `localStorage`를 Map 기반으로 대체하는 것이 대표적이다.

---

## 핵심 질문에 대한 답변

> **프론트엔드에서 테스트 ROI가 가장 높은 영역**

프론트엔드에서 테스트 ROI가 가장 높은 영역은 **통합 테스트(Integration Test)**다.

ROI는 `발견하는 버그 수 / (작성 시간 + 유지보수 비용)`으로 계산할 수 있다. 단위 테스트는 작성이 빠르지만 개별 함수만 검증하므로 컴포넌트 간 연결에서 발생하는 버그를 놓친다. E2E 테스트는 전체 플로우를 검증하지만 실행이 느리고, 네트워크·브라우저 환경에 의존하여 flaky 테스트가 발생하기 쉬우며, 유지보수 비용이 높다.

통합 테스트는 RTL + Vitest 조합으로 여러 컴포넌트가 함께 동작하는 사용자 시나리오를 검증한다. 예를 들어 장바구니 페이지에서 수량 변경 → 총 금액 업데이트를 테스트하면, 입력 컴포넌트, 상태 관리 훅, 금액 계산 로직, 표시 컴포넌트가 모두 올바르게 연동되는지 한 번에 확인할 수 있다. 실행 속도는 E2E보다 훨씬 빠르고, 사용자 관점으로 작성하므로 리팩토링에도 강하다.

실전 투자 비율은 정적 분석(TypeScript, ESLint)을 기반으로 깔고, 통합 테스트에 가장 많은 비중을 두며, 순수 함수·유틸리티에 단위 테스트를 추가하고, 로그인·결제 같은 핵심 비즈니스 플로우에만 E2E를 적용하는 것이 최적이다.