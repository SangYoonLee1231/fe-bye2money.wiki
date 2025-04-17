
Wise Wallet의 Calendar 화면은 선택한 월의 수입/지출 내역을 일자별로 시각화한 달력을 제공합니다. 각 날짜 셀에는 해당 일자의 총합과 간단한 시각 표시가 포함됩니다.

```
src/
└── features/
    └── calendar/
        ├── CalendarPage.tsx
        └── components/
            ├── CalendarGrid.tsx
            ├── DayCell.tsx
            └── MonthlySummaryBar.tsx
```

---

## 🔹 CalendarPage

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 달력형 UI로 수입/지출 내역을 일자별로 확인 |
| **2. 어디 위치?** | `features/calendar/CalendarPage.tsx` |
| **3. 어떤 상태?** | 전역 상태: `entries[]`, `currentMonth` |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useCalendarData()`, `useMemo()` |
| **6. 스타일** | 월간 달력 레이아웃 (`grid-cols-7`) |
| **7. 재사용성** | 날짜 기반 시각화에 활용 가능 |
| **8. 조건부 렌더링?** | 해당 월에 포함되지 않은 날짜는 흐리게 처리 |
| **9. 외부 API 연결?** | 전역 상태 기반 렌더링 |
| **10. 테스트 가능성** | 날짜 셀 수, 금액 출력 여부 확인 가능 |

### 💡 핵심 로직
```ts
// 해당 월의 시작일, 끝일 계산
const start = startOfMonth(currentMonth);
const end = endOfMonth(currentMonth);

// 각 날짜별 내역 추출
const dailySummary = groupBy(entries, 'date'); // { '2025-04-02': [..] }
```

---

## 🔹 CalendarGrid

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 7x6 그리드로 달력 렌더링 |
| **2. 어디 위치?** | `features/calendar/components/CalendarGrid.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | `days[]` 배열 |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | `grid grid-cols-7 gap-1` |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | today 강조, 이전/다음달 날짜 흐림 처리 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 렌더된 셀 수, 오늘 강조 여부 확인 가능 |

---

## 🔹 DayCell

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 달력의 단일 날짜 셀 |
| **2. 어디 위치?** | `features/calendar/components/DayCell.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | `date`, `income`, `expense`, `isToday`, `isCurrentMonth` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | border, bg highlight, 금액 표시 색상 구분 |
| **7. 재사용성** | 다양한 달력형 UI에 사용 가능 |
| **8. 조건부 렌더링?** | today 배경 강조, 수입/지출 조건부 표시 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 금액 합 표시, 날짜 클릭 동작 등 테스트 가능 |

### 💡 핵심 로직
```tsx
<div className={isToday ? 'bg-indigo-100' : ''}>
  <span>{day}</span>
  <div className="text-green-600">{income.toLocaleString()}</div>
  <div className="text-red-500">{expense.toLocaleString()}</div>
</div>
```

---

## 🔹 MonthlySummaryBar

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 달력 하단에 총합 요약 표시 |
| **2. 어디 위치?** | `features/calendar/components/MonthlySummaryBar.tsx` |
| **3. 어떤 상태?** | 전역 entries 기반 계산 |
| **4. 어떤 Props?** | `totalIncome`, `totalExpense` |
| **5. 어떤 훅?** | `useMemo()` |
| **6. 스타일** | `flex justify-around bg-white shadow py-2` |
| **7. 재사용성** | 다른 페이지에도 사용 가능 |
| **8. 조건부 렌더링?** | 값이 없을 때 placeholder 처리 가능 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 금액 출력, 스타일 조건 등 테스트 가능 |

---

