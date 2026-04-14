# Day 17: DOM 조작과 이벤트 위임/버블링/캡처링

## 핵심 질문
> 이벤트 위임이 성능에 유리한 이유는?

---

## 개념 설명

### 1. DOM API 기초

DOM(Document Object Model)은 HTML 문서를 트리 구조의 객체로 표현한 프로그래밍 인터페이스다.

#### 요소 선택

```js
// 단일 요소 선택
const el = document.querySelector('.item');       // CSS 선택자, 첫 번째 매칭
const byId = document.getElementById('app');      // ID로 선택 (가장 빠름)

// 다중 요소 선택
const items = document.querySelectorAll('.item'); // NodeList (정적)
const divs = document.getElementsByTagName('div'); // HTMLCollection (라이브)
```

`querySelectorAll`은 호출 시점의 스냅샷(정적 NodeList)을 반환하고, `getElementsBy*` 계열은 DOM 변경 시 자동 갱신되는 라이브 컬렉션을 반환한다.

#### 요소 생성과 삽입

```js
const li = document.createElement('li');
li.textContent = '새 항목';
document.querySelector('ul').appendChild(li);
```

#### innerHTML vs textContent

| 속성 | 동작 | XSS 위험 | 성능 |
|------|------|----------|------|
| `innerHTML` | HTML 파싱 후 삽입 | ⚠️ 있음 | 느림 (파싱 비용) |
| `textContent` | 순수 텍스트 삽입 | ✅ 안전 | 빠름 |

```js
// XSS 취약 예시
el.innerHTML = userInput; // ❌ XSS 위험 (<img onerror> 등 이벤트 핸들러로 스크립트 실행 가능. HTML5에서 <script>는 innerHTML로 삽입 시 실행되지 않음)

// 안전한 방식
el.textContent = userInput; // ✅ 텍스트로만 처리
```

### 2. DOM 조작 성능 최적화

DOM 조작은 브라우저의 렌더링 파이프라인(리플로우/리페인트)을 트리거하므로 비용이 크다.

#### DocumentFragment

```js
// ❌ 비효율: 매 반복마다 DOM에 접근 → 리플로우 반복
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `항목 ${i}`;
  ul.appendChild(li); // 매번 DOM 업데이트
}

// ✅ 효율: Fragment에 모아서 한 번에 삽입
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `항목 ${i}`;
  fragment.appendChild(li); // 메모리상 가상 컨테이너
}
ul.appendChild(fragment); // DOM 업데이트 1회
```

#### 배치 업데이트 패턴

```js
// ❌ 강제 동기 레이아웃 (Layout Thrashing)
items.forEach(item => {
  const height = item.offsetHeight; // 읽기 → 레이아웃 강제
  item.style.height = height * 2 + 'px'; // 쓰기 → 무효화
});

// ✅ 읽기/쓰기 분리
const heights = items.map(item => item.offsetHeight); // 읽기 일괄
items.forEach((item, i) => {
  item.style.height = heights[i] * 2 + 'px'; // 쓰기 일괄
});
```

### 3. 이벤트 흐름: 캡처링 → 타겟 → 버블링

브라우저에서 이벤트가 발생하면 3단계를 거친다:

```
         ┌─────────────────────────────────────┐
         │            window                    │
         │  ┌───────────────────────────────┐   │
         │  │          document              │   │
         │  │  ┌─────────────────────────┐   │   │
         │  │  │        <html>            │   │   │
         │  │  │  ┌───────────────────┐   │   │   │
         │  │  │  │     <body>         │   │   │   │
         │  │  │  │  ┌─────────────┐   │   │   │   │
         │  │  │  │  │   <div>      │   │   │   │   │
         │  │  │  │  │  ┌───────┐   │   │   │   │   │
         │  │  │  │  │  │ <btn> │   │   │   │   │   │
         │  │  │  │  │  │ 클릭! │   │   │   │   │   │
         │  │  │  │  │  └───────┘   │   │   │   │   │
         │  │  │  │  └─────────────┘   │   │   │   │
         │  │  │  └───────────────────┘   │   │   │
         │  │  └─────────────────────────┘   │   │
         │  └───────────────────────────────┘   │
         └─────────────────────────────────────┘

  ① 캡처링 단계: window → document → html → body → div  (위→아래)
  ② 타겟 단계:   btn (이벤트 발생 요소)
  ③ 버블링 단계:  div → body → html → document → window  (아래→위)
```

