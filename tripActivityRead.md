# 여행별 액티비티 조회하기
***

## [GET] ~/tripActivity/:TripId

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|

### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "여행 중 즐길 액티비티들을 조회했습니다.",
    "data": [
        {
            "id": 7,
            "name": "액티비티1",
            "cost": 20,
            "TripId": 1
        },
        {
            "id": 8,
            "name": "액티비티2",
            "cost": 40,
            "TripId": 1
        },
        {
            "id": 9,
            "name": "액티비티1",
            "cost": 20,
            "TripId": 1
        },
        {
            "id": 10,
            "name": "액티비티2",
            "cost": 40,
            "TripId": 1
        },
        {
            "id": 11,
            "name": "액티비티1",
            "cost": 20,
            "TripId": 1
        },
        {
            "id": 12,
            "name": "액티비티2",
            "cost": 40,
            "TripId": 1
        },
        {
            "id": 13,
            "name": "액티비티1 이름(STRING)",
            "cost": 1,
            "TripId": 1
        },
        {
            "id": 14,
            "name": "액티비티2 이름(STRING)",
            "cost": 1,
            "TripId": 1
        },
        {
            "id": 15,
            "name": "디즈니랜드 1Day 2Park",
            "cost": 92000,
            "TripId": 1
        },
        {
            "id": 16,
            "name": "루브르 박물관 ",
            "cost": 19000,
            "TripId": 1
        },
        {
            "id": 17,
            "name": "퐁피두 센터",
            "cost": 16700,
            "TripId": 1
        },
        {
            "id": 18,
            "name": "개선문 전망대",
            "cost": 15400,
            "TripId": 1
        }
    ],
    "success": true
}

```
##### FAIL 1 : TripId에 해당하는 액티비티가 없을 경우
```
{
    "status": 204,
    "message": "정보가 없습니다.",
    "success": false
}

##### FAIL 2 : 내부 서버 오류
```
{
    "status": 500,
    "message": "서버 내부 오류",
    "success": false
}
```

