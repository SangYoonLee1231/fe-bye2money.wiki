## 📚 `db.json` 파일을 찾을 수 없음

### **🤔 고민 상황**

- 프로젝트 루트에서 JSON Server를 띄우려 했지만 파일을 찾지 못함

```ts
npx json-server --watch db.json --port 4000
```

---

### 📌 문제 원인 분석

에러메세지

```
File db.json not found
```

- JSON Server는 기본적으로 현재 작업 디렉터리에 `db.json`을 기대  
- 해당 위치에 파일이 없으면 “파일을 찾을 수 없음” 에러 발생

---

### 📦 에러 해결과 관련된 유용한 개념

- 터미널의 **현재 디렉터리**(`pwd` 또는 `cd`)가 JSON Server가 파일을 찾는 경로와 일치해야 함  
- 파일 경로를 직접 지정(`--watch src/data/db.json`)하거나, `db.json`을 프로젝트 루트로 이동

---

### ✅ 해결 방법: 

1. `db.json`을 `package.json`과 동일한 루트 폴더로 옮기거나  
2. 명령어에 경로를 포함  
   ```bash
   npx json-server --watch src/data/db.json --port 4000
   ```  

<br/>

---

## 📚 `Cannot create property 'id' on string` 에러

### **🤔 고민 상황**

- JSON Server 실행 시 문자열 배열 내부에 `id`를 붙이려다 실패

```bash
npx json-server --watch db.json --port 4000
```

---

### 📌 문제 원인 분석

에러메세지

```
TypeError: Cannot create property 'id' on string '카드'
    at service.js:…
```

- JSON Server는 최상위 리소스 배열의 각 아이템에 `id` 프로퍼티를 붙이기 위해 순회  
- `paymentMethods`나 `categories`가 문자열(`"카드"`) 배열이라 객체가 아님

---

### 📦 에러 해결과 관련된 유용한 개념

- JSON Server는 각 리소스가 **객체 배열** 형태여야 `id` 자동 관리 가능  
- 문자열 배열을 그대로 유지하려면 JSON Server 관리 대상에서 제외

---

### ✅ 해결 방법: 

- `paymentMethods`, `incomeCategories`, `expenseCategories`를  
  ```diff json
  - "paymentMethods": ["카드","현금",…]
  + "paymentMethods": [
  +   { "id": 1, "name": "카드" },
  +   { "id": 2, "name": "현금" },
  +   …
  + ]
  ```
- 카테고리도 동일하게 객체 배열로 변환  

<br/>

---

## 📚 `Unexpected token 'N', "Not Found"` 에러

### **🤔 고민 상황**

- `fetch(...).then(res => res.json())` 호출 시 404 에러 본문을 JSON으로 파싱하려다 실패

```ts
const res = await fetch(`/api/logs/2025-08`);
const data = await res.json();   // 여기서 예외 발생
```

---

### 📌 문제 원인 분석

에러메세지

```
Uncaught (in promise) SyntaxError: Unexpected token 'N', "Not Found" is not valid JSON
```

- 404 응답이 JSON이 아닌 단순 문자열 `"Not Found"`  
- `res.json()` 호출 전 `res.ok` 체크를 하지 않음

---

### 📦 에러 해결과 관련된 유용한 개념

- `Response.ok` 또는 `response.status`로 HTTP 상태 코드 확인  
- 404나 500 응답 시 `.text()` 로 본문 확인

---

### ✅ 해결 방법: 

```ts
const res = await fetch(url);
if (!res.ok) {
  const text = await res.text();
  console.error("API 오류 본문:", text);
  throw new Error(`HTTP ${res.status} - ${res.statusText}`);
}
const data = await res.json();
```

<br/>

---

## 📚 무한 `fetch` 호출 문제

### **🤔 고민 상황**

- URL 변경 시 `fetchEntries`가 무한 반복 호출되어 브라우저가 멈춤

```ts
useEffect(() => {
  fetchEntries(year, month);
}, [year, month, fetchEntries]);
```

---

### 📌 문제 원인 분석

에러메세지

```
(경고 없이 무한 호출)
```

- `useEntriesActions` 내 `fetchEntries`가 매 렌더마다 새로 생성  
- `useCallback` 의존성으로 전달된 `loadMonthLogs`도 매번 다시 생성  
- `useEffect` 의존성 배열에 함수 참조가 바뀐다며 무한 실행

---

### 📦 에러 해결과 관련된 유용한 개념

- React의 `useCallback`으로 함수 참조를 고정해야 `useEffect`가 불필요하게 트리거되지 않음  
- 의존성 배열 관리 원칙 (함수·값이 바뀔 때만 효과 실행)

