# activityUpdate

***

## [PUT] ~/citys/:CityId/Food

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|string|activity id|
|grade|string|가격구간으로 나눈 등급(1,2,3)|
|cost|int|가격|

### Response - body 
##### SUCCESS

```
{
    "status": 200,
    "message": "FOOD UPDATE 성공",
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
    "message": "FOOD UPDATE 실패",
    "success": false
}
```