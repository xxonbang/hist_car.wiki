Welcome to the hist_car wiki!

# Angular 변환 작업 관련 정리

1. Angular project 생성
  - car-mng-app 이름으로 생성
  - history-input, histtory-search, car-management component 생성
  - route 에 위에 이름으로 접근시 각 component 를 보여주도록 설정(예: /history-serach)
2. 기본 HTML, CSS 파일 이동 
  - 공통으로 사용되는 라이브러리에 대한 선언은 /index.html 로 이동
  - 따로 생성한 파일에 대한 접근은 assets/js/datepicker.js 이런 형태로 assets 폴더를 통해 접근 되도록 설정
  - 이 외의 HTML, 그 안의 js는 각 component 별로 이동
  - css 내역은 app/app.component.css로 이동

3. 사용 방법
  - 기존의 HTML 을 직접 읽는 방식에서 car-mng-app 폴더로 이동 'ng serve'를 입력
  - 웹브라우져로 localhost:4200 주소로 접근
  - 화면 전환은 localhost:4200/history-input 방식으로 이동
