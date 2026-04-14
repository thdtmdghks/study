# Day 11 - 복습: Day 1~10 복습 및 정리

## 1. 복습 가이드: Day 1~10 핵심 개념 1줄 요약

| Day | 주제 | 핵심 1줄 요약 |
|-----|------|---------------|
| 1 | HTML 시맨틱 태그 | `<header>`, `<main>`, `<section>` 등 의미 있는 태그로 문서 구조를 명확히 전달한다. |
| 2 | HTML 접근성(a11y) | ARIA 속성, alt 텍스트, 키보드 내비게이션으로 모든 사용자가 콘텐츠에 접근할 수 있게 한다. |
| 3 | CSS Box Model | 모든 요소는 content → padding → border → margin 순으로 구성된 박스이다. |
| 4 | CSS Flexbox & Grid | Flexbox는 1차원, Grid는 2차원 레이아웃 — 용도에 따라 조합하여 사용한다. |
| 5 | 반응형 디자인 | 미디어 쿼리 + 상대 단위(%, rem, vw)로 다양한 화면 크기에 대응한다. |
| 6 | CSS 애니메이션 | `transition`은 상태 변화, `@keyframes` + `animation`은 복잡한 동작을 정의한다. |
| 7 | JS 실행 컨텍스트 & 클로저 | 실행 컨텍스트가 스코프 체인을 형성하고, 클로저는 외부 변수를 기억하는 함수다. |
| 8 | this 바인딩 & 프로토타입 | this는 호출 방식에 따라 결정되고, 프로토타입 체인으로 상속을 구현한다. |
| 9 | 이벤트 루프 | 콜 스택 → 마이크로태스크(Promise) → 매크로태스크(setTimeout) 순으로 실행된다. |
| 10 | Promise & async/await | Promise로 비동기를 체이닝하고, async/await로 동기적 흐름으로 작성한다. |

---

## 2. 핵심 개념 연결 지도

```
HTML 구조 (Day 1-2)
├── 시맨틱 태그 → 접근성 향상 → SEO 최적화
│
CSS 스타일링 (Day 3-6)
├── Box Model → Flexbox / Grid (레이아웃 기초)
├── Flexbox(1D) ↔ Grid(2D) → 반응형 디자인과 결합
├── 반응형 → 미디어 쿼리 + 유동 단위
└── 애니메이션 → transition(간단) / keyframes(복잡)
│
JavaScript 동작 (Day 7-10)
├── 실행 컨텍스트 → 스코프 체인 → 클로저
├── this 바인딩 → 프로토타입 체인 → 상속
├── 이벤트 루프 → 비동기 처리
└── Promise → async/await → 비동기 흐름 제어
```

> 연결 포인트: HTML 구조 위에 CSS 레이아웃을 입히고, JavaScript가 동적 동작을 제어한다.

---

## 3. 자가 점검 체크리스트

### HTML (Day 1-2)
- [ ] `<div>` 남용 없이 시맨틱 태그로 페이지를 구성할 수 있다
- [ ] `<img>`에 적절한 alt 텍스트를 작성할 수 있다
- [ ] ARIA role과 속성의 용도를 설명할 수 있다

### CSS (Day 3-6)
- [ ] `box-sizing: border-box`가 왜 필요한지 설명할 수 있다
- [ ] Flexbox로 수평·수직 가운데 정렬을 구현할 수 있다
- [ ] Grid로 2행 3열 레이아웃을 만들 수 있다
- [ ] 모바일 우선(mobile-first) 미디어 쿼리를 작성할 수 있다
- [ ] `transition`과 `animation`의 차이를 설명할 수 있다

### JavaScript (Day 8-10)
- [ ] 실행 컨텍스트 생성 과정(생성 단계 → 실행 단계)을 설명할 수 있다
- [ ] 호출 방식별 this 값을 정확히 예측할 수 있다
- [ ] `setTimeout`, `Promise`, 동기 코드의 실행 순서를 맞출 수 있다

