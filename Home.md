# TokDDak API Documentation

## **BASE URL**
### 

## **업데이트 내역**
### yyyy.mm.dd
- 업데이트 내용

## **오류 보고서**
1. sequelize.sync();
          ^
TypeError: Cannot read property 'sync' of undefined
    - sync가 undefined 속성이라서 읽을 수 없다고 한다.
    - models/index.js 코드 마지막 줄에 module.exports = db; 를 쓰지 않아서 발생한 오류

## **DOMAIN(Domain 이름)**
### [기능 1](https://github.com/kkoon9/SOPT_SERVER_ASSIGNMENT/wiki/feature1)
### [기능 2](https://github.com/kkoon9/SOPT_SERVER_ASSIGNMENT/wiki/feature2)
### [기능 3](https://github.com/kkoon9/SOPT_SERVER_ASSIGNMENT/wiki/feature3)

## **Structure**
```
├───models  
│   ├───index.js
│   ├───Domain.js
├───routes
│   ├───index.js
│   ├───domains.js
├───Domain
│   ├───domainController.js
│   ├───domainService.js
├───module
│   ├───
│   ├───
```
- 도메인 주도 구조(DDD, Domain-Driven Design)로 한다.
