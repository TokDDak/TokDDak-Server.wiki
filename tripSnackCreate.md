# 간식 및 주류 항목 추가하기
***
- Trip 예산에 있는 간식 및 주류 항목을 TripSnack Table에 추가한다.
## [POST] ~/TripSnack/:TripId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|array|list|간식 및 주류의 카테고리와 비용을 가지는 객체들의 배열|

### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 중 먹을 간식들을 저장했습니다.",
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
    "message": "간식 저장에 실패했습니다.",
    "success": false
}
```

