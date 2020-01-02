# 숙박 평균값 조회하기

***

## [GET] ~/median/:CityId/hotel

***
### Parameters
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|CityId|INTEGER|City table의 PK & Median table의 FK|
### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Response - body
##### SUCCESS 

```
{
    "result": [
        {
            "category": "최고급호텔",
            "cost": 359,
            "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
            "info": [
                {
                    "name": "La Clef Champs-Elysees Paris",
                    "cost": 368
                },
                {
                    "name": "Hotel d'Aubusson",
                    "cost": 375
                },
                {
                    "name": "Maison Souquet",
                    "cost": 391
                }
            ]
        },
        {
            "category": "고급호텔",
            "cost": 164,
            "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
            "info": [
                {
                    "name": "Crowne Plaza Paris Republique",
                    "cost": 166
                },
                {
                    "name": "Hidden Hotel",
                    "cost": 151
                },
                {
                    "name": "Hotel Hor Europe",
                    "cost": 123
                }
            ]
        },
        {
            "category": "일반호텔",
            "cost": 98,
            "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
            "info": [
                {
                    "name": "Ibis Paris Alesia Montparnasse 14eme",
                    "cost": 76
                },
                {
                    "name": "Hotel Tourisme Avenue",
                    "cost": 150
                },
                {
                    "name": "Hotel Virgina",
                    "cost": 72
                }
            ]
        },
        {
            "category": "저가호텔",
            "cost": 71,
            "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
            "info": [
                {
                    "name": "Hipotel Paris Belleville Gare de l'Est",
                    "cost": 45
                },
                {
                    "name": "Hotel Antin Saint Georges",
                    "cost": 64
                },
                {
                    "name": "Hotel Donjon Vincennes",
                    "cost": 83
                }
            ]
        }
    ]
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