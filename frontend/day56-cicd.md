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

---

## 면접 질문 & 답변

### Q1. GitHub Actions에서 Job과 Step의 차이, 그리고 병렬 실행은 어떻게 구성하는가?

Job은 독립된 러너(가상 머신)에서 실행되는 단위로, 기본적으로 병렬 실행된다. Step은 하나의 Job 내에서 순차적으로 실행되는 단위다. lint, typecheck, test를 각각 별도 Job으로 정의하면 병렬로 실행되어 전체 CI 시간이 단축된다. `needs: [lint, typecheck, test]`를 build Job에 설정하면 세 Job이 모두 성공한 후에만 build가 실행된다. `concurrency` 설정으로 같은 브랜치의 이전 실행을 자동 취소하여 리소스 낭비를 방지한다.

### Q2. 프론트엔드 배포 시 Vercel과 Netlify 중 어떤 기준으로 선택하는가?

Next.js를 사용한다면 Vercel이 최적이다. Vercel은 Next.js 제작사가 운영하므로 서버 컴포넌트, ISR, Edge Runtime 등 최신 기능을 가장 먼저 지원한다. 정적 사이트나 SPA라면 둘 다 큰 차이가 없다. Netlify는 Forms, Identity 같은 내장 서비스가 풍부하고, Netlify Functions로 서버리스 백엔드를 쉽게 추가할 수 있다. 두 플랫폼 모두 PR마다 자동 프리뷰 URL을 생성하여 코드 리뷰 시 실제 동작을 확인할 수 있다.

### Q3. 프론트엔드에서 환경변수를 관리할 때 주의할 점은?

`VITE_` 접두사가 붙은 환경변수는 빌드 시 클라이언트 번들에 포함되어 브라우저에서 누구나 볼 수 있다. 따라서 API 시크릿 키, DB 비밀번호 같은 민감 정보는 절대 `VITE_` 접두사로 넣으면 안 된다. 환경별(staging, production) 변수는 GitHub Environments로 분리하고, 시크릿은 GitHub Secrets에 저장하여 워크플로우에서만 참조한다. 공개 가능한 값(API URL, GA ID)만 `VITE_` 접두사로 사용한다.

---

## 핵심 질문에 대한 답변

> **프론트엔드 CI/CD 파이프라인 필수 단계**

프론트엔드 CI/CD 파이프라인은 다음 단계를 순서대로 포함해야 한다.

**1단계: 린트(Lint)** — ESLint로 코드 품질과 일관성을 검사하고, Prettier로 포맷을 확인한다. 가장 빠르게 실행되므로 첫 번째 관문으로 배치하여 명백한 문제를 즉시 차단한다.

**2단계: 타입 체크(Type Check)** — `tsc --noEmit`으로 TypeScript 타입 오류를 검증한다. 런타임에 발견하면 비용이 큰 타입 관련 버그를 빌드 전에 잡는다.

**3단계: 테스트(Test)** — Vitest로 단위/통합 테스트를 실행하고 커버리지를 수집한다. 린트와 타입 체크와 병렬로 실행하여 CI 시간을 단축한다.

**4단계: 빌드(Build)** — 위 세 단계가 모두 통과한 후 프로덕션 빌드를 수행한다. 빌드 실패는 배포 불가를 의미하므로 반드시 검증해야 한다. 번들 사이즈 체크도 이 단계에서 수행한다.

**5단계: 프리뷰 배포(Preview)** — PR 단위로 프리뷰 URL을 생성하여 코드 리뷰어가 실제 동작을 확인할 수 있게 한다. Vercel/Netlify가 자동으로 제공한다.

**6단계: 프로덕션 배포(Deploy)** — main 브랜치 머지 시 자동으로 프로덕션에 배포한다. E2E 테스트를 배포 전에 실행하고, 배포 완료 후 슬랙 알림을 보낸다.

각 단계가 실패하면 이후 단계를 실행하지 않아 빠른 피드백과 안전한 배포를 보장한다. `concurrency` 설정으로 같은 브랜치의 중복 실행을 방지하고, 캐싱으로 npm 의존성 설치 시간을 절약하는 것도 중요하다.