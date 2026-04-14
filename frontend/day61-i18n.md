# Day 61 - i18n: 국제화(i18n), RTL, 날짜/숫자 포맷, 다국어 라우팅

## Core Question
> **i18n 설계 시 번역 키 관리와 누락 방지 전략은?**

번역 키는 `namespace.section.element.state` 형태의 계층적 네이밍 규칙을 사용하고, CI 파이프라인에서 기준 언어(예: en) 대비 모든 타겟 언어의 키 존재 여부를 자동 검증한다. `i18next`의 `saveMissing` 옵션과 `missingKeyHandler`로 런타임 누락을 감지하며, TypeScript 타입 생성을 통해 컴파일 타임에 잘못된 키 참조를 차단한다.

---

## 1. i18n vs l10n 개념

| 구분 | i18n (Internationalization) | l10n (Localization) |
|------|---------------------------|---------------------|
| 의미 | 다국어 지원이 가능한 **구조** 설계 | 특정 로케일에 맞게 **콘텐츠** 적용 |
| 범위 | 코드 아키텍처, 포맷 추상화 | 번역, 날짜/통화 형식, 이미지 교체 |
| 시점 | 개발 초기 | 개발 이후 지속적 |
| 예시 | `t('greeting')` 함수 사용 | `greeting = "안녕하세요"` 번역 제공 |

핵심 원칙: 하드코딩된 문자열을 제거하고, 모든 사용자 노출 텍스트를 키 기반으로 추상화한다.

---

## 2. react-i18next

### 2.1 설정

```ts
// i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import Backend from 'i18next-http-backend';
import LanguageDetector from 'i18next-browser-languagedetector';

i18n
  .use(Backend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'ko',
    ns: ['common', 'auth', 'dashboard'],
    defaultNS: 'common',
    interpolation: { escapeValue: false },
    saveMissing: true, // 누락 키 감지
    missingKeyHandler: (lngs, ns, key) => {
      console.warn(`[i18n] Missing: ${ns}:${key}`);
    },
  });

export default i18n;
```

### 2.2 번역 파일 구조

```
public/locales/
  ko/
    common.json
    auth.json
  en/
    common.json
    auth.json
```

```json
// ko/common.json
{
  "greeting": "안녕하세요, {{name}}님",
  "items_count_one": "{{count}}개 항목",
  "items_count_other": "{{count}}개 항목"
}
```

### 2.3 useTranslation 훅

```tsx
import { useTranslation } from 'react-i18next';

function Header() {
  const { t, i18n } = useTranslation(); // defaultNS 사용

  return (
    <div>
      <p>{t('greeting', { name: '지수' })}</p>
      <p>{t('items_count', { count: 5 })}</p>
      <button onClick={() => i18n.changeLanguage('en')}>EN</button>
    </div>
  );
}
```

### 2.4 Trans 컴포넌트 (JSX 보간)

번역 문자열 안에 JSX 요소를 삽입해야 할 때 사용한다.

```json
{ "terms": "<0>이용약관</0>에 동의합니다" }
```

```tsx
import { Trans } from 'react-i18next';

function Agreement() {
  return (
    <Trans i18nKey="terms">
      <a href="/terms">이용약관</a>에 동의합니다
    </Trans>
  );
}
```

### 2.5 네임스페이스

```tsx
// auth 네임스페이스 명시 로드
const { t } = useTranslation('auth');
// 다중 네임스페이스
const { t } = useTranslation(['auth', 'common']);
// 사용 시 네임스페이스 지정
t('auth:login.title');
```

### 2.6 복수형 (Plurals)

i18next는 CLDR 복수형 규칙을 따른다.

```json
// en/common.json
{
  "message_zero": "No messages",
  "message_one": "{{count}} message",
  "message_other": "{{count}} messages"
}
```

```tsx
t('message', { count: 0 }); // "No messages"
t('message', { count: 1 }); // "1 message"
t('message', { count: 5 }); // "5 messages"
```

