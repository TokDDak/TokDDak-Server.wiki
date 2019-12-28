# cityDelete

***

## [DELETE] ~/citys/:CityID/Hotel

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|int|삭제할 hotel의 id|

### Response - body
##### SUCCESS

```
{
    "status": 200,
    "message": "ACTIVITY DELETE 성공",
    "success": true
}

```
##### FAIL 서버 내부 오류
```
{
    "status": 500,
    "message": "ACTIVITY DELETE 실패",
    "success": false
}
```