# 도시별 교통 정보  보기

***

## [GET] ~/citys/:CityId/Transport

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
    "data": [
        {
            "id": 1,
            "name": "bus",
            "cost": 3150,
            "content": "seoul to incheon",
            "CityId": 1
        }
    ],
    "success": true
}
```
#### FAIL 1: 해당 cityId에 등록된 transport가 없을때
```
{
    "status": 204,
    "message": "TRANSPORT가 없습니다",
    "success": false
}
```
#### FAIL 2:  서버 내부 오류
```
{
    "status": 500,
    "message": "CityId에 해당하는 TRANSPORT조회 실패",
    "success": false
}
```
