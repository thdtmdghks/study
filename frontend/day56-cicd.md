# Day 56: CI/CD — GitHub Actions, 린트/테스트/배포 자동화

## 핵심 질문
> 프론트엔드 CI/CD 파이프라인에 포함되어야 할 필수 단계는?

```
린트(Lint) → 타입 체크(Type Check) → 테스트(Test) → 빌드(Build) → 프리뷰 배포(Preview) → 프로덕션 배포(Deploy)
```

각 단계가 실패하면 이후 단계를 실행하지 않아 빠른 피드백과 안전한 배포를 보장한다.

---

## 1. GitHub Actions 기본 개념

### 1-1. 핵심 용어

| 용어 | 설명 |
|------|------|
| Workflow | `.github/workflows/*.yml`에 정의된 자동화 프로세스 |
| Trigger (on) | 워크플로우를 실행하는 이벤트 (push, PR 등) |
| Job | 워크플로우 내 독립 실행 단위 (병렬 가능) |
| Step | Job 내 순차 실행 단위 |
| Action | 재사용 가능한 단위 작업 (`uses:`) |
| Runner | 워크플로우를 실행하는 서버 환경 |

### 1-2. 워크플로우 문법

```yaml
# .github/workflows/ci.yml
name: CI                          # 워크플로우 이름

on:                               # 트리거
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:                             # 잡 정의
  build:                          # 잡 이름
    runs-on: ubuntu-latest        # 러너 환경
    steps:                        # 스텝 목록
      - uses: actions/checkout@v4 # 액션 사용
      - name: Node 설정            # 스텝 이름
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci               # 쉘 명령 실행
```

### 1-3. 주요 트리거

```yaml
on:
  push:
    branches: [main, develop]
    paths:
      - 'src/**'                  # src 변경 시에만 실행
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 9 * * 1'          # 매주 월요일 9시 (UTC)
  workflow_dispatch:               # 수동 실행 버튼
```

### 1-4. 캐싱

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'npm'                  # npm 캐시 자동 관리

# 또는 수동 캐시 설정
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

---

## 2. 프론트엔드 CI 파이프라인

### 2-1. 전체 CI 워크플로우

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true        # 같은 브랜치의 이전 실행 취소

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/

  build:
    runs-on: ubuntu-latest
    needs: [lint, typecheck, test]  # 이전 잡 모두 성공해야 실행
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
```

### 파이프라인 흐름

```
┌──────┐  ┌───────────┐  ┌──────┐
│ Lint │  │ TypeCheck  │  │ Test │    ← 병렬 실행
└──┬───┘  └─────┬─────┘  └──┬───┘
   │            │            │
   └────────────┼────────────┘
                │
          ┌─────▼─────┐
          │   Build    │              ← 모두 성공 시
          └─────┬─────┘
                │
          ┌─────▼─────┐
          │  Deploy    │              ← main 브랜치만
          └───────────┘
```

### 2-2. E2E 테스트 잡 추가

```yaml
  e2e:
    runs-on: ubuntu-latest
    needs: [build]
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

## 3. CD — 배포 자동화

### 3-1. Vercel 배포

Vercel은 GitHub 연동 시 자동으로 CI/CD를 제공한다.

```bash
npm install -D vercel
```

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

**Vercel 자동 프리뷰**: PR을 열면 자동으로 프리뷰 URL이 생성되어 코드 리뷰 시 실제 동작을 확인할 수 있다.

### 3-2. Netlify 배포

```yaml
# .github/workflows/deploy-netlify.yml
name: Deploy to Netlify

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: nwtgck/actions-netlify@v3
        with:
          publish-dir: './dist'
          production-branch: main
          deploy-message: 'Deploy from GitHub Actions'
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

### 3-3. Vercel vs Netlify 비교

| 항목 | Vercel | Netlify |
|------|--------|---------|
| Next.js 지원 | 최적 (공식) | 지원 (어댑터 필요) |
| 서버리스 함수 | Edge + Serverless | Netlify Functions |
| 프리뷰 배포 | 자동 | 자동 |
| 빌드 시간 | 빠름 | 보통 |
| 무료 플랜 | 넉넉함 | 넉넉함 |

---

## 4. 환경변수 관리

### 4-1. GitHub Secrets 설정

```yaml
# 시크릿 사용
env:
  API_URL: ${{ secrets.API_URL }}
  SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
```

### 4-2. 환경별 변수 분리

```yaml
jobs:
  deploy-staging:
    environment: staging           # GitHub Environment 사용
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
        env:
          VITE_API_URL: ${{ vars.API_URL }}

  deploy-production:
    environment: production
    needs: [deploy-staging]
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
        env:
          VITE_API_URL: ${{ vars.API_URL }}
```

### 4-3. 프론트엔드 환경변수 주의사항

```bash
# .env.production
VITE_API_URL=https://api.example.com
VITE_GA_ID=G-XXXXXXXXXX

# ⚠️ 주의: VITE_ 접두사가 붙은 변수는 클라이언트 번들에 포함됨
# 절대 시크릿 키를 VITE_ 접두사로 넣지 말 것
```

```typescript
// 빌드 타임에 치환됨
const apiUrl = import.meta.env.VITE_API_URL;
```

---

## 5. 실전 팁

### 5-1. PR 체크 필수화

GitHub 저장소 Settings → Branches → Branch protection rules:
- `Require status checks to pass before merging` 활성화
- `lint`, `typecheck`, `test`, `build` 잡을 필수 체크로 등록

### 5-2. 의존성 자동 업데이트

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: 'npm'
    directory: '/'
    schedule:
      interval: 'weekly'
    open-pull-requests-limit: 10
```

### 5-3. 빌드 캐시 최적화

```yaml
# Turborepo 캐시 (모노레포)
- uses: actions/cache@v4
  with:
    path: .turbo
    key: ${{ runner.os }}-turbo-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-turbo-
```

### 5-4. 슬랙 알림

```yaml
- uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: '배포가 완료되었습니다 🚀'
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
  if: always()
```

---

## 6. 전체 파이프라인 체크리스트

```
CI (모든 PR)
  □ 린트 (ESLint)
  □ 포맷 검사 (Prettier --check)
  □ 타입 체크 (tsc --noEmit)
  □ 단위/통합 테스트 (Vitest)
  □ 빌드 검증
  □ 번들 사이즈 체크

CD (main 머지 시)
  □ E2E 테스트 (Playwright)
  □ 스테이징 배포
  □ 프로덕션 배포
  □ 배포 알림
```

---

## 핵심 요약

| 개념 | 핵심 포인트 |
|------|-----------|
| GitHub Actions | 워크플로우 → 잡(병렬) → 스텝(순차) 구조 |
| CI 파이프라인 | 린트 → 타입체크 → 테스트 → 빌드 (병렬 + 의존성) |
| 캐싱 | `actions/cache` 또는 `setup-node`의 cache 옵션 |
| CD | Vercel/Netlify 자동 배포 + 프리뷰 URL |
| 환경변수 | GitHub Secrets/Environments로 관리, `VITE_` 접두사 주의 |
| 안정성 | `concurrency`로 중복 실행 방지, `needs`로 의존성 관리 |
