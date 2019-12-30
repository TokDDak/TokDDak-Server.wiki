# 도시별 간식 및 주류 정보 보기

***

## [GET] ~/citys/:CityId/Snack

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
    "message": "CityId 해당하는 SNACK 조회 성공",
    "data": [
        {
            "id": 1,
            "name": "과자",
            "cost": 1432,
            "CityId": 6
        }
    ],
    "success": true
}
```
#### FAIL 1: 해당 cityId에 등록된 snack이 없을때
```
{
    "status": 204,
    "message": "SNACK가 없습니다",
    "success": false
}
```
#### FAIL 2:  서버 내부 오류
```
{
    "status": 500,
    "message": "CityId 해당하는 SNACK 조회 실패",
    "success": false
}
```
