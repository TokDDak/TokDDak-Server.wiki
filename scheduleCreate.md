# 일정 추가하기
***

## [POST] ~/schedules

***

### Request-Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |

### Request-Body
| 이름 | type | 설명 |
|:-------|:-------|:-----------------|
|day|INTEGER|여행의 n일차|
|cost|INTEGER|사용한 금액|
|category|STRING(20)|해당 카테고리 (숙소, 식사, 쇼핑..)|
|content|STRING(100)|카테고리 세부 내용 (고급호텔, 간편식..)|
|TripId|INTEGER|여행 id 값 (FK)|

```
(예시)
{
"array": [
    {
        "day" : 1 , // 여행의 n일차
        "cost" : 31, // 고급호텔의 평균가격
        "category" : "숙소" // 해당 카테고리 : 숙소, 식사, 쇼핑 ..
        "content" : "고급호텔"
    },
    {
        "day" : 2 , // 여행의 n일차
        "cost" : 33, // 간편식의 평균가격
        "category" : "식사" // 해당 카테고리 : 숙소, 식사, 쇼핑 ..
        "content" : "간편식"
    },
],
"TripId" : 1
}
```

### Response - body
##### SUCCESS
```
{
    "status": 200,
    "message": "일정 제작 성공",
    "success": true
}
```
##### FAIL 1 : 일정 제작 실패시
```
{
        "status": 500,
        "message": "일정 제작 실패",
        "success": false

}
```

##### FAIL 2 : 서버 내부 오류
```
{
    "status": 500,
    "message": "여행별 일정 조회 실패",
    "success": false
}
```