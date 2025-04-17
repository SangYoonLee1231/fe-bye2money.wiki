
## 🧱 Layout 및 내부 컴포넌트 설계

```
<Layout>
 ├─ <Header>
 │   ├─ <LogoButton />
 │   ├─ <MonthNavigator />
 │   └─ <ViewTabs />
 └─ <Outlet />  // react-router-dom
```

## 🔹 Layout

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 모든 페이지에서 공통으로 적용되는 Header + Outlet 기반 화면 구성 |
| **2. 어디 위치?** | `app/Layout.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useLocation()` - 경로 기반 조건 처리 가능 |
| **6. 스타일** | `min-h-screen flex flex-col bg-gray-50` |
| **7. 재사용성** | 프로젝트 전체에서 사용됨 |
| **8. 조건부 렌더링?** | 특정 경로에서는 Header 제외 가능 |
| **9. 외부 API 연결?** | Outlet에 따라 동적 페이지 렌더링 |
| **10. 테스트 가능성** | 기본 Snapshot 또는 Router mocking 활용 |

### 💡 핵심 로직
- React Router의 `<Outlet />`을 통해 children 페이지 삽입
- `pathname` 기반으로 `<Header />`의 조건부 렌더링도 고려 가능

---

## 🔹 Header

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 로고 + 연월 이동 + 탭 전환 |
| **2. 어디 위치?** | `components/layout/Header.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `flex justify-between items-center px-4 py-2 border-b` |
| **7. 재사용성** | 재사용 가능 (레이아웃 상단) |
| **8. 조건부 렌더링?** | 내부에는 없음 |
| **9. 외부 API 연결?** | 내부 탭 클릭 시 routing |
| **10. 테스트 가능성** | 로고 클릭 → home 이동 여부 등 테스트 가능 |

### 💡 핵심 로직
- 자식 컴포넌트 세 개(`LogoButton`, `MonthNavigator`, `ViewTabs`)로 구성
- 별도 상태 없이 단순 UI 및 경로 이동 중심

---

## 🔹 LogoButton

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 클릭 시 홈(`/entries`)으로 이동 |
| **2. 어디 위치?** | `components/layout/LogoButton.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useNavigate()` |
| **6. 스타일** | `text-xl font-bold text-indigo-600 cursor-pointer` |
| **7. 재사용성** | 가능 |
| **8. 조건부 렌더링?** | 없음 |
| **9. 외부 API 연결?** | navigate(`/entries`) |
| **10. 테스트 가능성** | 클릭 시 라우팅 동작 확인 가능 |

### 💡 핵심 로직
```tsx
const navigate = useNavigate();
return <h1 onClick={() => navigate('/entries')}>Wise Wallet</h1>;
```

---

## 🔹 MonthNavigator

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 현재 연월 표시 및 이전/다음 달 이동 |
| **2. 어디 위치?** | `components/layout/MonthNavigator.tsx` |
| **3. 어떤 상태?** | 전역 상태(`currentMonth`) |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useMonthState()` 등 커스텀 훅 |
| **6. 스타일** | `flex items-center space-x-2 text-gray-800` |
| **7. 재사용성** | 날짜 기반 앱에서 재사용 가능 |
| **8. 조건부 렌더링?** | 없음 |
| **9. 외부 API 연결?** | 상태 변경 → 연동된 entries/filter 등 자동 변경 |
| **10. 테스트 가능성** | 좌우 클릭 → 상태 변화 확인 가능 |

### 💡 핵심 로직
```tsx
const date = new Date(currentMonth + '-01');
date.setMonth(date.getMonth() + 1);  // 다음 달
dispatch({ type: 'SET_MONTH', payload: newDateStr });
```

---

## 🔹 ViewTabs

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 탭을 통해 페이지 전환 |
| **2. 어디 위치?** | `components/layout/ViewTabs.tsx` |
| **3. 어떤 상태?** | 현재 경로로 탭 활성화 결정 |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useNavigate()`, `useLocation()` |
| **6. 스타일** | `flex space-x-3 text-sm font-medium` |
| **7. 재사용성** | 다른 프로젝트에도 사용 가능 |
| **8. 조건부 렌더링?** | 현재 path에 따라 강조 표시 |
| **9. 외부 API 연결?** | navigate()로 페이지 이동 |
| **10. 테스트 가능성** | 클릭 시 이동 여부 확인 가능 |

### 💡 핵심 로직
```tsx
const tabs = [ { label: '내역', path: '/entries' }, ... ];
pathname === path ? '활성화' : '비활성화';
navigate(path); // 클릭 시 경로 이동
```


<br/>

---
