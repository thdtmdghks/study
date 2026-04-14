# Day 55: E2E 테스트 — Playwright, Storybook

## 핵심 질문
> E2E 테스트를 안정적으로 유지하는 전략은?

1. **페이지 객체 모델(POM)**로 선택자를 캡슐화하여 UI 변경 시 한 곳만 수정
2. **data-testid** 대신 접근성 역할(role) 기반 선택자 사용
3. **네트워크 모킹**으로 외부 API 의존성 제거
4. **핵심 플로우만** E2E로 테스트 (나머지는 통합 테스트)
5. **재시도(retry) 및 자동 대기(auto-wait)** 메커니즘 활용

---

## 1. Playwright

Microsoft가 만든 크로스 브라우저 E2E 테스트 프레임워크. Chromium, Firefox, WebKit을 모두 지원한다.

### 1-1. 설정

```bash
npm init playwright@latest
```

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30000,
  retries: process.env.CI ? 2 : 0,
  use: {
    baseURL: 'http://localhost:3000',
    screenshot: 'only-on-failure',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    { name: 'firefox', use: { browserName: 'firefox' } },
    { name: 'webkit', use: { browserName: 'webkit' } },
  ],
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
});
```

### 1-2. 기본 테스트 작성

```typescript
import { test, expect } from '@playwright/test';

test('홈페이지가 올바르게 로드된다', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/내 앱/);
  await expect(page.getByRole('heading', { name: '환영합니다' })).toBeVisible();
});

test('검색 기능이 동작한다', async ({ page }) => {
  await page.goto('/');
  await page.getByRole('searchbox').fill('React');
  await page.getByRole('button', { name: '검색' }).click();

  await expect(page.getByRole('list')).toBeVisible();
  await expect(page.getByText('검색 결과')).toBeVisible();
});
```

### 1-3. 페이지 객체 모델 (Page Object Model)

UI 선택자와 동작을 클래스로 캡슐화하여 유지보수성을 높인다.

```typescript
// e2e/pages/LoginPage.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  private emailInput: Locator;
  private passwordInput: Locator;
  private submitButton: Locator;

  constructor(private page: Page) {
    this.emailInput = page.getByLabel('이메일');
    this.passwordInput = page.getByLabel('비밀번호');
    this.submitButton = page.getByRole('button', { name: '로그인' });
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// e2e/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/LoginPage';

test('로그인 성공 시 대시보드로 이동한다', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');

  await expect(page).toHaveURL('/dashboard');
});
```

### 1-4. 네트워크 모킹

```typescript
test('API 응답을 모킹하여 상품 목록을 표시한다', async ({ page }) => {
  await page.route('/api/products', (route) => {
    route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify([
        { id: 1, name: '상품A', price: 10000 },
      ]),
    });
  });

  await page.goto('/products');
  await expect(page.getByText('상품A')).toBeVisible();
});

test('API 에러 시 에러 페이지를 표시한다', async ({ page }) => {
  await page.route('/api/products', (route) => {
    route.fulfill({ status: 500 });
  });

  await page.goto('/products');
  await expect(page.getByText('오류가 발생했습니다')).toBeVisible();
});
```

### 1-5. 스크린샷 테스트 (Visual Regression)

```typescript
test('홈페이지 스크린샷이 일치한다', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveScreenshot('homepage.png', {
    maxDiffPixelRatio: 0.01,
  });
});

test('다크 모드 스크린샷', async ({ page }) => {
  await page.emulateMedia({ colorScheme: 'dark' });
  await page.goto('/');
  await expect(page).toHaveScreenshot('homepage-dark.png');
});
```

```bash
# 스크린샷 기준 이미지 업데이트
npx playwright test --update-snapshots
```

### 1-6. CI 통합

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on: [push, pull_request]

jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## 2. Storybook

컴포넌트를 격리된 환경에서 개발·문서화·테스트하는 도구.

### 2-1. 설정

```bash
npx storybook@latest init
```

### 2-2. 스토리 작성

```tsx
// src/components/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'danger'],
    },
    size: {
      control: 'radio',
      options: ['sm', 'md', 'lg'],
    },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: { variant: 'primary', children: '기본 버튼' },
};

