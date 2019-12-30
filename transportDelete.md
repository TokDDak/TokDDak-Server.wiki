# activityDelete

***

## [DELETE] ~/citys/CityId/Transport

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|int|삭제할 transport의 id|

### Response - body
##### SUCCESS

```
{
    "status": 200,
    "message": "TRANSPORT DELETE 성공",
    "success": true
}

```
##### FAIL 1: 존재하지 않을때, delete실행시 
```
{
    "status": 204,
    "message": "TRANSPORT가 없습니다",
    "success": false
}
```
##### FAIL 2: 서버 내부 오류
```
{
    "status": 500,
    "message": "TRANSPORT DELETE 실패",
    "success": false
}
```