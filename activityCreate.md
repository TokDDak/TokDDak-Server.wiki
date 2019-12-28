# activityCreate

***

## [POST] ~/

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|name|varchar|activity 이름|
|cost|int|가격|
|content|varchar|내용|
|url_mrt|varchar|my-real-trip 예약 링크|
|url_kl|varchar|KLOOK 예약 링크|
|img|varchar|사진|

### Response - body
##### SUCCESS &&&&

```
{
    "status": 200,
    "message": "ACTIVITY CREATE 성공",
    "data": [
        {
            "id": 5,
            "continent": "asia",
            "country": "vietnam",
            "name": "danang",
            "popular": true,
            "recommend": true,
            "img": ""
        }
    ],
    "success": true
}
```
##### FAIL 1 : country값으로 넣은 도시가 없을때 
```
{
    "status": 204,
    "message": "도시가 없습니다",
    "success": false
}
```
##### FAIL 2 : country값으로 넣은 도시가 없을때 
```
{
    "status": 204,
    "message": "도시가 없습니다",
    "success": false
}
```
##### FAIL 3 : country값을 안넣었을때  
{
    "status": 400,
    "message": "필요한 값이 없습니다",
    "success": false
}
```
##### FAIL 4 : 서버 내부 오류
{
    "status": 500,
    "message": "ACTIVITY CREATE 실패",
    "success": false
}