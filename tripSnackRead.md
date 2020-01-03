# 여행별 간식 및 주류 조회하기
***

## [GET] ~/tripSnack/:TripId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|

### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 중 먹을 간식들을 조회했습니다.",
    "data": [
        {
            "grade": "디저트",
            "count": "3",
            "cost": 21000
        },
        {
            "grade": "카페",
            "count": "5",
            "cost": 10000
        }
    ],
    "success": true
}
```
##### FAIL 1 : TripId에 해당하는 간식 및 주류가 없을 경우
```
{
    "status": 204,
    "message": "정보가 없습니다.",
    "success": false
}

##### FAIL 2 : 내부 서버 오류
```
{
    "status": 500,
    "message": "서버 내부 오류",
    "success": false
}
```

