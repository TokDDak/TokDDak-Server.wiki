# 여행별 식사 조회하기
***

## [GET] ~/tripFood/:TripId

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
    "message": "여행 중 먹을 식사들을 조회했습니다.",
    "data": [
        {
            "id": 1,
            "grade": "고급음식점",
            "cost": 20,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 2,
            "grade": "일반음식점",
            "cost": 30,
            "count": 3,
            "TripId": 1
        },
        {
            "id": 3,
            "grade": "고급음식점",
            "cost": 20,
            "count": 2,
            "TripId": 1
        },
        {
            "id": 4,
            "grade": "일반음식점",
            "cost": 30,
            "count": 3,
            "TripId": 1
        }
    ],
    "success": true
}

```
##### FAIL 1 : TripId에 해당하는 식사가 없을 경우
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

