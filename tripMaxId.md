# tripMaxId
- Trip table에서 제일 큰 id를 보내준다.
***

## [GET] ~/trips/maxId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
```
### Response - body
##### SUCCESS 

```
{
    "status": 200,
    "message": "최근 TripId를 전송했습니다.",
    "data": {
        "id": 21
    },
    "success": true
}
```
##### FAIL 1 : 필요한 값이 하나이상 없을때
```
{
    "status": 400,
    "message": "필요한 값이 없습니다, name",
    "success": false
}
```
##### FAIL 2 : 이미 있는 여행명일 때
```
{

    "status": 400,
    "message": "이미 있는 여행 이름입니다",
    "success": false
    
}
```
##### FAIL 3 : 서버 내부 오류
```
{

    "status": 500,
    "message": "여행 예산 짜기 실패",
    "success": false
    
}
```