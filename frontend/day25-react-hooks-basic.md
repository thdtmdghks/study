# Day 25: React useState, useEffect, 생명주기 개념

## 핵심 질문
> **useEffect의 의존성 배열이 동작하는 원리는?**

useEffect는 렌더링이 완료된 후 실행되며, 의존성 배열에 명시된 값들을 **이전 렌더링의 값과 `Object.is`로 얕은 비교(shallow comparison)** 하여 변경 여부를 판단한다. 하나라도 변경되었으면 이펙트를 재실행하고, 모두 동일하면 건너뛴다. 빈 배열(`[]`)이면 마운트 시 1회만 실행되고, 배열 자체를 생략하면 매 렌더링마다 실행된다.

---

## 1. useState

### 1-1. 기본 사용법

```jsx
const [count, setCount] = useState(0);
```

### 1-2. 상태 업데이트의 비동기 배칭(Batching)

React 18부터 **모든 이벤트 핸들러, setTimeout, Promise 내부의 상태 업데이트가 자동 배칭**된다. 여러 `setState` 호출이 하나의 리렌더링으로 합쳐진다.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
    // count가 0이면 둘 다 setCount(1)이므로 결과는 1 (2가 아님)
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

### 1-3. 함수형 업데이트

이전 상태를 기반으로 업데이트할 때는 **함수형 업데이트**를 사용해야 한다.

```jsx
const handleClick = () => {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  // 결과: 2 (이전 값을 정확히 참조)
};
```

### 1-4. 객체/배열 상태의 불변성

React는 **참조 비교**로 상태 변경을 감지하므로, 객체나 배열을 직접 수정(mutate)하면 리렌더링이 발생하지 않는다.

```jsx
// ❌ 잘못된 방법 - 직접 수정
const handleChange = () => {
  user.name = '김철수';
  setUser(user); // 같은 참조 → 리렌더링 안 됨
};

// ✅ 올바른 방법 - 새 객체 생성
const handleChange = () => {
  setUser({ ...user, name: '김철수' });
};

// ✅ 배열 업데이트
setItems([...items, newItem]);                    // 추가
setItems(items.filter(item => item.id !== id));   // 삭제
setItems(items.map(item =>
  item.id === id ? { ...item, done: true } : item // 수정
));
```

---

## 2. useEffect

### 2-1. 실행 시점

useEffect는 **브라우저가 화면을 그린 후(paint 이후)** 비동기적으로 실행된다. DOM 업데이트를 차단하지 않는다.

```
렌더링 → DOM 업데이트 → 브라우저 페인트 → useEffect 실행
```

### 2-2. 의존성 배열 규칙

| 형태 | 실행 시점 | 용도 |
|------|----------|------|
| `useEffect(fn)` | 매 렌더링마다 | 거의 사용하지 않음 |
| `useEffect(fn, [])` | 마운트 시 1회 | 초기 데이터 fetch, 이벤트 리스너 등록 |
| `useEffect(fn, [a, b])` | a 또는 b 변경 시 | 특정 값 변화에 반응 |

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]); // userId가 바뀔 때만 재실행

  return user ? <div>{user.name}</div> : <div>로딩중...</div>;
}
```

### 2-3. 클린업 함수

이펙트가 재실행되기 전 또는 컴포넌트 언마운트 시 **클린업 함수**가 호출된다. 메모리 누수를 방지하는 핵심 메커니즘이다.

```jsx
useEffect(() => {
  const handler = () => console.log('resize');
  window.addEventListener('resize', handler);

  return () => {
    window.removeEventListener('resize', handler); // 클린업
  };
}, []);
```

**실행 순서:**
1. 컴포넌트 마운트 → 이펙트 실행
2. 의존성 변경으로 리렌더링 → **이전 이펙트의 클린업** → 새 이펙트 실행
3. 컴포넌트 언마운트 → 클린업 실행

### 2-4. 무한 루프 방지

```jsx
// ❌ 무한 루프 - 매 렌더링마다 새 객체 생성
useEffect(() => {
  setUser({ name: '김철수' }); // 상태 변경 → 리렌더링 → 이펙트 재실행 → 반복
});

// ❌ 무한 루프 - 의존성에 매번 새로 생성되는 객체/배열
const options = { id: userId }; // 매 렌더링마다 새 참조
useEffect(() => {
  fetchData(options);
}, [options]); // 항상 변경으로 감지

// ✅ 해결 - 원시값을 의존성으로 사용
useEffect(() => {
  fetchData({ id: userId });
}, [userId]);
```

---

## 3. 클래스 생명주기와의 매핑

| 클래스 생명주기 | useEffect 대응 |
|----------------|---------------|
| `componentDidMount` | `useEffect(fn, [])` |
| `componentDidUpdate` | `useEffect(fn, [deps])` |
| `componentWillUnmount` | `useEffect(() => { return cleanup; }, [])` |

```jsx
// 클래스 컴포넌트
class Timer extends React.Component {
  componentDidMount() { this.id = setInterval(this.tick, 1000); }
  componentWillUnmount() { clearInterval(this.id); }
  // ...
}

// 함수 컴포넌트 (동일 동작)
function Timer() {
  useEffect(() => {
    const id = setInterval(tick, 1000);
    return () => clearInterval(id);
  }, []);
}
```

> **주의:** useEffect는 클래스 생명주기와 1:1 대응이 아니다. useEffect는 **동기화(synchronization)** 관점으로 설계되었다. "마운트 시 실행"이 아니라 "이 값이 변할 때 동기화"로 사고해야 한다.

---

## 4. StrictMode 이중 실행

React의 `<StrictMode>`는 개발 모드에서 **컴포넌트를 두 번 렌더링하고, 이펙트를 마운트 → 언마운트 → 재마운트** 순서로 실행한다.

```jsx
// 개발 모드에서의 실행 순서
// 1. 이펙트 실행 (마운트)
// 2. 클린업 실행 (언마운트)
// 3. 이펙트 재실행 (재마운트)
```

**목적:** 클린업 함수가 제대로 작성되었는지 검증. 프로덕션에서는 1회만 실행된다.

```jsx
// ❌ StrictMode에서 문제 발생 - 클린업 없음
useEffect(() => {
  const conn = createConnection();
  conn.connect(); // 두 번 연결됨
}, []);

// ✅ 클린업 포함
useEffect(() => {
  const conn = createConnection();
  conn.connect();
  return () => conn.disconnect();
}, []);
```

---

## 체크리스트

- [ ] useState의 배칭과 함수형 업데이트 차이를 설명할 수 있는가?
- [ ] 객체/배열 상태를 불변하게 업데이트하는 패턴을 알고 있는가?
- [ ] useEffect의 의존성 배열 3가지 형태와 각각의 실행 시점을 구분할 수 있는가?
- [ ] 클린업 함수가 필요한 상황과 실행 순서를 이해하는가?
- [ ] 무한 루프가 발생하는 원인과 해결법을 알고 있는가?
- [ ] StrictMode에서 이중 실행이 발생하는 이유를 설명할 수 있는가?
