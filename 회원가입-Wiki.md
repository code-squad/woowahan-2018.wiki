# 회원가입 기능 
회원가입을 위한 api입니다. 
## api 사용법
``` 
url : /api/users
method : POST 

Parameters:
    username : String 
    email : String 
    password : String   <- Must contain at least one character, 
                           one numeric, and two special characters. 
                           Min size 10. 
``` 

## Response 
### On Success 
```
status-code: 200
body: {
    status : OK , 
    message : "성공적으로 가입했습니다."
}
```
### On Fail 
```
status-code: 400 (BAD REQUEST)
body: {
    status : FAIL , 
    message : {error message} 
}
```
### Error Messages 
- Invalid Email Format: 잘못된 이메일 포맷입니다.
- Empty Input: 값을 입력해주세요.
- Email Length Error: 이메일은 5자 이상, 30자 이하이어야 합니다.
- Invalid Password Format: 잘못된 비밀번호 포맷입니다.
- Password Length Error: 비밀번호는 10자 이상, 30자 이하이어야 합니다.

