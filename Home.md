## 🎯 프로젝트 목표

가게부 웹 앱을 구현하는 것이 이번 프로젝트의 메인 과제이지만  

컴포넌트, 그리고 상태 흐름 각각의 관점에서 어떻게 프로젝트를 설계할 지 깊이 고민하며 이러한 능력을 기르고  

더 나아가 개발 효율과 정확성을 높이기 위해 다양한 시행착오를 겪어보는 것이 이번 프로젝트의 목표입니다.

<br/>

## 📁 프로젝트 설계도

설계 과정에서 <a href="https://github.com/Nago730/fe-bye2money/wiki">동료 Nago가 정리해준 설계 가이드</a>를 참고했음을 밝힙니다.

### 📝 [프로젝트 백로그(해야할 일) 작성](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%9D-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B1%EB%A1%9C%EA%B7%B8(%ED%95%B4%EC%95%BC%ED%95%A0-%EC%9D%BC)-%EC%9E%91%EC%84%B1)

- UI 기획서를 바탕으로 각 기능별 해야할 일(스토리 포인트)을 정리합니다.

### 📈 [전역 데이터 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%88-%EC%A0%84%EC%97%AD-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%A4%EA%B3%84)

- 전역 데이터를 정의하고, 각각의 mock 데이터 구조를 생성합니다.

### 📂 [컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%82-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)

- UI 기획서를 바탕으로 각 영역을 어떻게 컴포넌트로 나눌 것인지 고민하고 설계합니다.

- 각 컴포넌트의 역할을 정리하고, 컴포넌트에 어떤 데이터가 필요할지 고민합니다.

- 각 컴포넌트 설계

  - 🧱 [Layout 및 내부 컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%A7%B1-Layout-%EB%B0%8F-%EB%82%B4%EB%B6%80-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)

  - 🧾 [NewEntryBar 및 하위 컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%A7%BE-NewEntryBar-%EB%B0%8F-%ED%95%98%EC%9C%84-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)

  - 🧾 [EntryList 및 관련 컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%A7%BE-EntryList-%EB%B0%8F-%EA%B4%80%EB%A0%A8-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)

  - 🧾 [CalendarPage 및 관련 컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%A7%BE-CalendarPage-%EB%B0%8F-%EA%B4%80%EB%A0%A8-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)

  - 📊 [StatsPage 및 관련 컴포넌트 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%8A-StatsPage-%EB%B0%8F-%EA%B4%80%EB%A0%A8-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84)


### 📂 [프로젝트 디렉토리 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%82-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EC%84%A4%EA%B3%84)

- 설계한 컴포넌트 구조와 정리한 백로그를 바탕으로 디렉토리 설계, 라우팅 및 URL 설계를 작성합니다.

- 내가 원하는 디렉토리 구조를 생각해보고, 잘 알려진 여러 FE 디렉토리 구조 중 원하는 방식을 취사 선택합니다.  

  <a href="https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%94%8D-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EC%84%A4%EA%B3%84-%EA%B8%B0%EC%A4%80%EC%9D%84-%EC%84%B8%EC%9A%B0%EA%B8%B0-%EC%9C%84%ED%95%9C-5%EA%B0%80%EC%A7%80-%EC%9E%90%EB%AC%B8-%EC%A7%88%EB%AC%B8">🔍 디렉토리 설계 기준을 세우기 위한 5가지 자문 질문</a>

- 해당 방식을 선택한 이유와 장단점을 알아봅니다.

### [📄 데이터 흐름 설계](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%9D%90%EB%A6%84-%EC%84%A4%EA%B3%84)

- 컴포넌트에 쓰일 상태의 흐름을 설계합니다.

- 기존에 정의해둔 전역 데이터를 어떤 컴포넌트에서 어떻게 활용할 지 고민하고 정리합니다.

<!--
### 📋 [최종 설계도 작성]()

- 위 과정해서 진행한 설계를 바탕으로 이번 프로젝트를 어떻게 구현할 것인지를 작성하는 '설계도'를 작성합니다.

- 각각의 기능별 설계 내용을 포함합니다.
-->

<br/>

## 🖋️ [학습 일지 (고민과 해결)](https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%96%8B%EF%B8%8F-%ED%95%99%EC%8A%B5-%EC%9D%BC%EC%A7%80-(%EA%B3%A0%EB%AF%BC%EA%B3%BC-%ED%95%B4%EA%B2%B0))

- 프로젝트를 진행했던 고민과 해결 과정을 기록해두었습니다.

<br/>

## ⚠️ ERROR Note & 고민 기록

- <a href="https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%9A-%60fetch---Promise%60---%60Context-API---useReducer%60-%EA%B8%B0%EB%B0%98-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%9C-%EB%B0%B0%EA%B2%BD">📚 `fetch Promise` `Context API useReducer` 기반 구조를 선택한 배경</a>
- <a href="https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%9A-Tailwind-CSS%EA%B0%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90-%EC%A0%81%EC%9A%A9%EB%90%98%EC%A7%80-%EC%95%8A%EC%9D%80-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0">📚 Tailwind CSS가 프로젝트에 적용되지 않은 문제 해결</a>
- <a href="https://github.com/SangYoonLee1231/fe-bye2money/wiki/%F0%9F%93%9A-JSON-Server-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95">📚 JSON 서버 에러 해결 과정</a>

<!-- * [📚 ]() -->

<br/>
