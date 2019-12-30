# 간식 및 주류 추가하기

***

## [POST] ~/citys/:CityId/Snack

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|name|string|snack 이름|
|cost|int|가격|

### Response - body
##### SUCCESS 

```
{
    "status": 200,
    "data": {
        "id": 1,
        "name": "흑당버블티",
        "cost": 1200,
        "CityId": "6"
    },
    "success": true
}
```
##### FAIL 1 : 필요한 값이 하나이상 없을때
```
{
    "status": 400,
    "message": "필요한 값이 없습니다",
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