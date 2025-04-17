
```
src/
└── features/
    └── entries/
        └── components/
            ├── EntryList.tsx
            ├── ListHeader.tsx
            ├── DailyGroup.tsx
            ├── EntryItem.tsx
            └── DeleteEntryModal.tsx
```

Wise Wallet의 EntryList는 월별 내역을 일자별로 묶어 시각화하는 메인 리스트 영역입니다. 필터링, 수정/삭제, 그룹화 로직이 중심이 됩니다.

---

## 🔹 EntryList

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 선택된 월의 수입/지출 내역을 리스트 형태로 보여줌 |
| **2. 어디 위치?** | `features/entries/components/EntryList.tsx` |
| **3. 어떤 상태?** | 전역 상태: entries[], filter(수입/지출 체크 여부) |
| **4. 어떤 Props?** | 없음 (전역 상태 기반) |
| **5. 어떤 훅?** | `useEntryState()`, `useMemo()` |
| **6. 스타일** | 리스트: gap-4, border-t, section padding 등 |
| **7. 재사용성** | 내부 일별 그룹, 아이템은 모듈화 가능 |
| **8. 조건부 렌더링?** | 필터 조건, 일자별 존재 여부 |
| **9. 외부 API 연결?** | 없음 (context 기반) |
| **10. 테스트 가능성** | 필터링, 정렬, 일자 그룹핑 확인 가능 |

### 💡 핵심 로직
```ts
// 필터링 및 정렬
const filtered = entries.filter(e => (filter.income && e.type === 'income') || (filter.expense && e.type === 'expense'));
const sorted = filtered.sort((a, b) => new Date(b.date) - new Date(a.date));

// 일자별 그룹핑
const grouped = groupBy(sorted, 'date'); // { '2025-04-01': [...], '2025-04-02': [...] }
```

---

## 🔹 ListHeader

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 총 건수, 월별 총합(수입/지출) 표시 + 체크박스로 필터 제어 |
| **2. 어디 위치?** | `features/entries/components/ListHeader.tsx` |
| **3. 어떤 상태?** | 전역 상태 사용 (entries, filter) |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useEntryState()`, `useDispatch()` |
| **6. 스타일** | `flex justify-between items-center p-2` |
| **7. 재사용성** | 제한적 |
| **8. 조건부 렌더링?** | 체크 상태에 따라 텍스트 회색 처리 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 체크박스 상태 전환 → 필터 상태 변화 확인 가능 |

---

## 🔹 DailyGroup

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 같은 날짜의 내역들을 묶어 보여주는 그룹 |
| **2. 어디 위치?** | `features/entries/components/DailyGroup.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | `date`, `entries[]` |
| **5. 어떤 훅?** | `useMemo()` (일별 총합 계산) |
| **6. 스타일** | 일자 헤더 + EntryItem list |
| **7. 재사용성** | 다른 앱에도 유사한 그룹 컴포넌트 활용 가능 |
| **8. 조건부 렌더링?** | 지출/수입 각각 표시 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 날짜 헤더 표시, EntryItem 수량 확인 가능 |

---

## 🔹 EntryItem

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 개별 수입/지출 내역 표시 |
| **2. 어디 위치?** | `features/entries/components/EntryItem.tsx` |
| **3. 어떤 상태?** | hover 여부 (로컬), selected 여부 (전역) |
| **4. 어떤 Props?** | entry 객체, onSelect(), onDelete() |
| **5. 어떤 훅?** | `useState` (hover) |
| **6. 스타일** | 배경 hover 시 white, 삭제 버튼 float in |
| **7. 재사용성** | 유사한 아이템 카드에도 가능 |
| **8. 조건부 렌더링?** | hover 시 삭제 버튼 표시 |
| **9. 외부 API 연결?** | 삭제 dispatch |
| **10. 테스트 가능성** | hover / 클릭 시 선택 여부, 삭제 가능성 확인 |

### 💡 핵심 로직
```ts
// 선택 or 삭제
<div onClick={() => onSelect(entry)}>...</div>
<button onClick={() => onDelete(entry.id)}>삭제</button>
```

---

## 🔹 DeleteEntryModal

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 내역 삭제 시 확인 모달 제공 |
| **2. 어디 위치?** | `components/modal/DeleteEntryModal.tsx` |
| **3. 어떤 상태?** | open 여부, 대상 id |
| **4. 어떤 Props?** | `entry`, `onConfirm`, `onCancel` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | 중앙 모달, 어두운 배경 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | open 여부 |
| **9. 외부 API 연결?** | 삭제 dispatch |
| **10. 테스트 가능성** | confirm → dispatch 실행 확인 가능 |

---


