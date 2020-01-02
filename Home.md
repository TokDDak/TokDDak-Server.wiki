# TokDDak API Documentation

## **BASE URL**
### 

## **업데이트 내역**
### 2019.12.31
- 카테고리 CRUD 및 Model, Routes 구현 완료!
### 2020.01.01
- module test하는 코드를 모아둔 test폴더 생성
- 여행 예산 작성할 때 클라이언트에게 보내줄 데이터 리스트 작성 완료!
### 2020.01.02
- trip CRUD 및 Model, Routes 구현 완료!
- module test하는 코드를 모아둔 test폴더 생성
## [구조](https://github.com/TokDDak/TokDDak-Server/wiki/structure)

## [기능](https://github.com/TokDDak/TokDDak-Server/wiki/function)

## [카테고리](https://github.com/TokDDak/TokDDak-Server/wiki/categoryCRUD)


- 도메인 주도 구조(DDD, Domain-Driven Design)로 한다.
## **오류 보고서**
1. sequelize.sync();
          ^
TypeError: Cannot read property 'sync' of undefined
    - sync가 undefined 속성이라서 읽을 수 없다고 한다.
    - models/index.js 코드 마지막 줄에 module.exports = db; 를 쓰지 않아서 발생한 오류
