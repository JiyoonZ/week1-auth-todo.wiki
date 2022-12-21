# Assignment1
> 이메일과 비밀번호의 유효성 검사기능을 구현해주세요
- 이메일 조건: @ 포함
- 비밀번호 조건: 8자 이상
- 입력된 이메일과 비밀번호가 위 조건을 만족할 때만 버튼이 활성화 되도록 해주세요
- 보안 상 실제 사용하고 계신 이메일과 패스워드말고 테스트용 이메일, 패스워드 사용을 권장드립니다.


## 1. 이메일-비밀번호 유효성검사
- 회원가입시 비밀번호 확인 검사
> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/6411e0dd8104e4aa22d636d23bdf0a8539140807 <br/>
📄 src/utils/validation.js <br/>



## 2. 입력된 이메일과 비밀번호가 위 조건을 만족할때만 버튼이 활성화
- 기존회원과 신규회원을 나누고 조건에 따라 버튼을 활성화 시킴
- Auth.js 페이지컴포넌트에서 AuthForm.js 컴포넌트를 기존회원 신규회원 여부에따라 다르게 렌더링

> 🚩 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/767a5e51ced2917d65883aeebf8bee284032cdb7 <br/>
📄 src/pages/Auth.js <br/>

> 🚩 commit :  https://github.com/JiyoonZ/week1-auth-todo/commit/befa04d90e8c6dab708d5de08bed34072a366263 <br/>
📄 src/components/auth/AuthForm.js
