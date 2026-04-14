# Day 46: 복습 — Day 36~45

---

## 1. 1줄 요약 테이블

| Day | 주제 | 1줄 요약 |
|-----|------|----------|
| 36 | fetch 심화·AbortController | fetch는 HTTP 에러에서 reject하지 않으므로 `response.ok` 확인이 필수이고, AbortController로 타임아웃과 요청 취소를 구현한다 |
| 37 | 서버 상태 vs 클라이언트 상태 | 서버 상태는 캐싱·재검증·동기화가 핵심이고, 클라이언트 상태는 즉각적 UI 반영이 핵심이며, 두 상태를 분리 설계해야 한다 |
| 38 | Zustand·Jotai | Zustand는 스토어 기반 하향식(셀렉터 구독), Jotai는 아톰 기반 상향식(원자적 구독) 모델이다 |
| 39 | TanStack Query | queryKey 계층으로 캐시를 관리하고, stale/gcTime으로 재검증을 제어하며, 낙관적 업데이트로 UX를 개선한다 |
| 40 | SPA 라우팅·React Router | History API(`pushState`/`popstate`)로 페이지 리로드 없이 URL을 변경하고, View Transitions API로 전환 애니메이션을 구현한다 |
| 41 | Next.js SSR/SSG/ISR | SSR은 매 요청마다, SSG는 빌드 시, ISR은 주기적으로 HTML을 생성하며, 서버 컴포넌트는 JS 번들에 포함되지 않는다 |
| 42 | Next.js Server Actions·캐싱 | Server Actions로 API 라우트 없이 서버 함수를 호출하고, 4단계 캐싱(Memoization→Data→Route→Router)으로 성능을 최적화한다 |
| 43 | Core Web Vitals | LCP(로딩)·INP(응답성)·CLS(시각 안정성)를 측정하고, 각 지표별 구체적 개선 전략을 적용한다 |
| 44 | 코드 스플리팅·트리 쉐이킹 | lazy/Suspense로 라우트별 분할하고, 트리 쉐이킹은 ESM 정적 분석에 의존하며, 리스트 가상화로 대량 DOM을 최적화한다 |
| 45 | 이미지·폰트 최적화 | srcset/sizes로 반응형 이미지, AVIF/WebP 포맷 폴백, font-display/서브셋/프리로드로 폰트 로딩을 최적화한다 |

---

## 2. 개념 연결 지도

```
[fetch 심화 (Day36)] ─── AbortController, REST vs GraphQL
        │
        ▼
[상태 설계 (Day37)] ─── 서버 상태 vs 클라이언트 상태 분리
        │                       │
        ▼                       ▼
[Zustand·Jotai (Day38)]   [TanStack Query (Day39)]
  클라이언트 상태              서버 상태 캐싱
  스토어 vs 아톰               queryKey, stale/gc
        │                       │
        └───────┬───────────────┘
                ▼
[SPA 라우팅 (Day40)] ─── History API, React Router
        │
        ▼
[Next.js 기초 (Day41)] ─── SSR / SSG / ISR / 서버 컴포넌트
        │
        ▼
[Next.js 심화 (Day42)] ─── Server Actions, 스트리밍, 4단계 캐싱
        │                       │
        ▼                       ▼
[Core Web Vitals (Day43)] ─── LCP · INP · CLS
        │
        ├──→ [코드 스플리팅·트리 쉐이킹 (Day44)]
        │       lazy/Suspense, 리스트 가상화
        │
        └──→ [이미지·폰트 최적화 (Day45)]
                srcset/sizes, AVIF/WebP, font-display
```

---

## 3. 자가 점검 체크리스트

- [ ] fetch가 HTTP 4xx/5xx에서 reject하지 않는 이유와 올바른 에러 처리 패턴을 안다
- [ ] AbortController로 요청 취소와 타임아웃을 구현할 수 있다
- [ ] REST와 GraphQL의 차이(오버페칭/언더페칭)를 설명할 수 있다
- [ ] 서버 상태와 클라이언트 상태의 소유권·생명주기·동기화 차이를 비교할 수 있다
- [ ] Zustand의 스토어 생성과 셀렉터 기반 구독 패턴을 구현할 수 있다
- [ ] Jotai의 아톰 정의와 파생 아톰(derived atom) 패턴을 구현할 수 있다
- [ ] TanStack Query의 queryKey 계층 설계와 캐시 무효화 전략을 설명할 수 있다
- [ ] staleTime과 gcTime의 차이를 설명할 수 있다
- [ ] 낙관적 업데이트의 구현 흐름(onMutate→onError 롤백)을 설명할 수 있다
- [ ] `pushState`와 `replaceState`의 차이를 안다
- [ ] SSR, SSG, ISR의 HTML 생성 시점과 적합한 사용 사례를 구분할 수 있다
- [ ] 서버 컴포넌트와 클라이언트 컴포넌트의 제약 사항을 나열할 수 있다
- [ ] Server Actions의 `'use server'` 지시어와 동작 원리를 설명할 수 있다
- [ ] Next.js 4단계 캐싱(Request Memoization, Data Cache, Full Route Cache, Router Cache)을 구분할 수 있다
- [ ] LCP, INP, CLS 각 지표의 측정 대상과 좋음/나쁨 기준값을 안다
- [ ] LCP 개선 전략(이미지 최적화, 프리로드, TTFB 단축)을 나열할 수 있다
- [ ] `React.lazy` + `Suspense`로 코드 스플리팅을 구현할 수 있다
- [ ] 트리 쉐이킹이 ESM에서만 동작하는 이유를 설명할 수 있다
- [ ] 리스트 가상화의 원리(뷰포트 내 항목만 렌더링)를 설명할 수 있다
- [ ] `<picture>` + `<source>`로 이미지 포맷 폴백을 구현할 수 있다

