# 지출내역 추가하기

***

## [POST] ~/timeline/

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|day|int|여행 일차(1, 2, .. )|
|cost|int|가격|
|category|int|카테고리(식사, 호텔, ..)|
|content|string|지출 내용|
|TripId|Integer|timeLine의 FK|

### Response - body
##### SUCCESS 

```
{
    "status": 200,
    "message": "지출내역 추가 성공",
    "data": {
        "id": 2,
        "day": 1,
        "cost": 12000,
        "category": 5,
        "content": "coffee"
    },
    "success": true
}
```
##### FAIL 1 : 필요한 값이 하나이상 없을때
```
{
    "json": {
        "status": 500,
        "message": "지출내역 추가 실패",
        "success": false
    }
}
```

##### FAIL 2 : 서버 내부 오류
```
{
    "json": {
        "status": 500,
        "success": false
    }
}