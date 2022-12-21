# Assignment3
> 로그인 여부에 따른 리다이렉트 처리를 구현해주세요
- 로컬 스토리지에 토큰이 있는 상태로 / 페이지에 접속한다면 /todo 경로로 리다이렉트 시켜주세요
- 로컬 스토리지에 토큰이 없는 상태로 /todo페이지에 접속한다면 / 경로로 리다이렉트 시켜주세요


### 1. 토큰여부에 따라 액세스 제한하기
- PrivateRoute : 토큰이 없다면 로그인 페이지로 리다이렉트, 있다면 자식라우터가(`Todo`) 라우팅 되도록함
- PublicRoute : 토큰이 없다면 자식라우터가(`Auth`) 라우팅되도록하고, 있다면 todo 페이지로 리다이렉트

> 🚩commit : https://github.com/JiyoonZ/week1-auth-todo/commit/eac4e063cb080911a07f8c7835a8e47779c50ef1 <br/>
📄 src/routes/PrivateRoute.js <br/>
📄 src/routes/PublicRoute.js <br/>
📄 src/routes/Router.js <br/>