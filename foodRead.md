# 도시별 식사 정보 보기

***

## [GET] ~/citys/:CityId/Food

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
    "message": "CityId 해당하는 FOOD 조회 성공",
    "data": [
        {
            "id": 80,
            "name": "Osmoz Cafe",
            "grade": "3",
            "cost": 22,
            "CityId": 1
        },
        {
            "id": 81,
            "name": "Mayfair Garden",
            "grade": "2",
            "cost": 1,
            "CityId": 1
        },
   ],
   "success": true
}
```
#### FAIL 1: 해당 cityId에 등록된 Food가 없을때
```
{
    "status": 204,
    "message": "ACTIVITY가 없습니다",
    "success": false
}
```
#### FAIL 2:  서버 내부 오류
```
{
    "status": 500,
    "message": "CityId에 해당하는 FOOD 조회 실패",
    "success": false
}
```
