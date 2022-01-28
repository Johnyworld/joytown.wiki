Welcome to the joytown wiki!


# Auth

## 로그인
**POST `/api/v1/auth`**

parameter
```
email: string;
password: string;
```

response
```
...User;
access_token: string;
```

errors
|status|error|response|
|:---|:---|:---|
|400|Bad Request|잘못 된 요청
|403|Forbidden|비밀번호가 틀림
|404|Not Found|사용자를 찾을 수 없음

## 로그아웃
**DELETE `/api/v1/auth`**

## 비밀번호 재설정
**PATCH `/api/v1/auth`**

## 계정 찾기


# User

## 회원가입
**POST `/api/v1/user`**

parameter
```
name: string;
password: string;
email: string;
```

response
```
name: string;
password: string;
email: string;
```
|status|error|response|
|:---|:---|:---|
|400|Bad Request|잘못 된 요청
|409|Conflict|이미 존재하는 회원


***

***
