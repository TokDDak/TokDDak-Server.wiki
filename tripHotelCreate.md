# 숙박 항목 추가하기
***
- Trip 예산에 있는 숙박 항목을 TripHotel Table에 추가한다.
## [POST] ~/tripHotel/:TripId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |
### Paramters
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|TripId|INTEGER|Trip table의 PK & TripHotel table의 FK|

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|array|list|숙소의 카테고리와 비용을 가지는 객체들의 배열|
```
(예시)
{
"array": [
    {
        "grade" : "최고급호텔(STRING)",
        "cost" : 최고급호텔의 평균가격(INTEGER),
        "count" : 최고급호텔 숙박일수(INTEGER)
    },
    {
        "grade" : "저가호텔(STRING)",
        "cost" : "저가호텔의 평균가격(INTEGER)",
        "count" : 저가호텔 숙박일수(INTEGER)
    },
]
}
```
### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 중 묵을 숙소들을 저장했습니다.",
    "success": true
}
```
##### FAIL 1 : 파라미터 값이 들어오지 않았을 경우
```
{
    "status": 404,
    "message": "필요한 값이 없습니다",
    "success": false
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
    "message": "숙소 저장에 실패했습니다.",
    "success": false
}
```