---

## 4. 보충 학습 포인트

| 영역 | 보충 포인트 | 학습 팁 |
|------|------------|---------|
| HTML | `<article>` vs `<section>` 구분 | 독립 배포 가능 → article, 주제별 그룹 → section |
| CSS | `margin` 병합(collapsing) | 인접 형제·부모-자식 간 상하 마진이 겹치는 현상 직접 실험 |
| Flexbox | `flex: 1`의 의미 | `flex-grow:1 flex-shrink:1 flex-basis:0%`의 축약 |
| Grid | `fr` 단위와 `minmax()` | 남은 공간 비율 배분, 최소·최대 크기 제한 |
| 반응형 | `rem` vs `em` 차이 | rem은 루트 기준, em은 부모 기준 |
| JS | 호이스팅과 TDZ | `var`는 undefined 초기화, `let/const`는 TDZ 존재 |
| this | 화살표 함수의 this | 자신만의 this가 없고 상위 스코프의 this를 그대로 사용 |
| 비동기 | `async/await`와 Promise 관계 | async 함수는 항상 Promise를 반환, await는 then의 문법적 설탕 |

---

## 5. 미니 퀴즈 10문제

### 문제

**Q1.** `<section>`과 `<div>`의 가장 큰 차이는?

**Q2.** `box-sizing: content-box`일 때 `width: 200px; padding: 20px; border: 5px`이면 실제 차지하는 너비는?

**Q3.** Flexbox에서 교차축 정렬에 사용하는 속성은?

**Q4.** Grid에서 `grid-template-columns: 1fr 2fr`의 의미는?

**Q5.** 반응형 디자인에서 모바일 우선 접근법의 미디어 쿼리 키워드는?

**Q6.** `transition`과 `@keyframes animation`의 핵심 차이는?

**Q7.** 다음 코드의 출력 순서는?
```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

**Q8.** 화살표 함수의 this는 어떻게 결정되는가?

**Q9.** 실행 컨텍스트의 두 단계는?

**Q10.** `alt=""`(빈 문자열)은 어떤 경우에 사용하는가?

---

### 정답 및 해설

**A1.** `<section>`은 주제별 콘텐츠 그룹을 나타내는 시맨틱 태그이고, `<div>`는 의미 없는 범용 컨테이너이다.

**A2.** 250px. content(200) + padding 좌우(40) + border 좌우(10) = 250px. `border-box`를 쓰면 200px로 유지된다.

**A3.** `align-items` (컨테이너) / `align-self` (개별 아이템).

**A4.** 사용 가능한 공간을 1:2 비율로 나눠 두 열에 배분한다.

**A5.** `min-width`. 작은 화면을 기본으로 하고 큰 화면에서 스타일을 추가한다.

**A6.** `transition`은 상태 A→B 전환 시 자동 적용되고, `@keyframes`는 중간 단계를 세밀하게 정의하며 자동 재생·반복이 가능하다.

**A7.** `A → D → C → B`. 동기(A, D) → 마이크로태스크(C, Promise) → 매크로태스크(B, setTimeout).

**A8.** 자신만의 this를 갖지 않고, 선언 시점의 상위 스코프에서 this를 상속받는다(렉시컬 this).

**A9.** 생성 단계(Creation Phase): 변수·함수 선언을 메모리에 등록. 실행 단계(Execution Phase): 코드를 한 줄씩 실행하며 값을 할당.

**A10.** 순수 장식용 이미지에 사용한다. 스크린 리더가 해당 이미지를 무시하도록 의도적으로 비워둔다.
��계(Creation Phase): 변수·함수 선언을 메모리에 등록. 실행 단계(Execution Phase): 코드를 한 줄씩 실행하며 값을 할당.

**A10.** 순수 장식용 이미지에 사용한다. 스크린 리더가 해당 이미지를 무시하도록 의도적으로 비워둔다.
