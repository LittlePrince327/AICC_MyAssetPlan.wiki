# 주가 비교 페이지

**주가 비교 페이지**는 2014년 9월 17일부터 현재까지의 삼성전자, 애플, 비트코인의 주가, 가격과 한국과 미국의 경제지표, 금, 유가, 환율 등의 정보를 가져와 비교할 수 있는 페이지입니다.

# 데이터 수집

데이터 수집은 README의 **6. 데이터**의 **전체 데이터 수집 설명** 항목을 참고하여 주세요.

# URL 구조
| app  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/stock-chart/stock        | GET        | 주가 및 경제지표 조회  | ✅                |                  |


# 주가 비교 화면 세부 절차
## Client Side
1. `/api/stock-chart/stock` GET 요청을 통해 삼성전자, 애플의 주가, 비트코인의 가격 정보, 한국과 미국의 경제지표, 금, 유가, 환율 등의 정보를 조회합니다.
2. 조회된 데이터의 Key값과 Client에 표시될 데이터의 Key를 비교하여 화면에 출력합니다.
3. 삼성전자와 애플의 PER, PBR 값은 그래프 하단에 출력합니다.

## Server Side
1. 삼성전자, 애플의 주가, 비트코인의 가격 정보, 한국과 미국의 경제지표, 금, 유가, 환율 등의 정보를 조회합니다.
2. 각 테이블별 Dictionary를 map함수를 이용하여 하나의 Dictionary로 만들고, Client에서 인식할 수 있도록 Key 값을 변경합니다.
3. 삼성전자와 애플의 PER, PBR 값은 별도로 조회하여 Dictionary로 만들어 전달합니다.

## Controller Code
📌 [데이터 조회](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/stockChartController.js#L3-L33)

📌 [Key 매칭](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/stockChartController.js#L35-L77)

📌 [Dictionary Merge](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/stockChartController.js#L89-L94)

📌 [PER, PBR 조회](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/stockChartController.js#L79-L87)