# 여행 예산 보기 - iOS
***
- 특정 id를 가진 Trip 정보를 가져온다.
## [GET] ~/trips/:id

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Parameters
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|INTEGER|Trip table의 PK|

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|


### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "TRIP ID로 조회 성공",
    "data": {
        "start": "2020.02.02",
        "end": "2020.02.29",
        "id": 1,
        "title": "호니의 프랑스 여행",
        "city": "파리",
        "country": "프랑스",
        "activityBudget": 230000,
        "hotelBudget": 530000,
        "foodBudget": 13000,
        "shoppingBudget": 220000,
        "snackBudget": 20000,
        "transportBudget": 50000,
    },
    "success": true
}
```
##### FAIL 1 : 파라미터 값이 들어오지 않았을 경우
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
    "message": "여행에 대한 정보가 없습니다",
    "success": false
}
```

##### FAIL 3 : 내부 서버 오류
```
{
    "status": 500,
    "message": "TRIP ID로 조회 실패",
    "success": false
}
```