> ※ 한국어는 CLDR 규칙상 복수형 구분이 없다 (항상 other만 사용). 영어는 one/other, 아랍어는 zero/one/two/few/many/other로 구분된다.

---

## 3. RTL (Right-to-Left) 지원

### 3.1 dir 속성 설정

```tsx
useEffect(() => {
  const dir = i18n.dir(i18n.language); // 'ltr' | 'rtl'
  document.documentElement.dir = dir;
  document.documentElement.lang = i18n.language;
}, [i18n.language]);
```

### 3.2 CSS Logical Properties

물리적 방향(left/right) 대신 논리적 방향을 사용하면 RTL 자동 대응된다.

| 물리적 속성 | 논리적 속성 |
|------------|------------|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `text-align: left` | `text-align: start` |
| `float: left` | `float: inline-start` |
| `border-left` | `border-inline-start` |
| `left: 0` | `inset-inline-start: 0` |

```css
/* ❌ RTL에서 깨짐 */
.sidebar { margin-left: 16px; padding-right: 24px; }

/* ✅ RTL 자동 대응 */
.sidebar { margin-inline-start: 16px; padding-inline-end: 24px; }
```

### 3.3 양방향 레이아웃 주의사항

```css
/* Flexbox: row은 dir에 따라 자동 반전됨 */
.container { display: flex; gap: 1rem; }

/* 아이콘 방향 반전이 필요한 경우 */
[dir='rtl'] .icon-arrow { transform: scaleX(-1); }
```

---

## 4. 날짜/숫자 포맷 — Intl API

### 4.1 Intl.DateTimeFormat

```ts
const date = new Date('2025-07-10');

new Intl.DateTimeFormat('ko-KR', {
  year: 'numeric', month: 'long', day: 'numeric'
}).format(date);
// "2025년 7월 10일"

new Intl.DateTimeFormat('en-US', {
  dateStyle: 'full'
}).format(date);
// "Thursday, July 10, 2025"
```

### 4.2 Intl.NumberFormat

```ts
// 통화
new Intl.NumberFormat('ko-KR', {
  style: 'currency', currency: 'KRW'
}).format(1500000);
// "₩1,500,000"

// 퍼센트
new Intl.NumberFormat('ko-KR', {
  style: 'percent', minimumFractionDigits: 1
}).format(0.856);
// "85.6%"

// 단위
new Intl.NumberFormat('ko-KR', {
  style: 'unit', unit: 'kilometer-per-hour'
}).format(120);
// "시속 120km"
```

### 4.3 Intl.RelativeTimeFormat

```ts
const rtf = new Intl.RelativeTimeFormat('ko', { numeric: 'auto' });

rtf.format(-1, 'day');   // "어제"
rtf.format(3, 'hour');   // "3시간 후"
rtf.format(-2, 'month'); // "2개월 전"
```

---

## 5. 다국어 라우팅

### 5.1 URL 전략 비교

| 전략 | 예시 | 장점 | 단점 |
|------|------|------|------|
| 서브패스 | `/ko/about`, `/en/about` | SEO 우수, 단일 도메인 | 라우팅 복잡도 증가 |
| 서브도메인 | `ko.example.com` | 독립 배포 가능 | DNS/인증서 관리 |
| 쿼리 파라미터 | `/about?lang=ko` | 구현 간단 | SEO 불리 |
| 도메인 | `example.kr`, `example.com` | 지역별 최적화 | 비용, 관리 부담 |

서브패스 방식이 가장 보편적이며 SEO와 관리 측면에서 균형이 좋다.

### 5.2 Next.js i18n 라우팅

```ts
// next.config.ts
const nextConfig = {
  i18n: {
    locales: ['ko', 'en', 'ja'],
    defaultLocale: 'ko',
    localeDetection: true,
  },
};
export default nextConfig;
```