```js
// 캡처링 단계에서 감지 (세 번째 인자 true)
parent.addEventListener('click', handler, true);

// 버블링 단계에서 감지 (기본값)
parent.addEventListener('click', handler, false);
parent.addEventListener('click', handler); // 동일
```

### 4. 이벤트 위임 (Event Delegation)

자식 요소 각각에 이벤트를 등록하는 대신, 공통 부모에 하나만 등록하고 `event.target`으로 실제 클릭된 요소를 판별하는 패턴이다.

#### 원리

이벤트 버블링을 활용한다. 자식에서 발생한 이벤트가 부모로 전파되므로, 부모에서 한 번만 리스닝하면 된다.

#### 구현

```js
// ❌ 비효율: 각 항목에 개별 리스너
document.querySelectorAll('.item').forEach(item => {
  item.addEventListener('click', handleClick);
});

// ✅ 이벤트 위임: 부모에 리스너 1개
document.querySelector('.item-list').addEventListener('click', (e) => {
  const item = e.target.closest('.item');
  if (!item) return; // .item이 아닌 곳 클릭 시 무시
  handleClick(item);
});
```

#### 장점

| 항목 | 개별 등록 | 이벤트 위임 |
|------|-----------|-------------|
| 리스너 수 | N개 (항목 수만큼) | 1개 |
| 메모리 사용 | 높음 | 낮음 |
| 동적 요소 대응 | 새 요소마다 재등록 필요 | 자동 대응 |
| 초기화 비용 | O(N) | O(1) |

### 5. stopPropagation vs preventDefault

```js
element.addEventListener('click', (e) => {
  e.stopPropagation();  // 이벤트 전파 중단 (부모로 버블링 안 됨)
  e.preventDefault();   // 기본 동작 취소 (링크 이동, 폼 제출 등)
});
```

```
stopPropagation()          preventDefault()
─────────────────          ─────────────────
이벤트 전파를 막음          브라우저 기본 동작을 막음
부모 요소로 전파 안 됨 (같은 요소의 다른 핸들러는 실행됨. stopImmediatePropagation()은 같은 요소의 핸들러도 중단)      이벤트 전파는 계속됨
예: 부모 클릭 방지          예: <a> 링크 이동 방지
```

```js
// 실용 예시: 모달 내부 클릭 시 모달 닫힘 방지
modal.addEventListener('click', (e) => e.stopPropagation());
overlay.addEventListener('click', () => closeModal());

// 폼 기본 제출 방지
form.addEventListener('submit', (e) => {
  e.preventDefault();
  // 커스텀 유효성 검사 후 AJAX 제출
});
```

### 6. 이벤트 객체 주요 속성

```js
element.addEventListener('click', (e) => {
  e.target;        // 실제 이벤트가 발생한 요소
  e.currentTarget; // 핸들러가 등록된 요소 (= this)
  e.type;          // 이벤트 타입 ('click')
  e.clientX;       // 뷰포트 기준 X 좌표
  e.pageX;         // 문서 기준 X 좌표
  e.key;           // 키보드 이벤트의 키 값
  e.bubbles;       // 버블링 여부 (boolean)
  e.eventPhase;    // 1: 캡처링, 2: 타겟, 3: 버블링
});
```

### 7. DevTools Elements 탭 활용

- Elements 패널에서 요소 선택 → Event Listeners 탭에서 등록된 이벤트 확인
- `$0`으로 선택된 요소 콘솔에서 참조
- `getEventListeners($0)`으로 해당 요소의 모든 이벤트 리스너 조회
- Break on → subtree modifications로 DOM 변경 시 디버거 중단점 설정

---

## 예시

### 동적 리스트에서 이벤트 위임 활용

```html
<ul id="todo-list">
  <li data-id="1">할 일 1 <button class="delete">삭제</button></li>
  <li data-id="2">할 일 2 <button class="delete">삭제</button></li>
</ul>
```

