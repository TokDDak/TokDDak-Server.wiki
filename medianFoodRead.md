# 식사 평균값 확인하기
***
- Median Table에 있는 식사 정보를 보내준다.
## [POST] ~/median/:CityId/food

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
    "message" : "평균값 조회에 성공했습니다.",
    "data": {
        "result": [
            {
                "category": "간편식",
                "cost": 7,
                "url": "https://www.tripadvisor.co.kr/Restaurants-g187147-Paris_Ile_de_France.html"
            },
            {
                "category": "일반음식점",
                "cost": 29,
                "url": "https://www.tripadvisor.co.kr/Restaurants-g187147-Paris_Ile_de_France.html"
            },
            {
                "category": "고급음식점",
                "cost": 84,
                "url": "https://www.tripadvisor.co.kr/Restaurants-g187147-Paris_Ile_de_France.html"
            }
        ]
    },
    "success": true
}
```

##### FAIL 2 : CityId에 해당하는 정보기 없을 경우
```
{
    "status": 204,
    "message": "평균값에 대한 정보가 없습니다",
    "success": false
}
```

##### FAIL 3 : 내부 서버 오류
```
{
    "status": 500,
    "message": "평균값 조회에 실패했습니다.",
    "success": false
}
```

