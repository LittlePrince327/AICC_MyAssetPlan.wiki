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