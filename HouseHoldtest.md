## household 가계부 기능 

MAP 프로젝트는 가계부 페이지를 포함하고 있으며, 
수입과 지출을 관리하고 분석할 수 있는 기능과 메모 편집 기능을 제공합니다. 
클라이언트와 서버로 구분되어 있습니다.

## API 엔드포인트
  | app  | HTTP Method | 설명            |
  |---------------|-------------|-----------------|
  | /api/household/HouseHold       | GET        | 가계부 내역 조회   | 
  | /api/household/addHouseHoldData        | POST        | 새로운 내역 추가        |
  | /api/household/searchHouseHoldData     | PUT         | 검색어 기반 데이터 조회     |
  | /api/household/deleteHouseHoldData     | DELETE         | 입출금 내역 삭제     |
  | /api/household/saveOrUpdateMemo      | POST         | 메모 저장 및 업데이트     |
  | /api/household/getMemo     | GET         | 메모조회     |

### 클라이언트(Client)

- **`HouseHold.jsx`**: 가계부 페이지의 메인 React 컴포넌트로, 사용자가 수입/지출 내역을 입력하고 조회할 수 있는 UI를 제공합니다.
- **`HouseHold.css`**: 가계부 페이지의 스타일을 정의한 CSS 파일입니다.

### 서버(Server)

- **`HouseHoldController.js`**: 가계부 관련 데이터 처리를 담당하는 컨트롤러로, 데이터베이스와의 상호작용을 처리합니다.
- **`HouseHoldRoutes.js`**: 가계부 기능에 대한 API 라우트를 정의하여 클라이언트 요청을 적절한 컨트롤러로 전달합니다.

### 주요 기능

- 수입 및 지출 내역 추가, 수정, 삭제
- 일별, 월별 내역 조회
- 총 수입/지출 금액 표시
- 메모 기능으로 각 날짜별 메모 작성
- 키워드 내역 상세정보 검색

### 1.NPM 통합 설치 (Node.js환경): 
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

### 3. FullCalendar 컴포넌트 설정 (React환경):
```
<FullCalendar
  ref={calendarRef}						// 캘린더 참조 설정
  plugins={[dayGridPlugin, interactionPlugin]} 	                // 사용 플러그인
  initialView="dayGridMonth" 				        // 초기 뷰: 월간
  timeZone="local" 					        // 시간대 설정
  initialDate={today.toISOString().split('T')[0]} 	        // 초기 날짜: 오늘
  events={events} 						// 이벤트 목록
  dateClick={handleDateClick} 				        // 날짜 클릭 시 호출
  dayCellDidMount={dayCellDidMount} 		                // 날짜 셀 마운트 후 호출
  headerToolbar={{
    left: 'prev,next', 					        // 왼쪽: 이전/다음 버튼
    center: 'title',   						// 중앙: 제목
    right: '',         						// 오른쪽: 비움
  }}
/>
```
### 4. 주요 플러그인 : 
- dayGridPlugin: 월간 뷰를 제공하여 월별 수입/지출 내역을 확인할 수 있습니다.
- interactionPlugin: 이벤트 선택 날짜 클릭 등의 사용자 상호작용을 지원하는 플러그인. 