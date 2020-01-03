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
            "id": 1,
            "grade": "최고급호텔(STRING)",
            "cost": 31,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 2,
            "grade": "저가호텔(STRING)",
            "cost": 31,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 3,
            "grade": "최고급호텔",
            "cost": 418102,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 4,
            "grade": "고급호텔",
            "cost": 190999,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 5,
            "grade": "최고급호텔",
            "cost": 418102,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 6,
            "grade": "최고급호텔",
            "cost": 418102,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 7,
            "grade": "최고급호텔",
            "cost": 418102,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 8,
            "grade": "일반호텔",
            "cost": 114134,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 9,
            "grade": "일반호텔",
            "cost": 114134,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 10,
            "grade": "저가호텔",
            "cost": 82689,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 11,
            "grade": "저가호텔",
            "cost": 82689,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 12,
            "grade": "저가호텔",
            "cost": 82689,
            "count": 1,
            "TripId": 1
        },
        {
            "id": 13,
            "grade": "최고급호텔",
            "cost": 418102,
            "count": 1,
            "TripId": 1
        }
    ],
    "success": true
}

```
##### FAIL 1 : TripId에 해당하는 호텔이 없을 경우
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

