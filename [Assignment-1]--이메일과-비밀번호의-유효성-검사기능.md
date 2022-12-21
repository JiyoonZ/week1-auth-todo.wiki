# Assignment1
> 이메일과 비밀번호의 유효성 검사기능을 구현해주세요
- 이메일 조건: @ 포함
- 비밀번호 조건: 8자 이상
- 입력된 이메일과 비밀번호가 위 조건을 만족할 때만 버튼이 활성화 되도록 해주세요
- 보안 상 실제 사용하고 계신 이메일과 패스워드말고 테스트용 이메일, 패스워드 사용을 권장드립니다.


## 1. 이메일-비밀번호 유효성검사
- 회원가입시 비밀번호 확인 검사

📄 src/utils/validation.js
- `validation` : 로그인시 유효성 검사
- `validationSignUp` : 회원가입시 비밀번호 이중확인

```javascript
/**
 * 로그인시 아이디와 비밀번호 유효성검사
 * @param values email과 password 값을 가지는 객체
 * @returns 통과하면 true를 반환
 */
export const validation = (values) => {
  if (values.email.match(/@/) && values.password.length >= 8) {
    return true;
  } else {
    return false;
  }
};

/**
 * 회원가입시 비밀번호 확인해주는 함수
 * @param values email과 password 값을 가지는 객체
 * @returns 비밀번호와 비밀번호 확인이 일치하면 true 반환
 */
export const validationSignUp = (values) => {
  if (values.password === values.checkPassword) {
    return true;
  }
  return false;
};
```
> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/6411e0dd8104e4aa22d636d23bdf0a8539140807 <br/>
📄 src/utils/validation.js <br/>



## 2. 입력된 이메일과 비밀번호가 위 조건을 만족할때만 버튼이 활성화
- 기존회원과 신규회원을 나누고 조건에 따라 버튼을 활성화 시킴
- Auth.js 페이지컴포넌트에서 AuthForm.js 컴포넌트를 기존회원 신규회원 여부에따라 다르게 렌더링

📄 Auth.js
- `existUser` 라는 기존회원 여부를 `상태관리`하여 로그인/회원가입 페이지를 구분

```javascript
 // 기존 회원인지 판단
  const [existUser, setExistUser] = useState(true);
  /**
   * 회원가입-로그인 상태 변경
   */
  const isUser = () => {
    setExistUser((prev) => !prev);
  };
```

📄 src/components/auth/AuthForm.js
- `disabledHandler` 함수 
  - 유효성검사가 통과되었다는 가정하에
  - 기존회원이라면 활성화, 신규회원이라면 비밀번호 확인 검사까지 진행 => 통과했다면 활성화

```javascript
  const disabledHandler = () => {
    if (validation(values)) {
      return existUser ? false : validationSignUp(values) ? false : true;
    }
    return true;
  };
```

> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/767a5e51ced2917d65883aeebf8bee284032cdb7 <br/>
📄 src/pages/Auth.js <br/>

> 🚩 commit :  https://github.com/JiyoonZ/week1-auth-todo/commit/befa04d90e8c6dab708d5de08bed34072a366263 <br/>
📄 src/components/auth/AuthForm.js
