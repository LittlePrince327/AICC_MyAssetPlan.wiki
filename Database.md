# 데이터베이스

**데이터베이스**는 **MariaDB**를 사용했으며, 데이터 수집, 처리, 저장을 한 번에 처리할 수 있는 **데이터 파이프라인**을 Python으로 작성했습니다.
주가 및 경제지표 데이터 특성 상 매일 업데이트 되는 데이터와 일정 기간의 데이터를 한번에 저장시키기 위해 30일의 데이터를 검증 과정을 거쳐 적재했습니다.

# 데이터 수집
1. README의 **6. 데이터**의 **전체 데이터 수집 설명** 항목에 작성된 Python 라이브러리, Open API를 이용하여 데이터를 수집했습니다.
2. 가져온 데이터를 Pandas를 이용하여 DataFrame으로 변환했습니다.

# 데이터 적재 (초기 세팅)
1. DataFrame을 pymysql 라이브러리를 이용하여 Insert 쿼리로 데이터를 적재하였습니다.

# 데이터 업데이트
1. 적재와 동일하게 pymysql 라이브러리를 이용했습니다.
2. Insert 쿼리에 ON DUPLICATE KEY UPDATE 명령어를 추가하여 중복 데이터 제외 데이터를 적재했습니다.  


## Python Code
📌 [데이터 조회](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/newsCheckController.js#L5-L8)

📌 [데이터 가져오기](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/DB_setting.py#L803-L1178)

📌 [데이터 적재](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/DB_setting.py#L1182-L1265)

📌 [데이터 업데이트](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/DB_update.py#L1160-L1237)

📌 [데이터베이스 생성 쿼리](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/MAP_project_create_table.sql)