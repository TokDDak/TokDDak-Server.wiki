# 도시별 액티비티 정보 보기

***

## [GET] ~/citys/:CityId/Activity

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
    "message": "CityId 해당하는 Activity 조회 성공",
    "data": [
        {
            "id": 1,
            "name": "Disneyland",
            "cost": 10000,
            "content": "디즈니 랜드 입장권",
            "url_mrt": "https://www.myrealtrip.com/",
            "url_kl": "https://www.klook.com/ko/",
            "img": "https://sopt-toney.s3.ap-northeast-2.amazonaws.com/1577514902682.jpg",
            "CityId": 1
        }
    ],
    "success": true
}
```
#### FAIL 1: 해당 cityId에 등록된 activity가 없을때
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
    "message": "CityId에 해당하는 Activity 조회 실패",
    "success": false
}
```
