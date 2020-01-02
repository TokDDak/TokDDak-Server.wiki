# 지출내역 삭제하기 

***

## [DELETE] ~/timeline

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|id|int|삭제할 지출내역의 id|

### Response - body
##### SUCCESS

```
{
    "status": 200,
    "message": "지출내역 삭제 성공",
    "success": true
}

```
##### FAIL 1: 존재하지 않을때, delete실행시 
```
{
    "status": 204,
    "message": "지출내역이 없습니다.",
    "success": false
}
```
##### FAIL 2: 서버 내부 오류
```
{
    "status": 500,
    "message": "지출내역 삭제 실패",
    "success": false
}
```