---

### ✅ 해결 방법: 

```ts
const fetchEntries = useCallback(async (...) => { … }, [dispatch]);
```
- `useEntriesActions` 안의 모든 비동기 함수에 `useCallback` 적용  
- `Layout` 컴포넌트에서는 `fetchEntries`를 직접 `onChange`로 넘겨 무한 호출 방지  

<br/>

---

## 📚 `500 Internal Server Error` 에러

### **🤔 고민 상황**

- 올바른 엔드포인트로 보냈는데도 500 에러 발생

```ts
await fetch(`/api/logs/2025-08`);
```

---

### 📌 문제 원인 분석

에러메세지

```
500 Internal Server Error
```

- `logs` 가 객체 형태라 JSON Server 내부 ID 보정 로직(`fixAllItemsIds`)에서 예외 발생  
- 배열 리소스를 기대하는 JSON Server 구현과 불일치

---

### 📦 에러 해결과 관련된 유용한 개념

- JSON Server는 최상위 리소스가 **배열**일 때만 정상 동작  
- 객체 리소스에 접근하려면 **중첩 경로** (`GET /logs/2025-08`)로 읽어야 함

---

### ✅ 해결 방법: 

- `db.json` 에서 `logs` 대신 아래처럼 배열로 재구성  
  ```diff json
  - "logs": { "2025-08": […], … }
  + "entries": [ { "date":"2025-08-01", … }, … ]
  ```
- 또는 `routes.json` 과 `--routes` 옵션으로 `/logs/:month` → 객체 키 매핑  

<br/>

---

## 📚 `Unknown option '--routes'` 에러

### **🤔 고민 상황**

- `--routes src/routes.json` 옵션이 인식되지 않음

```bash
json-server --watch db.json --routes routes.json --port 4000
```

---

### 📌 문제 원인 분석

에러메세지

```
Unknown option '--routes'
```

- JSON Server **베타 버전**(1.x)에서는 `--routes` 옵션 제거  
- 공식 문서는 0.x 안정 버전 기준

---

### 📦 에러 해결과 관련된 유용한 개념

- NPM 패키지 버전 관리 (`npm install json-server@0.17.4`)  
- 안정 버전과 베타 릴리스 간 옵션 차이

---

### ✅ 해결 방법: 

```bash
npm remove json-server
npm install --save-dev json-server@0.17.4
```
- 안정 버전(0.17.4) 설치 후 `--routes` 정상 활용  

<br/>

---

## 📚 404 Not Found & 빈 배열 응답

### **🤔 고민 상황**

- 커스텀 라우트 적용 후에도 빈 배열만 반환

```ts
fetch('/api/logs/2025-08')
```

---

### 📌 문제 원인 분석

에러메세지

```
404 Not Found
```

- Vite proxy가 `/api` → JSON Server 로 라우팅되지 않음  
- JSON Server 리소스 경로(`/entries`)와 `fetch` 호출 경로 불일치

---

### 📦 에러 해결과 관련된 유용한 개념

- Vite(`vite.config.ts`) 또는 CRA proxy 설정  
- `rewrite` 함수로 경로 접두사 제거

---

### ✅ 해결 방법: 

- `vite.config.ts` 에서 proxy 블록 활성화  
  ```ts
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:4000',
        changeOrigin: true,
        rewrite: path => path.replace(/^\/api/, '')
      }
    }
  }
  ```
- `fetch('/api/entries?date_like=YYYY-MM')` 로 호출 경로 통일  

<br/>

---

## 📚 배열 리소스 + `_like` 쿼리 방식으로 최종 해결

### **🤔 고민 상황**

- 객체 리소스 대신 배열 + 필터링 쿼리로 간단히 처리하고 싶음

```ts
await fetch(`/api/entries?date_like=2025-08`);
```

---

### 📌 문제 원인 분석

- 객체 형태 `logs`는 `_like` 쿼리를 적용할 수 없음  
- 배열 형태만 JSON Server 기본 쿼리 기능 지원

---

### 📦 에러 해결과 관련된 유용한 개념

- `_like` 연산자로 부분 문자열 매칭 필터링  
- JSON Server 기본 RESTful 패턴 활용

---

### ✅ 해결 방법: 

1. `db.json`에 `entries: Entry[]` 배열로 변경  
2. `useEntriesActions.fetchEntries`에서  
   ```ts
   const res = await fetch(`/api/entries?date_like=${dateStr}`);
   ```
3. Vite proxy를 통해 `/api` → JSON Server 연결  

<br/>
