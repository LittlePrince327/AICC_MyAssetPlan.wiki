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
