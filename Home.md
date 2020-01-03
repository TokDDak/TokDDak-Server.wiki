## BASE URL  
- 메인 서버 : **http://tokddak.ap-northeast-2.elasticbeanstalk.com/**
- 예비용 : **http://13.125.42.117:3000**
## [**기능**](https://github.com/TokDDak/TokDDak-Server/wiki/function)
  - **여행 예산 짜기**
    - [산정된 예산 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/tripRead)
        - 안드 : make_예산 산정 완료 view에서 사용
    - [산정된 예산 정보 보기 - iOS](https://github.com/TokDDak/TokDDak-Server/wiki/tripReadiOS)
        - iOS : make_예산 산정 완료 view에서 사용
    - [Trip Id 건내주기](https://github.com/TokDDak/TokDDak-Server/wiki/tripMaxId)
        - 안드 : HOME 화면에서 Let's go 누를 때
    - [여행 시작하기](https://github.com/TokDDak/TokDDak-Server/wiki/trippingUpdate)
        - 안드 : 여행계획 상세(여행전)
        - iOS : 여행계획 상세(여행전)
    - [여행 종료하기](https://github.com/TokDDak/TokDDak-Server/wiki/trippedUpdate)
        - 안드 : 홈 여행중
        - iOS : 홈 여행중
    - [여행 예산 작성하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripCreate)
        - 안드 : make_예산 산정 완료 view에서 사용
        - iOS : make_예산 산정 완료 view에서 사용
    - [숙박 항목 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripHotelCreate)
        - 안드 : make_예산 산정 완료 view에서 사용
        - iOS : make_예산 산정 완료 view에서 사용
    - [식사 항목 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripFoodCreate)
        - 안드 : make_예산 산정 완료 view에서 사용
        - iOS : make_예산 산정 완료 view에서 사용
    - [액티비티 항목 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripACtivityCreate)
        - 안드 : make_예산 산정 완료 view에서 사용
        - iOS : make_예산 산정 완료 view에서 사용
    - [간식 항목 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripSnackCreate)
        - 안드 : make_예산 산정 완료 view에서 사용
        - iOS : make_예산 산정 완료 view에서 사용
    - [여행 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripDelete)
    - [식사 평균값 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/medianFoodRead)
        - 안드 : make_식사 view에서 사용
        - iOS : make_식사 view에서 사용


    - [숙박 평균값 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/medianHotelRead)
        - 안드 : make_숙박 view에서 사용
    - [숙박 평균값 조회하기 - iOS](https://github.com/TokDDak/TokDDak-Server/wiki/medianHotelReadiOS)
        - iOS : make_숙박 view 팝업에서 사용
  - **일정**
    - [여행별 모든 일정 보기](https://github.com/TokDDak/TokDDak-Server/wiki/scheduleRead)
    - [일정 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/scheduleCreate)
    - [여행의 일차별 모든 일정 보기](https://github.com/TokDDak/TokDDak-Server/wiki/scheduleReadByDay)

    - [여행별 액티비티 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripActivityRead)
    - [여행별 식사 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripFoodRead)
    - [여행별 숙박 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripHotelRead)
    - [여행별 간식 및 주류 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripSnackRead)

    - [여행별 식사 버튼 누르기](https://github.com/TokDDak/TokDDak-Server/wiki/tripFoodUpdate)
    - [여행별 숙박 버튼 누르기](https://github.com/TokDDak/TokDDak-Server/wiki/tripHotelUpdate)
    - [여행별 간식 및 주류 버튼 누르기](https://github.com/TokDDak/TokDDak-Server/wiki/tripSnackUpdate)

    - [여행별 여행 총 일수 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/tripTotalDayRead)

  - **지출입력**
    - [지출내역 조회하기](https://github.com/TokDDak/TokDDak-Server/wiki/timelineRead)
        - 안드 : 여행상세_지출내역 view에서 사용
        - iOS : 여행상세_지출내역 view에서 사용
    - [지출내역 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/timelineCreate)
        - 안드 : 지출입력 view에서 사용
        - iOS : 지출입력 view에서 사용
    - [지출내역 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/timelineUpdate)
    - [지출내역 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/timelineDelete)

 - **액티비티 정보보기**
    - [도시별 액티비티 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/activityRead)
        - 안드 :make_엑티비티
        - iOS :make_엑티비티

 - **쇼핑 이미지 정보 가져오기**
    - [쇼핑 이미지 정보 가져오기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingImg)

  - **교통 이미지 정보 가져오기**
    - [교통 이미지 정보 가져오기](https://github.com/TokDDak/TokDDak-Server/wiki/transportImg)

## 기타
### [**CRUD**](https://github.com/TokDDak/TokDDak-Server/wiki/categoryCRUD)
  - **City**
    - [전체 도시 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/cityReadAll)
    - [나라별 도시 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/cityReadCountry)
    - [도시 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityCreate)
    - [도시 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityUpdate)
    - [도시 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/cityDelete)
  - **Activity**
    - [도시별 액티비티 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/activityRead)
    - [액티비티 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityCreate)
    - [액티비티 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityUpdate)
    - [액티비티 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/activityDelete)
  - **Food**
    - [도시별 식사 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/foodRead)
    - [식사 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodCreate)
    - [식사 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodUpdate)
    - [식사 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/foodDelete)
  - **Hotel**
    - [도시별 숙박 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelRead)
    - [숙박 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelCreate)
    - [숙박 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelUpdate)
    - [숙박 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/hotelDelete)
  - **Shopping**
    - [도시별 쇼핑 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingRead)
    - [쇼핑 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingCreate)
    - [쇼핑 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingUpdate)
    - [쇼핑 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/shoppingDelete)
  - **Snack**
    - [도시별 간식 및 주류 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/snackRead)
    - [간식 및 주류 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackCreate)
    - [간식 및 주류 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackUpdate)
    - [간식 및 주류 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/snackDelete)
  - **Transport**
    - [도시별 교통 정보 보기](https://github.com/TokDDak/TokDDak-Server/wiki/transportRead)
    - [교통 추가하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportCreate)
    - [교통 수정하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportUpdate)
    - [교통 삭제하기](https://github.com/TokDDak/TokDDak-Server/wiki/transportDelete)
 - **User**
    - [회원가입](https://github.com/TokDDak/TokDDak-Server/wiki/userSignup)
    - [로그인](https://github.com/TokDDak/TokDDak-Server/wiki/userSignin)
    - [프로필편집](https://github.com/TokDDak/TokDDak-Server/wiki/userUpdate)