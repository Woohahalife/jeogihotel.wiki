## 💡End Point

HTTP Method | URI | Descriptions
 -- | -- | -- 
POST | public-api/v1/member/join | 회원가입
POST | public-api/v1/member/login | 로그인
GET | public-api/v1/member/logout | 로그 아웃

## ℹ️ Detail

### 회원가입 (public-api/v1/member/join)

#### Request parameters

Parameter | Type | Description
-- | -- | --
email | string | member의 이메일입니다.
password | string | member의 비밀번호입니다.
name | string | member의 이름입니다.
phoneNumber | string | member의 전화번호입니다.

#### Response

```json
{
  "isSuccess": true,
  "statusCode": 200,
  "message": "요청에 성공했습니다.",
  "status": "SUCCESS",
  "data": {
    "email": "string",
    "password": "$2a$10$LDFYWwlo49gr1xw5zLIJDeGxbQDr5G8lPU00ki/Qt8RXsPxX1kbwG",
    "name": "string"
  }
}
```

### 로그인 (public-api/v1/member/login)

#### Request parameters

Parameter | Type | Description
-- | -- | --
email | string | member의 이메일입니다.
password | string | member의 비밀번호입니다.

#### Response

```json
{
  "isSuccess": true,
  "statusCode": 200,
  "message": "요청에 성공했습니다.",
  "status": "SUCCESS",
  "data": {
    "secretKey": "eyJhbGciOiJIUzI1NiJ9.eyJlbWFpbCIxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "grantType": "Bearer",
    "expiredIn": 600000
  }
}
```
- secretKey : 발급된 토큰값
- accessToken의 유효 시간은 600000ms -> 10분으로 설정했습니다.
- Oauth 양식대로 토큰을 헤더에 올리실 때 Authorization: `Bearer 'secretKey'` 으로 올리셔야 합니다.