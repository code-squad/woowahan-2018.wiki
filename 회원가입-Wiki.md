# 회원가입 기능 
회원가입을 위한 api입니다. 
## api 사용법
``` 
url : /api/users
method : POST 

Parameters:
    username : String 
    email : String 
    password : String 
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
status-code: 400
body: {
    status : FAIL , 
    message : {error message} 
}
```