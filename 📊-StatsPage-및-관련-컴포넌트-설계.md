
Wise Wallet의 통계 페이지는 월간 지출 데이터를 카테고리 기준으로 분석하고, 소비 비율, 추이, 상세 내역을 시각적으로 제공합니다.


```
src/
└── features/
    └── stats/
        ├── StatsPage.tsx
        └── components/
            ├── MonthlyTotal.tsx
            ├── CategoryBarChart.tsx
            ├── CategoryAccordionList.tsx
            ├── CategoryItem.tsx
            ├── TrendChart.tsx
            └── CategoryDetailList.tsx
```


---

## 🔹 StatsPage

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 월별 지출 통계를 시각화하고 카테고리별로 분석 가능하게 함 |
| **2. 어디 위치?** | `features/stats/StatsPage.tsx` |
| **3. 어떤 상태?** | 전역 상태: entries, currentMonth |
| **4. 어떤 Props?** | 없음 |
| **5. 어떤 훅?** | `useStatsData()`, `useMemo()` |
| **6. 스타일** | 세로 column 구성, padding, scroll 가능 |
| **7. 재사용성** | 내부 컴포넌트 모듈화 |
| **8. 조건부 렌더링?** | 카테고리 데이터 없을 경우 empty 상태 |
| **9. 외부 API 연결?** | 전역 상태로부터 파생 |
| **10. 테스트 가능성** | 출력 수, 비율 정렬 여부, 애니메이션 테스트 등 가능 |

---

## 🔹 MonthlyTotal

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 해당 월 전체 지출합계 표시 |
| **2. 어디 위치?** | `features/stats/components/MonthlyTotal.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | `totalExpense` |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | 중앙 정렬, 텍스트 강조 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 없음 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 숫자 출력 및 스타일 확인 가능 |

---

## 🔹 CategoryBarChart

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 카테고리별 소비 비율을 바차트로 시각화 |
| **2. 어디 위치?** | `features/stats/components/CategoryBarChart.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | 카테고리별 { name, value, ratio } 배열 |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | bar width: % 기반, 색상 분리 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 카테고리 0개 시 빈 컴포넌트 처리 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 비율 기반 width 정확성 테스트 가능 |

---

## 🔹 CategoryAccordionList

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 카테고리 리스트를 클릭하면 상세 소비추이 및 내역 표시 |
| **2. 어디 위치?** | `features/stats/components/CategoryAccordionList.tsx` |
| **3. 어떤 상태?** | 열린 카테고리 id (local state) |
| **4. 어떤 Props?** | 카테고리별 summary + detail |
| **5. 어떤 훅?** | `useState`, `useMemo` |
| **6. 스타일** | accordion animation, border, padding |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 펼침 여부 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 펼침 toggle, 상세 내역 수 확인 가능 |

---

## 🔹 CategoryItem (내부)

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 한 카테고리의 소비 추이 + 상세 내역 표시 |
| **2. 어디 위치?** | `features/stats/components/CategoryItem.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | category 이름, 최근 6개월 trend, 해당 내역[] |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | 그래프 위 + 리스트 아래 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 데이터 유무 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 그래프 점 개수, 리스트 길이 확인 가능 |

---

## 🔹 TrendChart

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 최근 6개월간 해당 카테고리 소비 추이 시각화 |
| **2. 어디 위치?** | `features/stats/components/TrendChart.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | { month, amount }[] 배열 |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | 막대 or 선 그래프 |
| **7. 재사용성** | 예 |
| **8. 조건부 렌더링?** | 데이터 0개 처리 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | 막대 길이, y축 정규화 테스트 가능 |

---

## 🔹 CategoryDetailList

| 항목 | 설명 |
|------|------|
| **1. 왜 필요한가?** | 해당 카테고리의 수입/지출 상세 내역 표시 |
| **2. 어디 위치?** | `features/stats/components/CategoryDetailList.tsx` |
| **3. 어떤 상태?** | 없음 |
| **4. 어떤 Props?** | entry[] |
| **5. 어떤 훅?** | 없음 |
| **6. 스타일** | 일반 리스트 형식 |
| **7. 재사용성** | EntryList와 유사 |
| **8. 조건부 렌더링?** | 항목 유무 |
| **9. 외부 API 연결?** | 없음 |
| **10. 테스트 가능성** | entry 수, 금액 합계 등 확인 가능 |

---

