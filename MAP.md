# MAP 재무 관리 화면
계좌번호가 등록되어있는 사용자에 한해서 이용 가능합니다. 

사용자의 총 자산, 금월 지출과 전월 지출을 원 그래프로 확인할 수 있으며 예적금과 대출에 대한 대시 보드, 보유 투자에 대한 대시 보드와 추가 업데이트가 가능합니다.

## URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/my-asset-planer/check-bank-account        | GET        | 계좌정보 유무 확인   | ✅                |                  |
| /api/my-asset-planer/total-asset       | GET        | 총 자산 정보 조회        | ✅                |                  |
| /api/my-asset-planer/target     | GET         | 목표 예산 조회     | ✅                |                  |
| /api/my-asset-planer/target     | PUT         | 목표 예산 업데이트     | ✅                |                  |
| /api/my-asset-planer/monthly-expenditures     | GET         | 전월, 금월 지출 금액 조회     | ✅                |                  |
| /api/my-asset-planer/monthly-expenditures     | GET         | 전월, 금월 지출 금액 조회     | ✅                |                  |
| /api/admin/warning-count     | GET         | 경고 횟수 조회     | ✅                |                   |


## 관리자 화면 세부 절차
### Client Side
1. 관리자 권한 확인 요청 전송
2. 화면 로드

### Server Side
1. 요청 온 관리자 권한 확인 
- `/api/admin/admin` 관리자인 경우에만 모든 사용자 정보를 반환합니다. 
2. 관리자 작업 처리 
- `/api/admin/warning` POST 요청을 통한 해당 사용자 경고 횟수를 업데이트 합니다. 
- `/api/admin/delete/:id` DELETE 요청을 통한 해당 사용자 정보를 삭제 합니다. 
- 모든 작업에 있어서 관리자 권한이 확인된 이후에만 처리합니다. 
