# 여행별 숙박 조회하기
***

## [GET] ~/tripHotel/:TripId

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
    "message": "여행 중 묵을 숙박들을 조회했습니다.",
    "data": [
        {
            "grade": "고급호텔",
            "count": "2",
            "cost": 190999
        },
        {
            "grade": "일반호텔",
            "count": "2",
            "cost": 114134
        },
        {
            "grade": "저가호텔",
            "count": "3",
            "cost": 82689
        },
        {
            "grade": "최고급호텔",
            "count": "8",
            "cost": 418102
        }
    ],
    "success": true

```
##### FAIL 1 : TripId에 해당하는 호텔이 없을 경우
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

