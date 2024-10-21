# 뉴스 확인 페이지

**뉴스 확인 페이지**는 업데이트 날짜 기준 그 날의 뉴스를 가져와 요약하고, 모델을 통해 호재와 악재를 분류하여 화면에서 확인할 수 있는 페이지입니다.

# 데이터 수집

데이터 수집은 README의 **6. 데이터**의 **전체 데이터 수집 설명** 항목을 참고하여 주세요.

# URL 구조
| app  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/news-check/newscheck        | GET        | 뉴스 데이터 조회  | ✅                |                  |


# 주가 비교 화면 세부 절차
## Client Side
1. `/api/news-check/newscheck` GET 요청을 통해 뉴스의 제목, 본문 요약문, 링크, 호재/악재 분류 데이터를 조회합니다.
2. 가져온 데이터가 호재일 경우 올라가는 이미지를 표시하고, 악재일 경우 내려가는 이미지를 표시합니다.
3. 원문 링크를 클릭하여 뉴스의 자세한 본문을 볼 수 있습니다.

## Server Side
1. 뉴스의 제목, 본문 요약문, 링크, 호재/악재 분류 데이터를 조회합니다.
2. 뉴스의 제목에 "호재입니다." 또는 "악재입니다." 텍스트를 분리하여 전달합니다.

## Controller Code
📌 [데이터 조회](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/newsCheckController.js#L5-L8)

📌 [제목 텍스트 분리](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/newsCheckController.js#L10-L20)