# 로그인

***

## [POST] ~/users/signin

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|email|string|이메일 주소|
|password|string|비밀번호|

### Response - body
##### SUCCESS 

```
{
    "status": 200,
    "message": "로그인 성공",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Imp1aGVAZ21haWwuY29tIiwicGFzc3dvcmQiOiIxMyIsImlhdCI6MTU3Nzg4NDUxOH0.wpY3VMHCbQqhZ5WT5tAu29Ic0ff_9yPl7TJS8cdRxDU"
    },
    "success": true
}
```
##### FAIL 1 : 필요한 값이 하나이상 없을때
```
{
    "status": 400,
    "message": "필요한 값이 없습니다, password",
    "success": false
}
```

##### FAIL 2 : 서버 내부 오류
```
{
    "json": {
        "status": 500,
        "success": false
    }
}