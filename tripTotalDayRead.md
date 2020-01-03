# 여행별 여행 총 일수 조회하기
***

## [PUT] ~/trips/totalDay/:TripId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Parameters
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|TripId|INTEGER|TripSnack의 FK|

### Request-Body

### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 일수를 조회합니다.",
    "data": {
        "totalDay": 21
    },
    "success": true
}

```
##### FAIL 1 : TripId에 해당하는 여행 일수가 없을 때
```
{
    "status": 204,
    "message": "정보가 없습니다.",
    "success": false
}
```
##### FAIL 2 : 내부 서버 오류
```
{
    "status": 500,
    "message": "서버 내부 오류",
    "success": false
}
```