export const Secondary: Story = {
  args: { variant: 'secondary', children: '보조 버튼' },
};

export const Disabled: Story = {
  args: { variant: 'primary', children: '비활성화', disabled: true },
};
```

### 2-3. 인터랙션 테스트

Storybook의 `play` 함수로 사용자 인터랙션을 스토리 안에서 테스트한다.

```tsx
// src/components/LoginForm.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { within, userEvent, expect } from '@storybook/test';
import { LoginForm } from './LoginForm';

const meta: Meta<typeof LoginForm> = {
  title: 'Components/LoginForm',
  component: LoginForm,
};

export default meta;
type Story = StoryObj<typeof LoginForm>;

export const FilledForm: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    await userEvent.type(canvas.getByLabelText('이메일'), 'user@example.com');
    await userEvent.type(canvas.getByLabelText('비밀번호'), 'password123');
    await userEvent.click(canvas.getByRole('button', { name: '로그인' }));

    await expect(canvas.getByText('로그인 성공')).toBeInTheDocument();
  },
};

export const ValidationError: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // 빈 폼 제출
    await userEvent.click(canvas.getByRole('button', { name: '로그인' }));

    await expect(canvas.getByText('이메일을 입력해주세요')).toBeInTheDocument();
  },
};
```

```bash
# 인터랙션 테스트 CI 실행
npx test-storybook
```

### 2-4. 크로마틱 (Chromatic) 비주얼 테스트

Storybook 클라우드 서비스로 모든 스토리의 시각적 변경을 감지한다.

```bash
npm install -D chromatic
npx chromatic --project-token=<your-token>
```

```yaml
# .github/workflows/chromatic.yml
name: Chromatic
on: push

jobs:
  chromatic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: npm ci
      - uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

**크로마틱 워크플로우**:
1. PR 생성 → 크로마틱이 모든 스토리 스크린샷 캡처
2. 기존 기준 이미지와 비교
3. 변경 감지 시 리뷰어에게 승인 요청
4. 승인 → 새 기준 이미지로 업데이트

---

## 3. axe-playwright 접근성 테스트 자동화

```bash
npm install -D @axe-core/playwright
```

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('홈페이지에 접근성 위반이 없다', async ({ page }) => {
  await page.goto('/');

  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa'])
    .analyze();

  expect(results.violations).toEqual([]);
});

