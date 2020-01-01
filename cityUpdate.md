# 도시 수정하기

***

## [PUT] ~/citys

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|varchar|도시id|
|continent|varchar|대륙명|
|country|varchar|나라명|
|name|varchar|도시명|
|popular|boal|인기 여행지 해당여부|
|recommend|boal|추천 여행지 해당여부|
|img|url|도시 사진|

### Response - body 
##### SUCCESS

```
{
    "status": 200,
    "message": "CITY UPDATE 성공",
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
    "message": "CITY UPDATE 실패",
    "success": false
}
```