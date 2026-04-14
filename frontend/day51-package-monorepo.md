# Day 51: 도구 — 패키지 관리(npm/pnpm), 모노레포(Turborepo), ESLint, Prettier

## 핵심 질문
> **pnpm이 npm보다 디스크 효율적인 이유는?**
>
> npm은 각 프로젝트의 `node_modules`에 패키지를 **복사**하여 설치한다. 같은 패키지가 10개 프로젝트에 있으면 10번 복사된다. pnpm은 **콘텐츠 어드레서블 스토리지(Content-Addressable Store)**에 패키지를 한 번만 저장하고, 각 프로젝트의 `node_modules`에는 **하드 링크**로 연결한다. 동일 패키지는 디스크에 물리적으로 한 번만 존재하므로 디스크 사용량이 크게 줄어든다.

---

## 1. npm vs pnpm

### 1-1. npm의 플랫(Flat) 구조

```
node_modules/
├── react/           ← 직접 의존성
├── lodash/          ← A의 의존성이지만 최상위로 호이스팅됨
├── package-A/
└── package-B/
```

**문제: 팬텀 의존성 (Phantom Dependency)**

```json
// package.json에 lodash를 선언하지 않았지만...
{ "dependencies": { "package-A": "^1.0.0" } }
```

```js
// package-A가 lodash에 의존하므로 호이스팅되어 사용 가능 (위험!)
import _ from 'lodash'; // 동작하지만 package.json에 없음
// package-A가 lodash 의존성을 제거하면 갑자기 깨짐
```

### 1-2. pnpm의 콘텐츠 어드레서블 스토리지

```
~/.pnpm-store/              ← 글로벌 스토어 (패키지 한 번만 저장)
  v3/
    files/
      ab/cdef1234...        ← 파일 해시 기반 저장

프로젝트/node_modules/
├── .pnpm/                  ← 실제 패키지 (하드 링크)
│   ├── react@18.2.0/
│   │   └── node_modules/
│   │       └── react/      ← 글로벌 스토어로 하드 링크
│   └── package-A@1.0.0/
│       └── node_modules/
│           ├── package-A/  ← 하드 링크
│           └── lodash/     ← 심볼릭 링크 → .pnpm/lodash@4.17.21
├── react/                  ← 심볼릭 링크 → .pnpm/react@18.2.0
└── package-A/              ← 심볼릭 링크 → .pnpm/package-A@1.0.0
```

```js
// pnpm에서는 팬텀 의존성 불가능
import _ from 'lodash'; // ❌ 에러! package.json에 선언 안 됨
```

### 1-3. 비교표

| 항목 | npm | pnpm |
|------|-----|------|
| 저장 방식 | 프로젝트별 복사 | 글로벌 스토어 + 하드 링크 |
| node_modules 구조 | 플랫 (호이스팅) | 중첩 (심볼릭 링크) |
| 팬텀 의존성 | 허용 (위험) | 차단 (엄격) |
| 디스크 사용량 | 많음 | 적음 |
| 설치 속도 | 보통 | 빠름 (캐시 활용) |
| 모노레포 지원 | workspaces | workspaces (더 효율적) |

---

## 2. 모노레포 (Monorepo) — 개념 수준

### 2-1. 모노레포란?

```
monorepo/
├── apps/
│   ├── web/          ← 프론트엔드 앱
│   └── admin/        ← 어드민 앱
├── packages/
│   ├── ui/           ← 공유 UI 컴포넌트
│   ├── utils/        ← 공유 유틸리티
│   └── config/       ← 공유 설정 (ESLint, TS 등)
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

여러 프로젝트(패키지)를 **하나의 저장소**에서 관리하는 전략이다.

**장점:**
- 코드 공유 용이 (공통 컴포넌트, 유틸리티)
- 일관된 도구/설정 관리
- 원자적 변경 (여러 패키지를 한 커밋으로)

**단점:**
- 저장소 크기 증가
- 빌드/CI 복잡도 증가
- 도구 설정 학습 비용

### 2-2. Turborepo 기본

Turborepo는 모노레포의 빌드 시스템으로, **캐싱**과 **병렬 실행**으로 빌드 속도를 극대화한다.

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

```json
// turbo.json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "test": {
      "dependsOn": ["build"]
    }
  }
}
```

### 2-3. 캐싱

```bash
$ turbo build
# 첫 실행: 모든 패키지 빌드
# packages/ui: cache miss → 빌드 실행 (3.2s)
# apps/web:    cache miss → 빌드 실행 (8.1s)