test('로그인 폼 접근성 검사', async ({ page }) => {
  await page.goto('/login');

  const results = await new AxeBuilder({ page })
    .include('#login-form')
    .analyze();

  expect(results.violations).toEqual([]);
});
```

### Storybook + axe 접근성 테스트

```bash
npm install -D @storybook/addon-a11y
```

```typescript
// .storybook/main.ts
const config = {
  addons: ['@storybook/addon-a11y'],
};
export default config;
```

모든 스토리에 자동으로 접근성 패널이 추가되어, 개발 중 실시간으로 위반 사항을 확인할 수 있다.

---

## 4. E2E 테스트 안정성 전략 요약

| 전략 | 설명 |
|------|------|
| 페이지 객체 모델 | 선택자 변경 시 한 곳만 수정 |
| 접근성 기반 선택자 | `getByRole` > CSS 선택자 |
| 네트워크 모킹 | 외부 API 의존성 제거 |
| 자동 대기 | Playwright의 auto-wait 활용 |
| 재시도 설정 | CI에서 flaky 테스트 대응 |
| 핵심 플로우만 | E2E는 비용이 높으므로 선별적으로 |
| 병렬 실행 | `workers` 설정으로 속도 향상 |

---

## 핵심 요약

| 개념 | 핵심 포인트 |
|------|-----------|
| Playwright | 크로스 브라우저 E2E, auto-wait, 네트워크 모킹 내장 |
| POM 패턴 | 선택자·동작 캡슐화로 유지보수성 향상 |
| Storybook | 컴포넌트 격리 개발·문서화·인터랙션 테스트 |
| 크로마틱 | 스토리 기반 비주얼 리그레션 테스트 |
| axe-playwright | WCAG 기준 접근성 자동 검사 |
| 안정성 핵심 | 접근성 선택자 + 네트워크 모킹 + 핵심 플로우만 |

---

## 면접 질문 & 답변

### Q1. Playwright에서 페이지 객체 모델(POM)을 사용하는 이유는?

POM은 페이지의 선택자와 동작을 클래스로 캡슐화하는 패턴이다. UI가 변경되어 선택자가 바뀌면 POM 클래스 한 곳만 수정하면 되고, 해당 페이지를 사용하는 모든 테스트는 수정할 필요가 없다. 또한 `loginPage.login(email, password)` 같은 의미 있는 메서드명으로 테스트 가독성이 높아지고, 여러 테스트에서 동일한 동작을 재사용할 수 있어 코드 중복이 줄어든다.

### Q2. Storybook의 인터랙션 테스트와 Playwright E2E 테스트의 차이와 사용 기준은?

Storybook 인터랙션 테스트는 `play` 함수로 컴포넌트를 격리된 환경에서 테스트한다. 전체 앱을 띄울 필요 없이 개별 컴포넌트의 인터랙션을 빠르게 검증할 수 있고, 개발 중 Storybook UI에서 시각적으로 확인 가능하다. Playwright E2E는 실제 브라우저에서 전체 앱을 띄워 여러 페이지에 걸친 플로우(로그인 → 상품 선택 → 결제)를 검증한다. 컴포넌트 단위 인터랙션은 Storybook으로, 페이지 간 이동이 포함된 핵심 비즈니스 플로우는 Playwright로 테스트하는 것이 효율적이다.

### Q3. 비주얼 리그레션 테스트란 무엇이고, 어떻게 안정적으로 운영하는가?

비주얼 리그레션 테스트는 UI 스크린샷을 기준 이미지와 비교하여 의도하지 않은 시각적 변경을 감지하는 테스트다. Playwright의 `toHaveScreenshot()`이나 Chromatic을 사용한다. 안정적 운영을 위해 `maxDiffPixelRatio`로 미세한 렌더링 차이를 허용하고, 폰트 로딩 완료 후 캡처하며, 동적 콘텐츠(날짜, 랜덤 데이터)는 모킹한다. 의도적 변경 시에는 `--update-snapshots`로 기준 이미지를 갱신하고, PR 리뷰에서 변경 사항을 확인한다.

---

## 핵심 질문에 대한 답변

> **E2E 테스트 안정적 유지 전략**

E2E 테스트는 실제 브라우저 환경에서 전체 플로우를 검증하므로 가장 높은 신뢰도를 제공하지만, 동시에 가장 불안정하기 쉽다. 안정적으로 유지하기 위한 핵심 전략은 다음과 같다.

첫째, **페이지 객체 모델(POM)**로 선택자를 캡슐화한다. UI 변경 시 POM 클래스 한 곳만 수정하면 모든 관련 테스트가 자동으로 반영된다.

둘째, **접근성 기반 선택자**를 사용한다. `getByRole('button', { name: '로그인' })`은 CSS 클래스나 DOM 구조가 바뀌어도 깨지지 않는다. `data-testid`는 role로 찾을 수 없는 경우에만 최후의 수단으로 사용한다.

셋째, **네트워크 모킹**으로 외부 API 의존성을 제거한다. Playwright의 `page.route()`로 API 응답을 고정하면 서버 상태에 관계없이 테스트가 일관되게 동작한다.

넷째, **핵심 플로우만 E2E로 테스트**한다. 로그인, 결제, 회원가입 같은 비즈니스 크리티컬 플로우만 E2E로 작성하고, 나머지는 통합 테스트로 커버한다. E2E 테스트 수를 최소화해야 유지보수 비용이 관리 가능하다.

다섯째, **Playwright의 auto-wait와 retry 메커니즘**을 활용한다. Playwright는 요소가 나타날 때까지 자동으로 대기하므로 `sleep()` 같은 하드코딩된 대기를 쓸 필요가 없다. CI에서는 `retries: 2`를 설정하여 일시적 환경 문제로 인한 flaky 테스트를 대응한다.