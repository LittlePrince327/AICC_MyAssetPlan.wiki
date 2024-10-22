관리자 권한을 가진 사용자만 이용할 수 있는 페이지로, 사용자 관리가 가능합니다.

# URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|:-------------:|:-----------------:|:------------------:|:------------------:|
| /api/admin/admin        | GET        | 모든 사용자 정보 조회   | ✅                | ✅                 |
| /api/admin/warning-count     | GET         | 경고 횟수 조회     | ✅                |                   |
| /api/admin/warning       | POST        | 경고 업데이트        | ✅                | ✅                 |
| /api/admin/delete/:id     | DELETE         | 사용자 삭제     | ✅                | ✅                 |



# 관리자 화면 세부 절차
## Client Side
1. 관리자 권한 확인 요청 전송
2. 화면 로드

## Server Side
1. 요청 온 관리자 권한 확인 
📌 [코드 확인](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/AdminController.js#L3C1-L22C3)
- `/api/admin/admin` 관리자인 경우에만 모든 사용자 정보를 반환합니다. 
📌 [코드 확인](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/AdminController.js#L51C1-L96C3)
2. 관리자 작업 처리 
- `/api/admin/warning` POST 요청을 통한 해당 사용자 경고 횟수를 업데이트 합니다. 
📌 [코드 확인](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/AdminController.js#L98C1-L113C3)
- `/api/admin/delete/:id` DELETE 요청을 통한 해당 사용자 정보를 삭제 합니다. 
📌 [코드 확인](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/AdminController.js#L115C1-L129C3)
- 모든 작업에 있어서 관리자 권한이 확인된 이후에만 처리합니다. 