---

## 4. 보충 학습 포인트

- **fetch ↔ TanStack Query 연결**: TanStack Query의 `queryFn`에서 fetch를 래핑하므로, fetch의 에러 처리 패턴이 그대로 적용됨
- **상태 분리 ↔ 아키텍처**: 서버 상태(TanStack Query)와 클라이언트 상태(Zustand/Jotai)를 분리하면 캐싱·동기화 로직이 단순해짐
- **SPA 라우팅 ↔ Next.js**: React Router는 클라이언트 라우팅, Next.js App Router는 서버 중심 라우팅. 서버 컴포넌트와의 통합이 핵심 차이
- **Next.js 캐싱 ↔ Core Web Vitals**: SSG/ISR로 TTFB를 단축하면 LCP가 개선되고, 스트리밍 SSR로 초기 바이트 전달이 빨라짐
- **코드 스플리팅 ↔ LCP/INP**: 초기 번들 크기를 줄이면 LCP가 개선되고, 메인 스레드 부하 감소로 INP도 개선됨
- **이미지 최적화 ↔ CLS**: 이미지에 width/height를 명시하지 않으면 로딩 후 레이아웃 이동(CLS)이 발생

---

## 5. 미니 퀴즈 (10문제)

**Q1.** fetch로 POST 요청 시 `response.ok`가 `false`인 경우, catch 블록에 도달하는가?

**Q2.** AbortController로 요청을 취소하면 어떤 에러가 발생하는가?

**Q3.** Zustand에서 셀렉터를 사용하는 이유는?
```ts
const count = useStore(state => state.count);
```

**Q4.** TanStack Query에서 `staleTime: Infinity`로 설정하면 어떤 동작이 달라지는가?

**Q5.** `history.pushState`와 `history.replaceState`의 뒤로가기 동작 차이는?

**Q6.** Next.js에서 서버 컴포넌트가 `useState`를 사용할 수 없는 이유는?

**Q7.** Next.js의 `revalidatePath`와 `revalidateTag`의 차이는?

**Q8.** INP가 FID를 대체한 이유는?

**Q9.** 트리 쉐이킹이 CJS 모듈에서 동작하지 않는 이유는?

**Q10.** 다음 중 CLS를 악화시키는 패턴은?
```
A) <img src="photo.jpg" width="800" height="600">
B) 웹폰트 로딩 후 font-display: swap으로 텍스트 크기 변경
C) <img src="photo.jpg" loading="lazy">에 width/height 명시
```

---

### 정답

**A1.** 아니다. fetch는 네트워크 에러(연결 실패)에서만 reject한다. HTTP 4xx/5xx는 정상 응답으로 취급되므로 `response.ok`를 직접 확인해야 한다.

**A2.** `AbortError`라는 이름의 `DOMException`이 발생한다. catch에서 `error.name === 'AbortError'`로 취소와 다른 에러를 구분할 수 있다.

**A3.** 스토어 전체가 아닌 필요한 상태 조각만 구독하여, 관련 없는 상태 변경 시 불필요한 리렌더링을 방지하기 위해서다.

**A4.** 데이터가 절대 stale 상태가 되지 않으므로, 윈도우 포커스·컴포넌트 마운트 시 자동 재요청(refetch)이 발생하지 않는다. 수동으로 `invalidateQueries`를 호출해야 갱신된다.

**A5.** `pushState`는 히스토리 스택에 새 항목을 추가하므로 뒤로가기가 가능하고, `replaceState`는 현재 항목을 교체하므로 뒤로가기 스택에 추가되지 않는다.

**A6.** 서버 컴포넌트는 서버에서 한 번만 실행되고 JS 번들에 포함되지 않으므로, 브라우저에서 상태를 유지하고 리렌더링하는 useState/useEffect를 사용할 수 없다.

**A7.** `revalidatePath`는 특정 경로의 캐시를 무효화하고, `revalidateTag`는 fetch에 부여한 태그 기반으로 관련 캐시를 일괄 무효화한다. 태그 기반이 더 세밀한 제어가 가능하다.

**A8.** FID는 첫 번째 입력의 지연만 측정하여 페이지 전체 응답성을 대표하지 못했다. INP는 페이지 생명주기 동안 모든 상호작용의 지연을 측정하여 가장 느린 응답을 지표로 삼는다.

**A9.** CJS의 `require()`는 런타임에 동적으로 실행되는 함수이므로, 빌드 타임에 어떤 코드가 사용되는지 정적 분석이 불가능하다. ESM의 `import`는 정적 선언이라 사용하지 않는 export를 안전하게 제거할 수 있다.

**A10.** B — `font-display: swap`은 시스템 폰트로 먼저 렌더링한 후 웹폰트로 교체하는데, 폰트 크기 차이로 레이아웃 이동이 발생할 수 있다. `size-adjust`나 폰트 메트릭 오버라이드로 완화한다. A와 C는 크기가 명시되어 있어 CLS에 영향을 주지 않는다.
