## 📚 Tailwind CSS가 프로젝트에 적용되지 않은 문제 해결

### **🤔 고민 상황**

- Tailwind CSS가 적용되지 않아 Layout 컨포넌트를 적용하는 UI에서 전혀 적용 되지 않는 문제 발생

```ts
<div className="w-full h-[13.5rem] bg-colorchip-80 flex justify-between items-center px-4">
```

---

### 📌 문제 원인 발암

메시지:

```
[plugin:vite:css] Failed to load PostCSS config (searchPath: ...): [ReferenceError] module is not defined in ES module scope
```

---

### 📦 에러 해결과 관련된 유용한 개발 객념

- Vite 프로젝트가 `package.json` 에 `"type": "module"` 설정을 가지고 있을 경우
- `postcss.config.js`의 CommonJS 문맥 (`module.exports`) 은 오류 발생
- Tailwind v4의 경우, `tailwindcss`만으로는 PostCSS 플랫시마드로 사용 불가 => `@tailwindcss/postcss` 필요

---

### ✅ 해결 방법:

#### 1) PostCSS 플랫시마드 변경

```bash
npm install -D @tailwindcss/postcss
```

#### 2) postcss.config.cjs 로 파일 툴면을 .cjs 확장자로 변경

```js
// postcss.config.cjs
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
    autoprefixer: {},
  },
};
```

#### 3) CSS에 `@tailwind` 정의 확인

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### 4) 개발 서버 다시 시작

```bash
npm run dev
```

<br/>

