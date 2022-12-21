# 1주차 과제
동료학습을 통해서 팀에서 생각한 원티드 프리온보딩 프론트엔드 인턴십 선발 과제의 Best Pratice를 만들고 제출


# 프로젝트 구조
```
📦 src
├── 📂 api
├── 📂 components
│   ├── 📂 auth
│   │    ├── 📄 AuthForm
│   │    └── 📄 style
│   ├── 📂 todo
│   │    ├── 📄 TodoForm
│   │    └──  📄 TodoItem
├── 📂 pages
│   ├── 📄 Auth
│   └── 📄 Todo
├── 📂 routes
├── 📂 styles
├── 📂 utils
├── 📄 App
└── 📄 index
```

styles > theme.js
- styled-component 에서 prop으로 사용할 수 있도록 전체적인 테마색상을 지정
- index.js 에 ThemeProvidr 로 설정했습니다.

styles > GlobalStyle.js
- 크롬 기본 스타일을 Reset 하고 배경색을 테마색으로 적용
- App.js 에 적용하여 모든 어플리케이션에 적용시켰습니다.

styles > Container.js
- 모든 페이지에 공통으로 적용되는 Container 컴포넌트입니다.

> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/4447376bd45e4296cb316f4d8c25f1cf0d2fd3ca <br/>
📄 src/styles/theme.js <br/>
📄 src/styles/GlobalStyle.js <br/>
📄 src/styles/Container.js <br/>

> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/b0ebb14014cba8739c964a6fe1ecbf4cddb6249a <br/>
📄 src/index.js <br/>
📄 src/app.js <br/>