```tsx
// pages/about.tsx — 자동으로 /ko/about, /en/about 생성
import { useRouter } from 'next/router';

export default function About() {
  const { locale, locales, push } = useRouter();

  const switchLang = (lng: string) => push('/about', '/about', { locale: lng });

  return (
    <div>
      <p>현재 언어: {locale}</p>
      {locales?.map((lng) => (
        <button key={lng} onClick={() => switchLang(lng)}>{lng}</button>
      ))}
    </div>
  );
}
```

### 5.3 언어 감지 우선순위

```
1. URL 경로/파라미터 (명시적 선택)
2. 쿠키 (이전 선택 기억)
3. Accept-Language 헤더 (브라우저 설정)
4. navigator.language (클라이언트 감지)
5. fallbackLng (기본값)
```

---

## 6. 번역 키 관리 전략

### 6.1 네이밍 규칙

```
namespace.section.element.state

예시:
auth.login.button.submit      → "로그인"
auth.login.error.invalidEmail  → "올바른 이메일을 입력하세요"
dashboard.chart.title          → "월별 매출"
common.action.save             → "저장"
common.action.cancel           → "취소"
```

규칙:
- 소문자 + camelCase
- 공통 요소는 `common` 네임스페이스로 분리
- UI 위치 기반 계층 구조 유지

### 6.2 누락 방지 — CI 검증 스크립트

```ts
// scripts/check-i18n.ts
import fs from 'fs';
import path from 'path';

const BASE_LANG = 'ko';
const LOCALES_DIR = 'public/locales';
const langs = fs.readdirSync(LOCALES_DIR).filter((d) => d !== BASE_LANG);

const baseFiles = fs.readdirSync(path.join(LOCALES_DIR, BASE_LANG));
let hasError = false;

for (const file of baseFiles) {
  const baseKeys = Object.keys(
    JSON.parse(fs.readFileSync(path.join(LOCALES_DIR, BASE_LANG, file), 'utf-8'))
  );

  for (const lang of langs) {
    const targetPath = path.join(LOCALES_DIR, lang, file);
    if (!fs.existsSync(targetPath)) {
      console.error(`❌ Missing file: ${lang}/${file}`);
      hasError = true;
      continue;
    }
    const targetKeys = Object.keys(JSON.parse(fs.readFileSync(targetPath, 'utf-8')));
    const missing = baseKeys.filter((k) => !targetKeys.includes(k));
    if (missing.length) {
      console.error(`❌ ${lang}/${file} missing keys:`, missing);
      hasError = true;
    }
  }
}

process.exit(hasError ? 1 : 0);
```

### 6.3 TypeScript 타입 안전성

```ts
// i18next.d.ts
import 'i18next';
import common from '../public/locales/ko/common.json';
import auth from '../public/locales/ko/auth.json';

declare module 'i18next' {
  interface CustomTypeOptions {
    defaultNS: 'common';
    resources: {
      common: typeof common;
      auth: typeof auth;
    };
  }
}
```

이 설정 후 `t('존재하지않는키')`는 TypeScript 컴파일 에러를 발생시킨다.

---

## 7. 체크리스트

- [ ] 모든 사용자 노출 문자열이 `t()` 함수로 래핑되어 있는가
- [ ] CSS에서 물리적 방향 속성 대신 논리적 속성을 사용하는가
- [ ] 날짜/숫자 포맷에 `Intl` API를 사용하는가
- [ ] 번역 키 누락 검증이 CI에 포함되어 있는가
- [ ] TypeScript 타입으로 번역 키 자동완성이 동작하는가
- [ ] 언어 전환 시 URL이 올바르게 변경되는가
- [ ] `<html lang>`, `<html dir>` 속성이 동적으로 설정되는가

---

## 참고

