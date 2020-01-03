# 여행별 간식 및 주류 버튼 누르기
***

## [PUT] ~/tripSnack/

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|TripId|INTEGER|TripSnack의 FK|
|grade|STRING|간식 및 주류 종류|

```
(예시)
{
	"TripId" : 1,
	"grade" : "디저트"
	
}
```
### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 중 먹을 간식들을 변경했습니다.",
    "success": true
}

```
##### FAIL 1 : TripId에 해당하는 식사가 없을 경우
```
{
    "status": 204,
    "message": "정보가 없습니다.",
    "success": false
}
```
##### FAIL 2 : 내부 서버 오류
```
{
    "status": 500,
    "message": "서버 내부 오류",
    "success": false
}
```

