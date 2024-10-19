
# API 엔드포인트
| app  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/my-asset-planer/check-bank-account        | GET        | 계좌정보 유무 확인   | 
| /api/my-asset-planer/total-asset       | GET        | 총 자산 정보 조회        | ✅                |                  |
| /api/my-asset-planer/target     | GET         | 목표 예산 조회     | ✅                |                  |
| /api/my-asset-planer/target     | PUT         | 목표 예산 업데이트     | ✅                |                  |
| /api/my-asset-planer/monthly-expenditures     | GET         | 전월, 금월 지출 금액 조회     | ✅                |                  |
| /api/my-asset-planer/deposit     | GET         | 정기 예금 조회     | ✅                |                  |
