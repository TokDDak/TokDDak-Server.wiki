# hotelUpdate

***

## [PUT] ~/citys/:CityId/Hotel

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|string|hotel id|
|category|string|호텔 종류|
|subCategory|string|성급정보|
|cost|int|가격|

### Response - body 
##### SUCCESS

```
{
    "status": 200,
    "message": "HOTEL UPDATE 성공",
    "success": true
}
```

##### FAIL 1 : 필요한 값을 다 넣지 않았을때 
```
{
    "status": 400,
    "message": "필요한 값이 없습니다, id",
    "success": false
}
```
##### FAIL 2 : 서버 내부 오류
```
{
    "status": 500,
    "message": "HOTEL UPDATE 실패",
    "success": false
}
```