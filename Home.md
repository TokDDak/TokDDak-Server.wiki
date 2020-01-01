# TokDDak API Documentation

## **BASE URL**
### 

## **업데이트 내역**
### 2019.12.31
- 카테고리 CRUD 및 Model, Routes 구현 완료!
### 2020.01.01
- module test하는 코드를 모아둔 test폴더 생성
## [구조](https://github.com/TokDDak/TokDDak-Server/wiki/structure)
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
│   ├───medianModel.js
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
├───Trip
│   ├───controller.js
│   ├───service.js
├───TripFood
│   ├───controller.js
│   ├───service.js
├───TripHotel
│   ├───controller.js
│   ├───service.js
├───TripSnack
│   ├───controller.js
│   ├───service.js
├───Median
│   ├───controller.js
│   ├───service.js
├───module
│   ├───median.js
│   ├───random.js
│   ├───middleware.js
│   ├───jwt.js
│   ├───encryption.js
```

## [카테고리](https://github.com/TokDDak/TokDDak-Server/wiki/categoryCRUD)


- 도메인 주도 구조(DDD, Domain-Driven Design)로 한다.
## **오류 보고서**
1. sequelize.sync();
          ^
TypeError: Cannot read property 'sync' of undefined
    - sync가 undefined 속성이라서 읽을 수 없다고 한다.
    - models/index.js 코드 마지막 줄에 module.exports = db; 를 쓰지 않아서 발생한 오류
