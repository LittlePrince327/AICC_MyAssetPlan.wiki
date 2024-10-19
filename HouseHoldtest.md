
# URL 구조
| app  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/my-asset-planer/check-bank-account        | GET        | 계좌정보 유무 확인   | ✅                |                  |
| /api/my-asset-planer/total-asset       | GET        | 총 자산 정보 조회        | ✅                |                  |
| /api/my-asset-planer/target     | GET         | 목표 예산 조회     | ✅                |                  |
| /api/my-asset-planer/target     | PUT         | 목표 예산 업데이트     | ✅                |                  |
| /api/my-asset-planer/monthly-expenditures     | GET         | 전월, 금월 지출 금액 조회     | ✅                |                  |
| /api/my-asset-planer/deposit     | GET         | 정기 예금 조회     | ✅                |                  |
| /api/my-asset-planer/deposit     | PUT         | 정기 예금과 적금 업데이트     | ✅                |                  |
| /api/my-asset-planer/monthly-fixed-deposit     | GET         | 월 고정 정기 예금 조회     | ✅                |                  |
| /api/my-asset-planer/monthly-fixed-deposit     | GET         | 월 고정 적금 조회     | ✅                |                  |
| /api/my-asset-planer/installmentsaving     | GET         | 적금 조회     | ✅                |                  |
| /api/my-asset-planer/loan     | GET         | 대출 조회     | ✅                |                  |
| /api/my-asset-planer/loan     | PUT         | 대출 업데이트     | ✅                |                  |
| /api/my-asset-planer/total-loan-repayment     | GET         | 총 대출 상환 조회     | ✅                |                  |
| /api/my-asset-planer/stock     | GET         | 사용자 보유 투자 및 수익     | ✅                |                   |
| /api/my-asset-planer/get-investments     | GET         | 전체 투자 기록 조회     | ✅                |                   |
| /api/my-asset-planer/save-investments     | POST         | 투자 내역 추가     | ✅                |                   |