Welcome to the joytown wiki!


# Auth

## 로그인
### POST `/api/v1/auth`

parameters
```
email: string;
password: string;
```

response
```
ok: true,
data: {
  ...User,
  access_token: string;
}
```

사용자를 찾을 수 없음
```
ok: false,
code: 'USER__NOT_FOUND',
```

비밀번호가 틀림
```
ok: false,
code: 'AUTH__PASSWORD_IS_INCORRECT',
```


## 로그아웃
### DELETE `/api/v1/auth`

- No params

- `200 OK`
```
true
```

## 비밀번호 재설정
### PATCH `/api/v1/auth`

## 계정 찾기


# User

## 회원가입
### POST `/api/v1/user`

parameter
```
name: string;
password: string;
email: string;
```

status: `200`: 성공
```
name: string;
password: string;
email: string;
```

status: `400`: 잘못 된 요청

status: `409`: 이미 존재하는 회원