$ turbo build
# 두 번째 실행: 변경 없으면 캐시 사용
# packages/ui: cache hit → 즉시 완료
# apps/web:    cache hit → 즉시 완료
```

- **로컬 캐시**: `.turbo/` 디렉토리에 빌드 결과 저장
- **리모트 캐시**: 팀원 간 캐시 공유 (Vercel Remote Cache)

### 2-4. 태스크 파이프라인

```
"build": { "dependsOn": ["^build"] }
```

`^` 접두사는 **의존하는 패키지의 build가 먼저 완료**되어야 함을 의미한다.

```
packages/utils (build) → packages/ui (build) → apps/web (build)
                                              → apps/admin (build)  ← 병렬 실행
```

---

## 3. ESLint

### 3-1. Flat Config (ESLint v9+)

```js
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactPlugin from 'eslint-plugin-react';

export default [
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    files: ['**/*.{ts,tsx}'],
    plugins: { react: reactPlugin },
    rules: {
      'no-unused-vars': 'off',
      '@typescript-eslint/no-unused-vars': 'error',
      'react/jsx-no-target-blank': 'error',
    },
    settings: { react: { version: 'detect' } },
  },
  { ignores: ['dist/', 'node_modules/'] },
];
```

### 3-2. 주요 플러그인

| 플러그인 | 역할 |
|----------|------|
| `@typescript-eslint` | TypeScript 린팅 |
| `eslint-plugin-react` | React 규칙 |
| `eslint-plugin-react-hooks` | Hooks 규칙 (의존성 배열 등) |
| `eslint-plugin-jsx-a11y` | 접근성 규칙 |
| `eslint-plugin-import` | import 순서, 경로 검증 |

---

## 4. Prettier

### 4-1. 설정

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100
}
```

### 4-2. ESLint 통합

ESLint와 Prettier의 규칙 충돌을 방지한다.

```js
// eslint.config.js
import prettier from 'eslint-config-prettier';

export default [
  // ... 다른 설정
  prettier, // 반드시 마지막에 배치 (ESLint 포매팅 규칙 비활성화)
];
```

```json
// package.json scripts
{
  "scripts": {
    "lint": "eslint . --fix",
    "format": "prettier --write ."
  }
}
```

> **역할 분리**: ESLint = 코드 품질(버그 방지), Prettier = 코드 포매팅(스타일 통일)

---

## 5. npm audit / Supply Chain 보안

### 5-1. 의존성 취약점 검사

```bash
# 취약점 검사
npm audit
pnpm audit

# 자동 수정 (가능한 경우)
npm audit fix
```

### 5-2. Supply Chain 공격 방지

| 위협 | 대응 |
|------|------|
| 타이포스쿼팅 (유사 패키지명) | 패키지명 정확히 확인 |
| 악성 postinstall 스크립트 | `--ignore-scripts` 옵션 사용 |
| 의존성 혼동 공격 | 프라이빗 레지스트리 스코프 설정 |
| 버전 고정 안 됨 | `package-lock.json` / `pnpm-lock.yaml` 커밋 |

```bash
# lockfile 기반 정확한 설치 (CI 환경)
npm ci          # npm
pnpm install --frozen-lockfile  # pnpm
```

```json
// .npmrc — 보안 강화
engine-strict=true
ignore-scripts=true
```

---

## 핵심 요약

```
패키지 관리:
  npm  = 플랫 구조, 팬텀 의존성 허용, 디스크 비효율
  pnpm = 콘텐츠 어드레서블 스토어 + 하드 링크, 팬텀 의존성 차단, 디스크 효율

모노레포:
  하나의 저장소에 여러 패키지 → 코드 공유 + 일관된 설정
  Turborepo = 캐싱 + 병렬 실행 + 태스크 파이프라인

코드 품질:
  ESLint = 코드 품질 (버그 방지) → flat config (v9+)
  Prettier = 코드 포매팅 (스타일 통일) → eslint-config-prettier로 충돌 방지

보안:
  npm audit + lockfile 커밋 + CI에서 --frozen-lockfile
```

---

## 면접 질문 & 답변

### Q1. 팬텀 의존성(Phantom Dependency)이란 무엇이고, pnpm은 이를 어떻게 방지하나요?

