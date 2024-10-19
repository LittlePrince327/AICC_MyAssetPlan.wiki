## household 가계부 기능 

MAP 프로젝트는 가계부 페이지를 포함하고 있으며, 
수입과 지출을 관리하고 분석할 수 있는 기능과 메모 편집 기능을 제공합니다. 
클라이언트와 서버로 구분되어 있습니다.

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

### 5. API 엔드포인트:
```
- GET /api/household/HouseHold                : 가계부 내역 조회
- POST //api/household/addHouseHoldData       : 새로운 내역 추가
- PUT /api/household/searchHouseHoldData      : 검색어 기반 데이터 조회
- DELETE /api/household/deleteHouseHoldData   : 입출금 내역 삭제
- POST //api/household/saveOrUpdateMemo       : 메모 저장 및 업데이트
- GET /api/household/getMemo                  : 메모조회
```

### 6.  FullCalendar customize:
아래와 같이 FullCalendar를 커스터마이징하여 가계부 기능에 필요한 다양한 요구 사항을 구현하였습니다. 
주요 커스터마이징 포인트는 다음과 같습니다.
- 플러그인 사용 및 초기 설정을 통한 캘린더 구성
- 이벤트 데이터의 서버 연동 및 상태 관리
- 날짜 셀의 커스터마이징으로 추가 정보 표시
- 모달 창을 통한 상세 내역 입력 및 조회 기능
- 메모 및 검색 기능 등 부가 기능 구현

본 MAP 프로젝트 가계부페이지(별도내역)는 풀 캘린더 라이브러리 기반, 
사용자가 직관적으로 수입과 지출 내역을 관리할 수 있는 가계부 페이지를 구현하였습니다.

#### 6.1 이벤트 데이터 처리
- 이벤트 데이터 형식 변환: 서버에서 받아온 데이터를 FullCalendar에서 사용 가능한 형식으로 변환.
- 수입/지출 구분: rp_part 값을 확인하여 수입은 '입금', 지출은 '출금'으로 구분합니다.
- 이벤트 상태 관리: events 상태에 모든 이벤트를 저장하고, 
incomeEvents와 expenseEvents 상태로 수입과 지출 이벤트를 별도로 관리합니다.

```
const formattedEvents = data.data.map((event) => ({
  rp_id: event.rp_id,
  start: event.rp_date,
  title: `${eventType}: ₩${rpAmount.toLocaleString()}원`,
  type: eventType,
  rp_amount: rpAmount,
  rp_detail: event.rp_detail,
  allDay: true,
}));

```
#### 6.2 날짜 클릭 시 모달 창 표시
- handleDateClick 함수: 사용자가 날짜를 클릭하면 해당 날짜의 상세 내역과 메모를 표시하는 모달 창이 열립니다.
- 모달 창 기능:
  - 선택한 날짜의 수입/지출 내역을 테이블로 표시합니다.
  - 새로운 내역을 추가하거나 기존 내역을 삭제할 수 있습니다.
  - 해당 날짜의 메모를 작성하고 저장할 수 있습니다.
```
const handleDateClick = (info) => {
  setSelectedDate(info.dateStr);
  const totals = calculateTotals(info.dateStr);
  setTotalIncome(totals.totalIncome);
  setTotalExpense(totals.totalExpense);
  setIncomeEvents(totals.incomeEvents);
  setExpenseEvents(totals.expenseEvents);
  setSelectedMemo(memos[info.dateStr] || '');
  setIsModalOpen(true);
};
```
#### 6.3 날짜 셀 커스터마이징
- dayCellDidMount 함수: 각 날짜 셀에 해당 날짜의 총 수입과 지출 금액을 표시합니다.
- 커스터마이징 내용:
  - 날짜 셀 하단에 수입과 지출 금액을 각각 다른 스타일로 표시합니다.
  - ReactDOM을 사용하여 React 요소를 직접 날짜 셀에 렌더링합니다.
```
const dayCellDidMount = (info) => {
  const dateStr = formatDate(info.date);
  const totals = calculateTotals(dateStr);
  const content = (
    <div className="house_total-container">
      <div className="household_plustotalpay2">+ {totals.totalIncome.toLocaleString()}원</div>
      <div className="household_minustotalpay2">- {totals.totalExpense.toLocaleString()}원</div>
    </div>
  );
  renderContentToCell(info.el, content);
};
```
#### 6.4 총 수입/지출 금액 계산
- calculateTotals 함수: 특정 날짜의 총 수입과 지출 금액을 계산합니다.
- 사용 목적:
  - 날짜별로 수입과 지출의 합계를 구하여 UI에 표시합니다.
  - 모달 창과 날짜 셀 커스터마이징에 활용됩니다.
