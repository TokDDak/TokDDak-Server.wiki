# 숙박 평균값 조회하기 - iOS

***

## [GET] ~/median/:CityId/hoteliOS

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Response - body
| 변수명 | 타입 | 설명 |
|:-------|:----------|:-----|
|subCategory|INTEGER|2 : 저가호텔, 3 : 일반호텔, 4 : 고급호텔, 5 : 최고급호텔|

##### SUCCESS 

```
{
    {
    "status": 200,
    "data": {
        "result": [
            {
                "category": "고급호텔",
                "cost": 164,
                "url": "https://www.tripadvisor.co.kr/Hotels-g187147-Paris_Ile_de_France.html",
                "info": [
                    {
                        "name": "Pullman Paris Tour Eiffel",
                        "cost": 265
                    },
                    {
                        "name": "Novotel Paris Centre Bercy",
                        "cost": 130
                    },
                    {
                        "name": "Novotel Paris Les Halles",
                        "cost": 211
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