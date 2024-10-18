# MAP 재무 관리 화면
계좌번호가 등록되어있는 사용자에 한해서 이용 가능합니다. 

사용자의 총 자산, 금월 지출과 전월 지출을 원 그래프로 확인할 수 있으며 예적금과 대출에 대한 대시 보드, 보유 투자에 대한 대시 보드와 추가 업데이트가 가능합니다.

## URL 구조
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


## MAP 재무 관리 화면 세부 절차
### Client Side
1. `/api/my-asset-planer/check-bank-account` 요청을 통한 사용자 계좌 정보 유무를 판단합니다.
2. 없을 경우 마이페이지에서 업데이트를 부탁하는 안내를 띄웁니다.
3. 있을 경우 각 요청에 대한 데이터를 요청하여 표시합니다.
4. 모달 창이나 수정에 대한 요청을 통해 화면에 표시합니다.

### Server Side
1. `/check-bank-account` 에 대한 유무 판단 후, 각 요청을 처리합니다. 
2. 총 예적금, 총 대출에 대한 업데이트가 가능합니다. 
3. 보유 투자에 대해 '세부 사항' 버튼을 통해 모달 창으로 투자 내역 추가가 가능합니다. 


### Controller Code
📌 [총 자산](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L532C1-L651C3)
- 총 자산은 사용자의 보유 자본, 정기 예금, 적금, 총 입금 내역, 각 투자에 최신 가격과 환율을 곱하여 더하고, 대출과 총 출금 내역을 빼서 계산합니다.

📌 [목표 예산](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L92C1-L138C3)

📌 [금월 및 전월 지출](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L654C1-L701C3)

📌 [예적금 및 대출](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L140C1-L348C3)
- 각 예적금에 대한 월 고정 지출과 전체 금액을 확인할 수 있습니다.
- 대출은 총 대출액과 상환 금액을 확인할 수 있으며 남은 대출액을 앞선 두 값을 계산하여 표시합니다.

📌 [보유 투자 대시 보드](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L351C1-L529C3)
- 현재 자산, 순 수익, 전체 순 수익, 전체 초기 투자 및 현재 투자, 전체 수익률을 계산하여 대시 보드에 표시합니다. 
- 전체 투자에 대한 순 수익과 수익률을 확인할 수 있습니다.
- 각 종목마다 수익률과 총액, 보유 수량을 확인할 수 있습니다.

📌 [보유 투자 내역 추가 및 기록 조회](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/myAssetPlanerController.js#L736C1-L898C1)