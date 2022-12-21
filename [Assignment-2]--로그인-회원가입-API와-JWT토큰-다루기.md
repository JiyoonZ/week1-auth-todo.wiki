# Assignment 2
> 로그인 API를 호출하고, 올바른 응답을 받았을 때 /todo 경로로 이동해주세요
- 로그인 API는 로그인이 성공했을 시 Response Body에 JWT를 포함해서 응답합니다.
- 응답받은 JWT는 로컬 스토리지에 저장해주세요

### 1. 토큰 세팅하기
- util/authToken.js 에서 토큰을 로컬스토리지에 저장/삭제 및 토큰 받아오기

📄 util/authToken.js <br/>
- `getToken`, `setToken`, `removeToken` (로그아웃)
```javascript

const storage = window.localStorage;

export const TOKEN_KEY = 'auth-token';

export const setToken = (value) => {
  storage.setItem(TOKEN_KEY, value);
};

export const getToken = () => {
  const token = storage.getItem(TOKEN_KEY);
  return token;
};

export const removeToken = () => {
  storage.removeItem(TOKEN_KEY);
};
```
> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/7b93487798cc0c52bf6a3513196263d0450d5b53 <br/>
📄 util/authToken.js<br/>

### 2. 로그인/회원가입 api
- axios 라이브러리 사용 : 모든 요청마다 토큰을 담아서 보내기 ( util/authToken.js/getToken 함수사용)
- 로그인/회원가입 api 작성하기

> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/168575e61c3fa10bbae5746d9b6e39f6c74286d5 <br/>
📄 api/axios.js <br/>
📄 api/api.js <br/>

### 3. 로그인 페이지에서 회원가입/로그인 
- 회원가입 api 호출
- 로그인 api 호출 성공시 받은 JWT 토큰을 로컬스토리지에 세팅 
- todo로 경로 이동하기 

📄 components/authForms.js
- `submitHandler` 함수
  - input 양식을 제출했을때 
  - 기존회원 : 로그인 요청 보내기, 토큰 로컬스토리지에 저장, todo로 리다이렉트
  - 신규회원 : 회원가입 요청 보내기, 로그인-회원가입페이지를 구분하는 상태를 변경, root 경로로 이동
```javascript
  const sumbitHandler = async (evt) => {
    evt.preventDefault();
    const postVal = { email: values.email, password: values.password };
    if (existUser) {
      // 기존회원 로그인
      const resp = await Signin(postVal);
      setToken(resp.data.access_token);
      navigate('/todo');
    } else {
      //회원가입일때
      await Signup(postVal);
      isUser();
      window.location.href = '/';
    }
  };
```
> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/7b93487798cc0c52bf6a3513196263d0450d5b53 <br/>
📄 components/authForms.js/<br/>
