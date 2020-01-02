# 지출내역 수정하기

***

## [PUT] ~/timeline

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|int|지출내역 id|
|day|int|여행 일차|
|cost|int|가격|
|category|int|카테고리(식사, 호텔, ...)|
|content|string|내용|

### Response - body 
##### SUCCESS

```
{
    "status": 200,
    "message": "지출내역 수정 성공",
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
    "message": "지출내역 수정 실패",
    "success": false
}
```