# 여행의 일차별 모든 일정 보기
***

## [GET] ~/schedules/:TripId/:day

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
    "message": "DAY로 일정 조회 성공",
    "data": [
        {
            "id": 9,
            "day": 3,
            "cost": 1000,
            "category": "식당",
            "content": "간편식",
            "createdAt": "2020-01-02T03:58:53.000Z",
            "updatedAt": "2020-01-02T03:58:53.000Z",
            "TripId": 1
        },
        {
            "id": 11,
            "day": 3,
            "cost": 100000,
            "category": "숙소",
            "content": "고급호텔",
            "createdAt": "2020-01-02T03:58:53.000Z",
            "updatedAt": "2020-01-02T03:58:53.000Z",
            "TripId": 1
        }
    ],
    "success": true
}
```
##### FAIL 1 : TripId or day 값이 들어오지 않았을 경우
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
    "message": "TripId이나 day에 해당하는 여행이 없습니다",
    "success": false
}
```

##### FAIL 3 : 내부 서버 오류
```
{
    "status": 500,
    "message": "서버 내부 오류"
    "success": false
}
```

##### FAIL 4 : 일정 조회 실패
```
{
    "status": 500,
    "message": "DAY로 일정 조회 실패"
    "success": false
}
```
