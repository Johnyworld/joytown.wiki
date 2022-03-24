[데이터 모델 참고](https://drawsql.app/johnyworld/diagrams/joytown)

# Auth

## 로그인
**POST `/api/auth`**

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

---

# User

## 회원가입
**POST `/api/user`**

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


## 유저 정보 변경
**PATCH `/api/user`**

parameter
```
...User;
required id: number;
never email: string;
```

response
```
User;
```
|status|error|response|
|:---|:---|:---|
|404|Not Found|사용자를 찾을 수 없음


## 비밀번호 찾기
**POST `/api/user/password`**

이메일로 <비밀번호 재설정 페이지> 링크를 전송합니다. 링크에는 <비밀번호 변경 코드>가 존재합니다.
<비밀번호 재설정 페이지>에 접속하면 해당 코드를 [비밀번호 재설정](#user-content-비밀번호-재설정) API로 전송합니다.

parameter
```
email: string;
```

response
```
true
```
|status|error|response|
|:---|:---|:---|
|404|Not Found|사용자를 찾을 수 없음


## 비밀번호 코드 유효성 확인
**GET `/api/user/password`**

<비밀번호 변경 코드>를 받아 유효한 코드인지 확인합니다.

parameter
```
code: string;
```

response
```js
expiredAt: string; // Datetime as ISOString
```
|status|error|response|
|:---|:---|:---|
|404|Not Found|유효하지 않은 코드


## 비밀번호 재설정
**PUT `/api/user/password`**

parameter
```
code: string;
password: string;
```

response
```
email: string;
```
|status|error|response|
|:---|:---|:---|
|400|Bad Request|비밀번호 양식에 맞지 않음
|404|Not Found|유효하지 않은 코드