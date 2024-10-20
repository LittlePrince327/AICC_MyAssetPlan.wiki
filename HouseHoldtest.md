## household 가계부 기능 

MAP 프로젝트는 가계부 페이지를 포함하고 있으며, 
수입과 지출을 관리하고 분석할 수 있는 기능과 메모 편집 기능을 제공합니다. 
클라이언트와 서버로 구분되어 있습니다.

HouseHold는 아래와 같이 FullCalendar를 커스터마이징하여 
가계부 기능에 필요한 다양한 요구 사항을 구현하였습니다

## API 엔드포인트
  | app  | HTTP Method | 설명            |
  |---------------|-------------|-----------------|
  | /api/household/HouseHold       | GET        | 가계부 내역 조회   | 
  | /api/household/addHouseHoldData        | POST        | 새로운 내역 추가        |
  | /api/household/searchHouseHoldData     | PUT         | 검색어 기반 데이터 조회     |
  | /api/household/deleteHouseHoldData     | DELETE         | 입출금 내역 삭제     |
  | /api/household/saveOrUpdateMemo      | POST         | 메모 저장 및 업데이트     |
  | /api/household/getMemo     | GET         | 메모조회     |

## 클라이언트(Client)

- **`HouseHold.jsx`**: 가계부 페이지의 메인 React 컴포넌트로, 사용자가 수입/지출 내역을 입력하고 조회할 수 있는 UI를 제공합니다.
- **`HouseHold.css`**: 가계부 페이지의 스타일을 정의한 CSS 파일입니다.

## 서버(Server)

- **`HouseHoldController.js`**: 가계부 관련 데이터 처리를 담당하는 컨트롤러로, 데이터베이스와의 상호작용을 처리합니다.
- **`HouseHoldRoutes.js`**: 가계부 기능에 대한 API 라우트를 정의하여 클라이언트 요청을 적절한 컨트롤러로 전달합니다.

### 주요 기능

- 수입 및 지출 내역 추가, 수정, 삭제
- 일별, 월별 내역 조회
- 총 수입/지출 금액 표시
- 메모 기능으로 각 날짜별 메모 작성
- 키워드 내역 상세정보 검색

### 1.NPM 통합 설치 (Node.js환경): FullCalendar version: 6.1.15
```
  `npm install fullcalendar`  
  `npm install @fullcalendar/react`
``` 

### 2. FullCalendar 모듈 입포트 (React환경):
```
 import FullCalendar from '@fullcalendar/react';
 import dayGridPlugin from '@fullcalendar/daygrid';
 import interactionPlugin from '@fullcalendar/interaction';
```

## FullCalendar 컴포넌트 설정 (client):

📌 [풀 캘린더 컴포넌트] 
(https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/client/src/pages/HouseHold.jsx#L399-L413)

링크의 포함된 코드와 같이 FullCalendar를 커스터마이징하여 가계부 기능에 필요한 다양한 요구 사항을 구현하였습니다. 주요 커스터마이징 포인트는 다음과 같습니다.

- 플러그인 사용 및 초기 설정을 통한 캘린더 구성
- 이벤트 데이터의 서버 연동 및 상태 관리
- 날짜 셀의 커스터마이징으로 추가 정보 표시
- 모달 창을 통한 상세 내역 입력 및 조회 기능
- 메모 및 검색 기능 등 부가 기능 구현

1. 주요 플러그인 : 
 - dayGridPlugin: 월간 뷰를 제공하여 월별 수입/지출 내역을 확인할 수 있습니다.
 - interactionPlugin: 이벤트 선택 날짜 클릭 등의 사용자 상호작용을 지원하는 플러그인.

##  Controller Code (server):
📌 [이벤트 데이터 처리]
(https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/client/src/pages/HouseHold.jsx#L52-L64)

- 이벤트 데이터 형식 변환: 서버에서 받아온 데이터를 FullCalendar에서 사용 가능한 형식으로 변환.
- 수입/지출 구분: rp_part 값을 확인하여 수입은 '입금', 지출은 '출금'으로 구분합니다.
- 이벤트 상태 관리: events 상태에 모든 이벤트를 저장하고, incomeEvents와 expenseEvents 상태로 수입과 지출 이벤트를 별도로 관리합니다.

📌 [날짜 클릭 시 모달 창 표시]
(https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/client/src/pages/HouseHold.jsx#L286-L306)
📌 [날짜 셀 커스터마이징]
📌 [총 수입/지출 금액 계산]
📌 [메모 기능 구현]
📌 [검색 기능 구현]
📌 [로딩 상태 관리]