# Day 54: 단위/컴포넌트 테스트 — Vitest, React Testing Library

## 핵심 질문
> React Testing Library의 철학이 Enzyme과 다른 점은?

**Enzyme**은 컴포넌트의 내부 구현(state, props, 인스턴스 메서드)을 직접 검사한다. **React Testing Library(RTL)**는 사용자가 실제로 보고 상호작용하는 DOM을 기준으로 테스트한다. RTL은 "사용자처럼 테스트하라"는 철학을 따르므로, 리팩토링에 강하고 실제 버그를 더 잘 잡는다.

| 비교 | Enzyme | React Testing Library |
|------|--------|----------------------|
| 관점 | 개발자 (내부 구현) | 사용자 (화면 결과) |
| 접근 방식 | `wrapper.state()`, `wrapper.instance()` | `screen.getByRole()`, `screen.getByText()` |
| 리팩토링 내성 | 낮음 (구현 바뀌면 깨짐) | 높음 (동작이 같으면 통과) |
| 얕은 렌더링 | `shallow()` 지원 | 지원 안 함 (항상 전체 렌더링) |

---

## 1. Vitest

Vite 기반의 빠른 테스트 러너. Jest 호환 API를 제공한다.

### 1-1. 설정

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/test/setup.ts',
  },
});
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom';
```

### 1-2. 기본 문법: describe / it / expect

```typescript
import { describe, it, expect } from 'vitest';
import { calculateDiscount } from './pricing';

describe('calculateDiscount', () => {
  it('10% 할인을 적용한다', () => {
    expect(calculateDiscount(10000, 10)).toBe(9000);
  });

  it('할인율이 0이면 원래 가격을 반환한다', () => {
    expect(calculateDiscount(10000, 0)).toBe(10000);
  });

  it('음수 할인율은 에러를 던진다', () => {
    expect(() => calculateDiscount(10000, -5)).toThrow('유효하지 않은 할인율');
  });
});
```

### 1-3. 모킹

```typescript
import { vi, describe, it, expect } from 'vitest';

// 모듈 모킹
vi.mock('./api', () => ({
  fetchProducts: vi.fn(),
}));

import { fetchProducts } from './api';

describe('ProductService', () => {
  it('API에서 상품 목록을 가져온다', async () => {
    const mockData = [{ id: 1, name: '상품A' }];
    vi.mocked(fetchProducts).mockResolvedValue(mockData);

    const result = await fetchProducts();
    expect(result).toEqual(mockData);
  });
});

// 타이머 모킹
describe('debounce', () => {
  it('지정된 시간 후에 함수를 실행한다', () => {
    vi.useFakeTimers();
    const fn = vi.fn();
    const debounced = debounce(fn, 300);

    debounced();
    expect(fn).not.toHaveBeenCalled();

    vi.advanceTimersByTime(300);
    expect(fn).toHaveBeenCalledOnce();

    vi.useRealTimers();
  });
});
```

---

## 2. React Testing Library

### 2-1. 핵심 철학: 사용자 관점

> "The more your tests resemble the way your software is used, the more confidence they can give you."

RTL은 DOM 노드를 사용자가 찾는 방식으로 쿼리한다.

### 2-2. 기본 API: render / screen / fireEvent / userEvent

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Counter } from './Counter';

test('카운터 증가 버튼이 동작한다', async () => {
  const user = userEvent.setup();

  // render: 컴포넌트를 가상 DOM에 렌더링
  render(<Counter initialCount={0} />);

  // screen: 렌더링된 DOM에서 요소 쿼리
  expect(screen.getByText('카운트: 0')).toBeInTheDocument();

  // userEvent: 실제 사용자 이벤트 시뮬레이션 (fireEvent보다 권장)
  await user.click(screen.getByRole('button', { name: '증가' }));

  expect(screen.getByText('카운트: 1')).toBeInTheDocument();
});
```

### fireEvent vs userEvent

| 비교 | fireEvent | userEvent |
|------|-----------|-----------|
| 동작 방식 | 단일 DOM 이벤트 발생 | 실제 사용자 행동 시뮬레이션 |
| 예: 타이핑 | `fireEvent.change(input, {target: {value: 'hi'}})` | `await user.type(input, 'hi')` — focus, keydown, keyup 등 모두 발생 |
| 권장 여부 | 특수한 경우만 | ✅ 기본 권장 |

### 2-3. 쿼리 우선순위

RTL은 접근성 기반 쿼리를 우선 사용하도록 권장한다.

```
1순위 (누구나 접근 가능)
  getByRole        ← 가장 권장 ★
  getByLabelText
  getByPlaceholderText
  getByText
  getByDisplayValue

2순위 (시맨틱 쿼리)
  getByAltText
  getByTitle

3순위 (최후의 수단)
  getByTestId      ← data-testid 속성 사용
```

```tsx
// ✅ 좋은 예: role 기반 쿼리
screen.getByRole('button', { name: '제출' });
screen.getByRole('textbox', { name: '이메일' });
screen.getByRole('heading', { level: 2 });

// ⚠️ 피해야 할 예: testId 남용
screen.getByTestId('submit-btn'); // role로 찾을 수 있으면 불필요
```

