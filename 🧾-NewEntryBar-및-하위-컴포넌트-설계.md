
```
src/
 └── features/
     └── entries/
         └── components/
             ├── NewEntryBar.tsx
             ├── DateInput.tsx
             ├── AmountInput.tsx
             ├── CategorySelect.tsx
             ├── PaymentMethodSelect.tsx
             ├── ContentInput.tsx
             └── ConfirmButton.tsx
```

Wise Wallet의 입력 바 영역은 사용자가 수입 또는 지출 내역을 추가/수정하는 핵심 기능입니다. 아래는 해당 영역을 구성하는 컴포넌트들의 설계입니다.

---

## 🔹 NewEntryBar

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 수입/지출 내역을 직접 입력하고 추가할 수 있는 입력 영역 |
| **2. 어디 위치?** | `features/entries/components/NewEntryBar.tsx` |
| **3. 어떤 상태?** | 지역 상태: date, type, category, amount, method, content |
| **4. 어떤 Props?** | optional: `initialData`, `mode` (`create` / `edit`) |
| **5. 어떤 훅?** | `useState`, `useEffect`, `useEntryForm()` |
| **6. 스타일** | `flex flex-wrap items-center gap-3 px-4 py-3 bg-white border-b` |
| **7. 재사용성** | 편집 모드나 신규 입력에 모두 사용 |
| **8. 조건부 렌더링?** | 필수 입력값 누락 시 confirm 버튼 비활성화 |
| **9. 외부 API 연결?** | `dispatch({ type: 'ADD' \| 'UPDATE', payload })` |
| **10. 테스트 가능성** | 필드 입력, 버튼 클릭에 따른 dispatch 동작 확인 가능 |

### 💡 핵심 로직
```tsx
// 필수 입력 확인
const isValid = date && amount > 0 && category && paymentMethod && content.length > 0;

const handleConfirm = () => {
  if (!isValid) return;
  const entry: Entry = { id, date, amount, ... };
  dispatch({ type: mode === 'edit' ? 'UPDATE' : 'ADD', payload: entry });
};
```

---

## 🔹 DateInput

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 날짜를 선택하는 input (`type="date"`) |
| **2. 어디 위치?** | `components/form/DateInput.tsx` |
| **3. 어떤 상태?** | 상위(NewEntryBar)에서 control |
| **4. 어떤 Props?** | `value`, `onChange` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `border px-2 py-1 rounded` |
| **7. 재사용성** | 재사용 가능 |
| **8. 조건부 렌더링?** | 없음 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 날짜 선택 → state 변경 확인 |

---

## 🔹 AmountInput (+/- 토글 포함)

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 금액 입력 필드 및 지출/수입 토글 |
| **2. 어디 위치?** | `components/form/AmountInput.tsx` |
| **3. 어떤 상태?** | 상위에서 control (`type: 'income' \| 'expense'`) |
| **4. 어떤 Props?** | `value`, `onChange`, `type`, `onToggleType` |
| **5. 어떤 훅?** | `useEffect` (쉼표 포맷팅) |
| **6. 스타일** | `relative`, 버튼: `absolute left-0` |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 상태에 따라 색상·포맷 변경 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 토글 동작, 숫자 포맷 확인 가능 |

### 💡 핵심 로직
```tsx
// 금액 포맷: 10000 → 10,000
const formatted = amount.toLocaleString();
const handleChange = (e) => setAmount(Number(e.target.value.replace(/,/g, '')));
```

---

## 🔹 CategorySelect

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 분류 드롭다운 - 수입/지출에 따라 다름 |
| **2. 어디 위치?** | `components/form/CategorySelect.tsx` |
| **3. 어떤 상태?** | 상위에서 control |
| **4. 어떤 Props?** | `type`, `value`, `onChange` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `select appearance-none border px-2 py-1 rounded` |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | type에 따라 option 목록 분기 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 옵션 변화 확인 가능 |

### 💡 핵심 로직
```tsx
const options = type === 'income' ? INCOME_CATEGORIES : EXPENSE_CATEGORIES;
```

---

## 🔹 PaymentMethodSelect

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 결제수단 선택 + 추가/삭제 모달 포함 |
| **2. 어디 위치?** | `components/form/PaymentMethodSelect.tsx` |
| **3. 어떤 상태?** | 상태: 선택된 방법, 모달 open |
| **4. 어떤 Props?** | `value`, `onChange` |
| **5. 어떤 훅?** | `usePaymentMethods()` (context/reducer) |
| **6. 스타일** | `dropdown`, `modal`, `backdrop` |
| **7. 재사용성** | 프로젝트 내에서 반복 사용 |
| **8. 조건부 렌더링?** | 모달 열림 여부 |
| **9. 외부 API 연결?** | paymentMethods context |
| **10. 테스트 가능성** | 옵션 추가/삭제 및 UI 동작 검증 가능 |

---

## 🔹 ContentInput

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 내역 설명 입력 (최대 32자) |
| **2. 어디 위치?** | `components/form/ContentInput.tsx` |
| **3. 어떤 상태?** | 상위 control |
| **4. 어떤 Props?** | `value`, `onChange` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `relative`, 좌측 카운터 표시 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 32자 초과 시 경고 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 글자 수 검증, 입력 제한 확인 가능 |

---

## 🔹 ConfirmButton

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 입력 완료 후 저장 동작 수행 |
| **2. 어디 위치?** | `components/form/ConfirmButton.tsx` |
| **3. 어떤 상태?** | 상위 상태 기반으로 활성화 여부 결정 |
| **4. 어떤 Props?** | `disabled`, `onClick` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `primary`, `disabled:opacity-50` |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | disabled 상태 |
| **9. 외부 API 연결?** | dispatch 동작 트리거 |
| **10. 테스트 가능성** | 클릭 시 핸들러 실행 여부 확인 가능 |

<br/>

---