- PWA / Web Push 관련 내용은 **Day 48 심화**를 참고
- [react-i18next 공식 문서](https://react.i18next.com/)
- [MDN Intl API](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Intl)
- [CSS Logical Properties (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)

---

## 면접 질문 & 답변

### Q1. react-i18next에서 네임스페이스를 나누는 이유와 기준은?

네임스페이스는 번역 파일을 기능 단위로 분리하여 초기 로딩 시 필요한 번역만 불러오게 한다. `common`(공통 버튼, 에러 메시지), `auth`(로그인/회원가입), `dashboard`(대시보드 전용) 등으로 나누면, 로그인 페이지에서 대시보드 번역을 불필요하게 로드하지 않는다. `i18next-http-backend`와 함께 사용하면 네임스페이스별 지연 로딩이 가능하여 번들 크기를 줄일 수 있다. 기준은 feature-based 구조와 일치시키는 것이 관리하기 편하다.

### Q2. RTL(Right-to-Left) 언어를 지원할 때 CSS에서 가장 중요한 변경 사항은?

`margin-left`, `padding-right` 같은 물리적 방향 속성을 `margin-inline-start`, `padding-inline-end` 같은 CSS Logical Properties로 교체하는 것이다. 논리적 속성은 `dir="rtl"` 설정에 따라 자동으로 방향이 반전되므로 별도의 RTL 스타일시트가 필요 없다. Flexbox의 `row` 방향도 `dir`에 따라 자동 반전된다. 방향성이 있는 아이콘(화살표 등)은 `[dir='rtl'] .icon { transform: scaleX(-1) }`로 수동 반전이 필요하다.

### Q3. Intl API를 직접 사용하는 것과 moment.js/day.js 같은 라이브러리를 사용하는 것의 차이는?

`Intl.DateTimeFormat`, `Intl.NumberFormat`은 브라우저 내장 API로 추가 번들 크기가 0이고, 로케일별 포맷 규칙을 OS 수준에서 제공하므로 정확하다. moment.js는 300KB 이상으로 무겁고 더 이상 유지보수되지 않는다. day.js는 2KB로 가볍지만 여전히 외부 의존성이다. 단순 날짜/숫자 포맷은 Intl API로 충분하고, 날짜 연산(더하기, 빼기, 비교)이 필요하면 day.js나 date-fns를 보조적으로 사용하는 것이 최적이다.

---

## 핵심 질문에 대한 답변

> **i18n 설계 시 번역 키 관리와 누락 방지 전략**

번역 키 관리와 누락 방지는 네이밍 규칙, 런타임 감지, 빌드 타임 검증, 타입 안전성 네 가지 계층으로 접근한다.

**네이밍 규칙**은 `namespace.section.element.state` 형태의 계층적 구조를 사용한다. 예를 들어 `auth.login.button.submit`, `common.action.cancel`처럼 UI 위치 기반으로 키를 구성하면 키의 용도를 이름만으로 파악할 수 있고, 중복이나 충돌을 방지할 수 있다.

**런타임 감지**는 i18next의 `saveMissing: true`와 `missingKeyHandler`를 설정하여 개발 중 누락된 키를 콘솔에 경고로 출력한다. 개발 서버에서 페이지를 탐색하면서 누락 키를 실시간으로 발견할 수 있다.

**빌드 타임 검증**은 CI 파이프라인에서 기준 언어(예: ko)의 모든 키가 타겟 언어(en, ja 등)에도 존재하는지 자동으로 검사하는 스크립트를 실행한다. 키가 누락되면 CI가 실패하여 번역 누락이 프로덕션에 배포되는 것을 차단한다.

**타입 안전성**은 TypeScript의 `CustomTypeOptions`에 번역 JSON 파일의 타입을 등록하여, `t('존재하지않는키')`를 작성하면 컴파일 에러가 발생하게 한다. IDE에서 번역 키 자동완성도 지원되어 오타로 인한 누락을 원천 차단한다.

이 네 계층을 조합하면 개발 → 빌드 → 배포 전 과정에서 번역 누락을 방지할 수 있다.