팬텀 의존성은 `package.json`에 직접 선언하지 않았지만 **호이스팅으로 인해 접근 가능한 패키지**를 말합니다. npm의 플랫 구조에서는 A 패키지가 의존하는 lodash가 `node_modules` 최상위로 호이스팅되어, 프로젝트에서 lodash를 선언하지 않았어도 `import _ from 'lodash'`가 동작합니다. A가 lodash 의존성을 제거하면 프로젝트가 갑자기 깨지는 위험이 있습니다.

pnpm은 **중첩된 심볼릭 링크 구조**로 이를 방지합니다. `node_modules` 최상위에는 `package.json`에 직접 선언한 패키지의 심볼릭 링크만 존재하고, 간접 의존성은 `.pnpm/` 내부에 격리됩니다. 따라서 선언하지 않은 패키지에 접근하면 모듈 해석 에러가 발생하여 팬텀 의존성을 원천 차단합니다.

### Q2. 모노레포에서 Turborepo의 캐싱은 어떻게 빌드 속도를 개선하나요?

Turborepo는 각 태스크의 **입력(소스 코드, 설정 파일)과 출력(빌드 결과물)**을 해시로 추적합니다. 태스크 실행 시 입력 해시가 이전과 동일하면 캐시에서 출력을 즉시 복원하여 실제 빌드를 건너뜁니다. 또한 `turbo.json`의 `dependsOn`으로 태스크 간 의존 관계를 정의하면, 의존성이 없는 태스크는 **병렬로 실행**합니다. 리모트 캐시를 설정하면 팀원 간, CI 환경 간 캐시를 공유하여 동일한 코드를 여러 번 빌드하지 않습니다. 이를 통해 변경되지 않은 패키지의 빌드를 완전히 생략할 수 있습니다.

### Q3. ESLint와 Prettier의 역할 차이와 함께 사용할 때 충돌을 방지하는 방법은?

**ESLint**는 코드 품질을 검사합니다. 미사용 변수, 잘못된 Hooks 사용, 접근성 위반 등 **버그를 방지하는 규칙**을 적용합니다. **Prettier**는 코드 포매팅을 담당합니다. 들여쓰기, 따옴표, 세미콜론 등 **코드 스타일을 통일**합니다.

두 도구 모두 포매팅 관련 규칙을 가지고 있어 충돌이 발생할 수 있습니다. 이를 방지하기 위해 `eslint-config-prettier`를 ESLint 설정의 **마지막에 배치**합니다. 이 설정은 Prettier와 충돌하는 ESLint의 포매팅 규칙을 비활성화하여, ESLint는 코드 품질만, Prettier는 포매팅만 담당하도록 역할을 분리합니다.

---

## 핵심 질문에 대한 답변

### pnpm이 npm보다 디스크 효율적인 이유

npm과 pnpm의 근본적 차이는 **패키지 저장 방식**에 있습니다.

**npm의 방식**: npm은 각 프로젝트의 `node_modules`에 패키지를 **복사**하여 설치합니다. 10개 프로젝트에서 react@18.2.0을 사용하면 동일한 파일이 디스크에 10번 복사됩니다. 또한 플랫(flat) 구조로 호이스팅하여 간접 의존성도 최상위에 배치하므로, `package.json`에 선언하지 않은 패키지에 접근할 수 있는 팬텀 의존성 문제가 발생합니다.

**pnpm의 방식**: pnpm은 **콘텐츠 어드레서블 스토리지(Content-Addressable Store)**를 사용합니다. 모든 패키지 파일은 글로벌 스토어(`~/.pnpm-store`)에 **파일 해시 기반으로 한 번만 저장**됩니다. 각 프로젝트의 `node_modules/.pnpm/` 디렉토리에는 글로벌 스토어로의 **하드 링크**가 생성됩니다. 하드 링크는 동일한 디스크 블록을 가리키므로 추가 디스크 공간을 차지하지 않습니다.

프로젝트의 `node_modules` 최상위에는 직접 의존성에 대한 **심볼릭 링크**만 존재하고, 각 패키지의 의존성은 `.pnpm/` 내부에서 심볼릭 링크로 연결됩니다. 이 중첩 구조 덕분에 `package.json`에 선언하지 않은 패키지에는 접근할 수 없어 팬텀 의존성이 원천 차단됩니다.

결과적으로 pnpm은 (1) 동일 패키지를 디스크에 한 번만 저장하여 **디스크 사용량을 크게 절감**하고, (2) 하드 링크로 연결하여 **설치 속도가 빠르며**, (3) 엄격한 의존성 구조로 **팬텀 의존성을 방지**합니다.