# TokDDak API Documentation

## **BASE URL**
### 

## **업데이트 내역**
### 2019.12.31
- 카테고리 CRUD 및 Model, Routes 구현 완료!

## **오류 보고서**
1. sequelize.sync();
          ^
TypeError: Cannot read property 'sync' of undefined
    - sync가 undefined 속성이라서 읽을 수 없다고 한다.
    - models/index.js 코드 마지막 줄에 module.exports = db; 를 쓰지 않아서 발생한 오류

## [카테고리](https://github.com/TokDDak/TokDDak-Server/wiki/categoryCRUD)
## **City**
### [나라별 도시 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/cityReadCountry)
### [도시 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityCreate)
### [도시 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityUpdate)
### [도시 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityDelete)

## **Activity**
### [도시별 액티비티 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/activityRead)
### [액티비티 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityCreate)
### [액티비티 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityUpdate)
### [액티비티 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityDelete)

## **Food**
### [도시별 식사 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/foodRead)
### [식사 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodCreate)
### [식사 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodUpdate)
### [식사 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodDelete)
## **Hotel**
### [도시별 숙박 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelRead)
### [숙박 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelCreate)
### [숙박 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelUpdate)
### [숙박 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelDelete)
## **Shopping**
### [도시별 쇼핑 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingRead)
### [쇼핑 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingCreate)
### [쇼핑 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingUpdate)
### [쇼핑 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingDelete)
## **Snack**
### [도시별 간식 및 주류 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/snackRead)
### [간식 및 주류 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackCreate)
### [간식 및 주류 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackUpdate)
### [간식 및 주류 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackDelete)
## **Transport**
### [도시별 교통 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/transportRead)
### [교통 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportCreate)
### [교통 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportUpdate)
### [교통 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportDelete)
## **Structure**
```
├───models
│   ├───index.js 
│   ├───activityModel.js
│   ├───cityModel.js
│   ├───foodModel.js
│   ├───hotelModel.js
│   ├───shoppingModel.js
│   ├───snackModel.js
│   ├───transportModel.js
│   ├───tripActivityModel.js
│   ├───tripFoodModel.js
│   ├───tripHotelModel.js
│   ├───tripModel.js
│   ├───tripShoppingModel.js
│   ├───tripSnackModel.js
│   ├───tripTransportModel.js
├───routes
│   ├───index.js
│   ├───citys.js
├───Activity
│   ├───controller.js
│   ├───service.js
├───City
│   ├───controller.js
│   ├───service.js
├───Food
│   ├───controller.js
│   ├───service.js
├───Hotel
│   ├───controller.js
│   ├───service.js
├───Shopping
│   ├───controller.js
│   ├───service.js
├───Snack
│   ├───controller.js
│   ├───service.js
├───Transport
│   ├───controller.js
│   ├───service.js
├───module
│   ├───
│   ├───
```
- 도메인 주도 구조(DDD, Domain-Driven Design)로 한다.
