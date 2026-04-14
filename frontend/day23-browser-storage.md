# Day 23: 브라우저 스토리지 — Cookie, LocalStorage, SessionStorage, IndexedDB

## 핵심 질문
> **각 스토리지의 특성과 적합한 사용 사례는?**

---

## 1. Cookie

HTTP 쿠키는 서버와 브라우저 간 상태를 유지하기 위한 가장 오래된 저장 메커니즘이다.

### 1-1. 기본 사용

```js
// 쿠키 설정
document.cookie = "username=kiro; path=/; max-age=3600";

// 쿠키 읽기 (모든 쿠키가 하나의 문자열로 반환)
console.log(document.cookie); // "username=kiro; theme=dark"

// 쿠키 삭제 (만료일을 과거로 설정)
document.cookie = "username=; max-age=0";
```

### 1-2. 주요 속성

| 속성 | 설명 |
|------|------|
| `HttpOnly` | JavaScript에서 접근 불가 (`document.cookie`로 읽기 불가). XSS 방어 |
| `Secure` | HTTPS 연결에서만 전송 |
| `SameSite` | CSRF 방어. `Strict`(같은 사이트만), `Lax`(기본값, 탑레벨 네비게이션 허용), `None`(크로스 사이트, Secure 필수) |
| `Path` | 쿠키가 전송될 URL 경로 |
| `Domain` | 쿠키가 전송될 도메인 (서브도메인 포함 가능) |
| `Expires` / `Max-Age` | 만료 시점. 없으면 세션 쿠키(브라우저 종료 시 삭제) |

### 1-3. 특징

- **크기 제한**: 쿠키당 약 4KB, 도메인당 약 20~50개
- **서버 전송**: 매 HTTP 요청마다 `Cookie` 헤더에 자동 포함 → 불필요한 데이터는 쿠키에 저장하지 말 것
- **용도**: 인증 토큰, 세션 ID, 사용자 설정(서버가 알아야 하는 것)

```
// HTTP 요청 시 자동 전송
GET /api/data HTTP/1.1
Cookie: session_id=abc123; theme=dark
```

---

## 2. LocalStorage

### 2-1. 기본 사용

```js
// 저장
localStorage.setItem("theme", "dark");
localStorage.setItem("user", JSON.stringify({ name: "Kiro" }));

// 읽기
const theme = localStorage.getItem("theme"); // "dark"
const user = JSON.parse(localStorage.getItem("user"));

// 삭제
localStorage.removeItem("theme");

// 전체 삭제
localStorage.clear();
```

### 2-2. 특징

- **용량**: 약 5~10MB (브라우저마다 다름)
- **동기 API**: 메인 스레드를 블로킹한다 → 대용량 데이터에 부적합
- **같은 오리진**: 프로토콜 + 도메인 + 포트가 같은 모든 탭/창에서 공유
- **만료 없음**: 명시적으로 삭제하지 않으면 영구 보존
- **문자열만**: 모든 값은 문자열로 저장 → 객체는 `JSON.stringify()` 필요
- **서버 전송 안 됨**: HTTP 요청에 포함되지 않음

### 2-3. storage 이벤트

같은 오리진의 **다른 탭**에서 변경이 발생하면 이벤트가 발생한다.

```js
window.addEventListener("storage", (e) => {
  console.log(e.key, e.oldValue, e.newValue);
});
```

---

## 3. SessionStorage

### 3-1. 기본 사용

API는 `localStorage`와 동일하다.

```js
sessionStorage.setItem("step", "3");
const step = sessionStorage.getItem("step");
```

### 3-2. 특징

- **탭 단위**: 같은 오리진이라도 탭마다 독립적인 저장소
- **탭 종료 시 삭제**: 탭을 닫으면 데이터 소멸
- **새로고침 유지**: 같은 탭 내에서 새로고침하면 데이터 유지
- **용도**: 폼 입력 임시 저장, 멀티스텝 위저드 상태, 탭별 UI 상태

---

## 4. IndexedDB

브라우저 내장 **비동기 NoSQL 데이터베이스**다.

### 4-1. 기본 사용

