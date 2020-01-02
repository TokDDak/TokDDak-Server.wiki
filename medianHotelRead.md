# medianHotelread

***

## [GET] ~/median/:CityId/hotel

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Response - body
##### SUCCESS 

```
{
    "status": 200,
    "data": {
        "result": [
            {
                "category": "저가호텔",
                "cost": 71,
                "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
                "info": [
                    {
                        "name": "Hotel des Carmes",
                        "cost": 96
                    },
                    {
                        "name": "Prince Albert Concordia",
                        "cost": 85
                    },
                    {
                        "name": "Hotel de Suez",
                        "cost": 93
                    }
                ]
            },
            {
                "category": "일반호텔",
                "cost": 98,
                "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
                "info": [
                    {
                        "name": "Hotel Albert 1er",
                        "cost": 96
                    },
                    {
                        "name": "Hotel Odyssey by Elegancia",
                        "cost": 118
                    },
                    {
                        "name": "Ibis Paris Gare de Lyon Diderot 12th Hotel",
                        "cost": 96
                    }
                ]
            },
            {
                "category": "고급호텔",
                "cost": 164,
                "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
                "info": [
                    {
                        "name": "Hotel Square Louvois",
                        "cost": 217
                    },
                    {
                        "name": "B Montmartre Hotel",
                        "cost": 174
                    },
                    {
                        "name": "Hotel Westside Arc de Triomphe",
                        "cost": 97
                    }
                ]
            },
            {
                "category": "최고급호텔",
                "cost": 359,
                "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
                "info": [
                    {
                        "name": "Hotel Bowmann",
                        "cost": 353
                    },
                    {
                        "name": "Le Narcisse Blanc Hotel & Spa",
                        "cost": 367
                    },
                    {
                        "name": "Fauchon L'Hotel Paris",
                        "cost": 398
                    }
                ]
            }
        ]
    },
    "success": true
}
```
##### FAIL 1 : CityId에 해당하는 정보기 없을 경우
```
{
    "status": 204,
    "message": "평균값에 대한 정보가 없습니다",
    "success": false
}
```

##### FAIL 2 : 내부 서버 오류
```
{
    "status": 500,
    "message": "평균값 조회에 실패했습니다.",
    "success": false
}
```