```
const calculateTotals = (dateStr) => {
  const dayEvents = events.filter((event) => formatDate(event.start) === dateStr);
  const incomeEvents = dayEvents.filter((e) => e.type === '입금');
  const expenseEvents = dayEvents.filter((e) => e.type === '출금');
  const totalIncome = incomeEvents.reduce((sum, e) => sum + e.rp_amount, 0);
  const totalExpense = expenseEvents.reduce((sum, e) => sum + e.rp_amount, 0);
  return { totalIncome, totalExpense, incomeEvents, expenseEvents };
};
```
#### 6.5 이벤트 추가 및 삭제
- 이벤트 추가:
  - 사용자가 모달 창에서 수입 또는 지출 내역을 입력하면 handleSaveButtonClick 함수가 호출됩니다.
  - 입력된 데이터를 서버에 저장하고, 성공 시 events 상태에 새로운 이벤트를 추가합니다.
```
const handleSaveButtonClick = async (type) => {
  // 데이터 수집 및 서버 저장
  const data = { /* ... */ };
  const savedData = await saveDataToServer(data);
  if (savedData) {
    const newEvent = { /* ... */ };
    setEvents((prevEvents) => [...prevEvents, newEvent]);
    // 상태 업데이트 및 총액 재계산
  }
};
```
- 이벤트 삭제:
  - 모달 창에서 삭제 버튼을 클릭하면 handleDeleteButtonClick 함수가 호출됩니다.
  - 해당 이벤트를 서버에서 삭제하고, 성공 시 events 상태에서 해당 이벤트를 제거합니다.
```
const handleDeleteButtonClick = async (event) => {
  const rp_id = event.rp_id;
  const deletedData = await deleteDataFromServer(rp_id);
  if (deletedData) {
    setEvents((prevEvents) => prevEvents.filter((e) => e.rp_id !== rp_id));
    // 상태 업데이트 및 총액 재계산
  }
};
```
#### 6.6 메모 기능 구현
- 메모 저장:
  - 사용자가 메모를 작성하고 수정 버튼을 클릭하면 handleEditButtonClick 함수가 호출됩니다.
  - 메모를 서버에 저장하고, memos 상태에 업데이트합니다.
- 메모 표시:
  - 모달 창에서 해당 날짜의 메모를 확인하고 편집할 수 있습니다.
```
const handleEditButtonClick = async () => {
  if (isEditing) {
    await saveMemoToServer(selectedMemo);
    setMemos((prevMemos) => ({ ...prevMemos, [selectedDate]: selectedMemo }));
    setIsEditing(false);
    setIsModalOpen(false);
  } else {
    setIsEditing(true);
  }
};
```
#### 6.7 검색 기능 구현
- 검색 처리:
  - 사용자가 검색어를 입력하고 검색 버튼을 클릭하면 handleSearch 함수가 호출됩니다.
  - 서버에서 검색 결과를 받아와 searchResults 상태에 저장하고, 검색 결과 모달 창을 표시합니다.
- 검색 결과 표시:
  - 검색 결과 모달 창에서 검색된 내역을 테이블로 표시합니다.
```
const handleSearch = async () => {
  const response = await fetch('/api/household/searchHouseHoldData', { /* ... */ });
  const result = await response.json();
  if (result.data) {
    setSearchResults(result.data);
    setIsSearchModalOpen(true);
  }
};
```
#### 6.8 로딩 상태 관리
- isLoading 상태:
  - 데이터 로딩 중에는 로딩 스피너나 메시지를 표시하여 사용자에게 진행 상황을 안내합니다.
```
{isLoading ? (
  <div className="loading-container">
    <p className="household-loading">현재 거래내역을 조회중입니다.<br />조금만 기다려주세요.</p>
  </div>
) : (
  <FullCalendar { ... } />
)}
```
### 7. 참고 사항 
- 데이터 형식 일치:
날짜 및 금액의 형식을 통일하여 데이터 처리의 일관성을 유지하였습니다.
- 에러 처리:
데이터 로딩, 저장, 삭제 시 발생할 수 있는 오류를 콘솔에 출력하고 사용자에게 안내할 수 있도록 예외 처리를 하였습니다.
- 서버 통신:
fetch API를 사용하여 서버와 통신하며, credentials: 'include' 옵션을 통해 인증 정보를 포함하였습니다.

### HouseHold는 위와 같이 FullCalendar를 커스터마이징하여 가계부 기능에 필요한 다양한 요구 사항을 구현하였습니다