### 쿼리 변형: getBy / queryBy / findBy

| 변형 | 요소 없을 때 | 비동기 | 용도 |
|------|:----------:|:-----:|------|
| `getBy` | 에러 throw | ❌ | 요소가 반드시 있을 때 |
| `queryBy` | null 반환 | ❌ | 요소가 없음을 확인할 때 |
| `findBy` | 에러 throw | ✅ | 비동기로 나타나는 요소 |

```tsx
// 요소가 없음을 확인
expect(screen.queryByText('에러 메시지')).not.toBeInTheDocument();

// 비동기 요소 대기
const message = await screen.findByText('로딩 완료');
expect(message).toBeVisible();
```

---

## 3. 컴포넌트 테스트 패턴

### 3-1. 렌더링 테스트

```tsx
test('프로필 카드가 사용자 정보를 표시한다', () => {
  render(<ProfileCard name="홍길동" email="user@example.com" />);

  expect(screen.getByText('홍길동')).toBeInTheDocument();
  expect(screen.getByText('user@example.com')).toBeInTheDocument();
});
```

### 3-2. 이벤트 테스트

```tsx
test('폼 제출 시 onSubmit 핸들러가 호출된다', async () => {
  const user = userEvent.setup();
  const handleSubmit = vi.fn();

  render(<LoginForm onSubmit={handleSubmit} />);

  await user.type(screen.getByLabelText('이메일'), 'user@example.com');
  await user.type(screen.getByLabelText('비밀번호'), 'password123');
  await user.click(screen.getByRole('button', { name: '로그인' }));

  expect(handleSubmit).toHaveBeenCalledWith({
    email: 'user@example.com',
    password: 'password123',
  });
});
```

### 3-3. 비동기 테스트

```tsx
test('API에서 사용자 목록을 불러와 표시한다', async () => {
  render(<UserList />);

  // 로딩 상태 확인
  expect(screen.getByText('로딩 중...')).toBeInTheDocument();

  // 데이터 로드 후 확인
  expect(await screen.findByText('홍길동')).toBeInTheDocument();
  expect(screen.queryByText('로딩 중...')).not.toBeInTheDocument();
});
```

### 3-4. 커스텀 훅 테스트

```tsx
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

test('useCounter 증가/감소가 동작한다', () => {
  const { result } = renderHook(() => useCounter(0));

  expect(result.current.count).toBe(0);

  act(() => result.current.increment());
  expect(result.current.count).toBe(1);

  act(() => result.current.decrement());
  expect(result.current.count).toBe(0);
});
```

---

## 4. MSW (Mock Service Worker)

네트워크 레벨에서 API를 모킹하는 라이브러리. 실제 fetch/axios 코드를 변경하지 않고 응답을 가로챈다.

### 4-1. 설정

```bash
npm install -D msw
```

```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: 1, name: '홍길동' },
      { id: 2, name: '김철수' },
    ]);
  }),

  http.post('/api/login', async ({ request }) => {
    const { email } = await request.json() as { email: string };
    if (email === 'fail@example.com') {
      return HttpResponse.json(
        { message: '인증 실패' },
        { status: 401 }
      );
    }
    return HttpResponse.json({ token: 'fake-token' });
  }),
];
```

```typescript
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom';
import { server } from '../mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### 4-2. 테스트에서 활용

```tsx
import { http, HttpResponse } from 'msw';
import { server } from '../mocks/server';

test('사용자 목록을 표시한다', async () => {
  render(<UserList />);
  expect(await screen.findByText('홍길동')).toBeInTheDocument();
});

test('API 에러 시 에러 메시지를 표시한다', async () => {
  // 특정 테스트에서만 핸들러 오버라이드
  server.use(
    http.get('/api/users', () => {
      return HttpResponse.json(
        { message: '서버 오류' },
        { status: 500 }
      );
    })
  );

  render(<UserList />);
  expect(await screen.findByText('데이터를 불러올 수 없습니다')).toBeInTheDocument();
});
```

### MSW의 장점

| 장점 | 설명 |
|------|------|
| 네트워크 레벨 모킹 | fetch/axios 구현을 변경할 필요 없음 |
| 핸들러 재사용 | 개발 서버·테스트·Storybook에서 동일 핸들러 사용 |
| 요청 검증 | 실제 HTTP 요청이 발생하므로 헤더·바디 검증 가능 |
| 타입 안전 | TypeScript와 자연스럽게 통합 |

---

## 핵심 요약

| 개념 | 핵심 포인트 |
|------|-----------|
| RTL vs Enzyme | RTL은 사용자 관점, Enzyme은 구현 관점 |
| Vitest | Vite 기반 빠른 테스트 러너, Jest 호환 API |
| 쿼리 우선순위 | `getByRole` > `getByText` > `getByTestId` |
| userEvent | fireEvent보다 실제 사용자 행동에 가까움 |
| MSW | 네트워크 레벨 API 모킹, 핸들러 재사용 가능 |
| 테스트 패턴 | 렌더링 → 이벤트 → 비동기 → 커스텀 훅 |