```js
// DB 열기
const request = indexedDB.open("MyDB", 1);

request.onupgradeneeded = (e) => {
  const db = e.target.result;
  const store = db.createObjectStore("users", { keyPath: "id" });
  store.createIndex("name", "name", { unique: false });
};

request.onsuccess = (e) => {
  const db = e.target.result;

  // 쓰기
  const tx = db.transaction("users", "readwrite");
  tx.objectStore("users").add({ id: 1, name: "Kiro", age: 25 });

  // 읽기
  const readTx = db.transaction("users", "readonly");
  const getReq = readTx.objectStore("users").get(1);
  getReq.onsuccess = () => console.log(getReq.result);
};
```

### 4-2. 특징

- **비동기**: 메인 스레드를 블로킹하지 않음
- **대용량**: 수백 MB ~ 디스크 용량의 일정 비율까지
- **트랜잭션 기반**: 데이터 무결성 보장
- **구조화된 데이터**: 객체를 직접 저장 (JSON.stringify 불필요)
- **인덱스**: 특정 필드로 빠른 검색 가능
- **용도**: 오프라인 앱 데이터, 대용량 캐시, 파일/Blob 저장

---

## 5. 비교표

| 특성 | Cookie | LocalStorage | SessionStorage | IndexedDB |
|------|--------|-------------|----------------|-----------|
| 용량 | ~4KB | ~5-10MB | ~5-10MB | 수백 MB+ |
| 만료 | 설정 가능 | 영구 | 탭 종료 시 | 영구 |
| 서버 전송 | 자동 전송 | X | X | X |
| API | 문자열 조작 | 동기 | 동기 | 비동기 |
| 범위 | 도메인+경로 | 오리진 | 오리진+탭 | 오리진 |
| 데이터 타입 | 문자열 | 문자열 | 문자열 | 구조화된 객체 |
| Web Worker 접근 | X | X | X | O |

---

## 6. 보안 고려사항

### 6-1. XSS 공격

```
⚠️ LocalStorage, SessionStorage, Cookie(HttpOnly 아닌 경우)는
   XSS 공격으로 JavaScript를 통해 탈취될 수 있다.
```

- **인증 토큰**: `HttpOnly` + `Secure` + `SameSite` 쿠키에 저장
- **민감하지 않은 데이터**: LocalStorage 사용 가능 (테마, 언어 설정 등)

### 6-2. 저장소별 보안 권장사항

| 데이터 | 권장 저장소 | 이유 |
|--------|------------|------|
| 세션/인증 토큰 | HttpOnly Cookie | JS 접근 불가, XSS 방어 |
| CSRF 토큰 | 메타 태그 또는 JS 변수 | 요청 시 헤더에 포함 |
| 사용자 설정 (테마 등) | LocalStorage | 영구 보존, 서버 전송 불필요 |
| 폼 임시 데이터 | SessionStorage | 탭 종료 시 자동 삭제 |
| 오프라인 앱 데이터 | IndexedDB | 대용량, 구조화된 데이터 |

### 6-3. 주의사항

```js
// ❌ 절대 하지 말 것
localStorage.setItem("token", "eyJhbGciOiJIUzI1NiIs...");

// ✅ 인증 토큰은 HttpOnly 쿠키로 (서버에서 설정)
// Set-Cookie: token=eyJ...; HttpOnly; Secure; SameSite=Strict
```

---

## 핵심 정리

| 개념 | 요약 |
|------|------|
| Cookie | 서버 전송 O, 4KB, HttpOnly/Secure/SameSite로 보안 강화 |
| LocalStorage | 영구, 동기, 5MB, 같은 오리진 공유 |
| SessionStorage | 탭 단위, 탭 종료 시 삭제 |
| IndexedDB | 비동기, 대용량, 트랜잭션, 구조화된 데이터 |
| 보안 원칙 | 인증 토큰은 HttpOnly 쿠키, 민감 데이터는 클라이언트에 저장하지 않기 |

---

## 실습 과제

1. LocalStorage로 다크모드 설정을 저장/복원하는 토글 구현하기
2. IndexedDB에 할 일 목록을 CRUD하는 간단한 앱 만들기
3. `storage` 이벤트를 활용해 탭 간 데이터 동기화 구현하기
