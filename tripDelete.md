# 여행 삭제하기 

***

## [DELETE] ~/trips

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|int|삭제할 여행의 id(TripId)|

### Response - body
##### SUCCESS

```
{
    "status": 200,
    "message": "여행이 삭제되었습니다",
    "success": true
}

```
##### FAIL 서버 내부 오류
```
{
    "status": 500,
    "message": "여행 삭제 실패",
    "success": false
}
```