```js
const todoList = document.getElementById('todo-list');

// 이벤트 위임으로 삭제 처리
todoList.addEventListener('click', (e) => {
  if (!e.target.matches('.delete')) return;
  const li = e.target.closest('li');
  const id = li.dataset.id;
  li.remove();
  console.log(`항목 ${id} 삭제`);
});

// 새 항목 추가 — 별도 이벤트 등록 불필요
function addTodo(text, id) {
  const li = document.createElement('li');
  li.dataset.id = id;
  li.innerHTML = `${text} <button class="delete">삭제</button>`;
  todoList.appendChild(li);
}
```

---

## 실무 활용

1. **대규모 리스트/테이블**: 수백~수천 행의 테이블에서 행 클릭 이벤트를 위임으로 처리하면 메모리 절약이 극대화된다.
2. **SPA 동적 콘텐츠**: React/Vue 없이 바닐라 JS로 동적 UI를 만들 때, 이벤트 위임은 새로 추가되는 요소에 자동 대응한다.
3. **DocumentFragment**: 채팅 앱에서 메시지 목록을 한꺼번에 렌더링할 때 사용한다.
4. **innerHTML 지양**: 사용자 입력을 innerHTML로 삽입하면 XSS 공격에 노출된다. `textContent` 또는 DOM API를 사용한다.

---

## 면접 질문 & 답변

### Q1. event.target과 event.currentTarget의 차이는?

`event.target`은 이벤트가 실제로 발생한 요소이고, `event.currentTarget`은 이벤트 핸들러가 등록된 요소다. 이벤트 위임 패턴에서 부모에 핸들러를 등록하면, `currentTarget`은 항상 부모이고 `target`은 클릭된 자식 요소가 된다. 핸들러 내부에서 `this`는 `currentTarget`과 동일하다(화살표 함수 제외).

### Q2. 이벤트 캡처링은 실무에서 언제 사용하는가?

캡처링은 이벤트가 타겟에 도달하기 전에 가로채야 할 때 사용한다. 대표적으로 포커스 이벤트(`focus`, `blur`)는 버블링되지 않으므로 캡처링 단계에서 위임해야 한다. 또한 전역 클릭 핸들러에서 특정 영역의 이벤트를 먼저 차단하고 싶을 때 캡처링 단계 리스너를 활용한다.

```js
// focus는 버블링 안 됨 → 캡처링으로 위임
form.addEventListener('focus', (e) => {
  e.target.classList.add('focused');
}, true); // 캡처링 단계
```

### Q3. stopPropagation()을 남용하면 안 되는 이유는?

`stopPropagation()`은 이벤트 전파를 완전히 차단하므로, 상위에서 동작하는 다른 이벤트 핸들러(분석 추적, 전역 클릭 닫기 등)가 작동하지 않게 된다. 이벤트 위임 패턴과도 충돌한다. 대안으로 핸들러 내부에서 조건 분기(`if` 문)로 처리하거나, `event.target`을 검사하여 선택적으로 동작하는 것이 바람직하다.

---

## 핵심 질문 답변

> **이벤트 위임이 성능에 유리한 이유는?**

이벤트 위임은 N개의 자식 요소에 개별 리스너를 등록하는 대신, 공통 부모 1개에만 리스너를 등록한다. 이로 인해:

1. **메모리 절약**: 리스너 함수 객체가 1개만 생성되므로 메모리 사용량이 O(N)에서 O(1)로 줄어든다.
2. **초기화 비용 감소**: DOM 요소를 순회하며 `addEventListener`를 호출하는 비용이 사라진다.
3. **동적 요소 자동 대응**: 새로 추가되는 자식 요소에 별도 이벤트 등록이 필요 없다. 이벤트가 버블링되어 부모의 핸들러에서 처리되기 때문이다.
4. **GC 부담 감소**: 요소가 제거될 때 개별 리스너를 해제하지 않아도 메모리 누수 위험이 줄어든다.

이 모든 이점은 이벤트 버블링이라는 브라우저의 기본 이벤트 전파 메커니즘 덕분에 가능하다.
�.
