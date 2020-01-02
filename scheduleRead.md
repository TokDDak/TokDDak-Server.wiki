# 여행별 모든 일정 보기
***

## [GET] ~/schedules/:TripId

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
    "message": "TRIP ID로 일정 조회 성공",
    "data": [
        {
            "id": 9,
            "day": 3,
            "cost": 1000,
            "category": "간편식",
            "content": "맥날",
            "createdAt": "2020-01-02T03:58:53.000Z",
            "updatedAt": "2020-01-02T03:58:53.000Z",
            "TripId": 1
        },
        {
            "id": 10,
            "day": 1,
            "cost": 10000,
            "category": "고급음식점",
            "content": "소고기",
            "createdAt": "2020-01-02T03:59:13.000Z",
            "updatedAt": "2020-01-02T03:59:13.000Z",
            "TripId": 1
        }
    ],
    "success": true
}
```
##### FAIL 1 : TripId 값이 들어오지 않았을 경우
```
{
    "json": {
        "status": 404,
        "message": "필요한 값이 없습니다",
        "success": false
    }
}
```

##### FAIL 2 : TripId에 해당하는 여행이 없을 경우
```
{
    "status": 204,
    "message": "TripId에 해당하는 여행이 없습니다",
    "success": false
}
```

##### FAIL 3 : 내부 서버 오류
```
{
    "status": 500,
    "message": "TRIP ID로 일정 조회 실패",
    "success": false
}
```

