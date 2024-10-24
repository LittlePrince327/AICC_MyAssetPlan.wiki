# 챗봇 페이지로, 사이트 오른쪽 하단에 챗봇 아이콘이 표시됩니다.

## 챗봇 모델
📌 [Chatbot-Intent-Recognition-Modeling](https://github.com/LittlePrince327/AICC_MyAssetPlan/wiki/Chatbot-Intent-Recognition-Modeling)<br>
📌 [Chatbot-Stock-Market-Response-Generation-Algorithm](https://github.com/LittlePrince327/AICC_MyAssetPlan/wiki/Chatbot-Stock-Market-Response-Generation-Algorithm)
<br><br>
## 전체 프로세스 요약
| Chatbot Process |
|:---:|
| **Client** <br> [Message] |
| &darr; |
|**Controller** <br> [Message, User id] |
| &darr; |
|**Python Process** <br> [Keyword, Query] |
| &darr; |
|**Controller** <br> [Keyword, Query Result] |
| &darr; |
|**Python Process** <br> [Sentence] |
| &darr; |
|**Controller** <br> [Sentence] |
| &darr; |
|**Client**|

# URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|:-------------:|:-----------------:|:------------------:|:------------------:|
| /api/chat-bot/chatList | GET | 사용자별 채팅 데이터 조회 | ✅ |  |
| /api/chat-bot/chatbot | POST | 질문 메세지 전달 | ✅ |  |
| /api/chat-bot/chatDetail/${chatId} | GET | 챗봇 답변별 모달창 데이터 조회| ✅ |  |



# 챗봇 화면 세부 절차
## Client Side
1. 웹 사이트 내 모든 페이지 **오른쪽 하단**에 **챗봇을 켜는 버튼 표시**(**아이콘**)됩니다.
2. 첫 입장 시 **안내 문구**가 출력됩니다.
3. 로그인을 하지 않고 질문 입력 시 **"로그인 후 이용해주세요."** 답변이 출력됩니다.
4. **주가 예측, FAQ 관련 질문**을 입력할 경우 **해당 페이지의 URL**이 출력되며, 클릭 시 해당 페이지로 이동할 수 있습니다.
5. 답변의 길이가 **10줄 이상** 출력될 경우 **"상세 내용"** 버튼이 활성화 되며 **10줄**까지만 내용이 출력됩니다.
6. **"상세 내용"** 버튼 클릭 시 **모달창**으로 답변 내용이 모두 출력됩니다.
7. 답변 옆 **스피커 버튼** 클릭 시 **TTS 기능**을 이용하여 해당 답변 내용을 **소리로 출력**합니다.
8. 채팅창 옆 **마이크 버튼** 클릭 시 **STT 기능**을 이용하여 **음성을 텍스트로 변환**하여 **질문**할 수 있습니다.

## Server Side
1. Node 서버가 활성화 될 때 **Python Process**가 동시에 활성화 됩니다.
2. 사용자가 질문 데이터를 POST로 전달할 경우 우선 **로그인**이 되어 있는지 User_id를 **검증**합니다.
3. **질문 데이터**와 **유저의 ID**를 JSON 형태로 **Python Process**에 전달합니다.
4. **Python Process**에서 **key**와 **query**를 받아 **데이터베이스**에서 해당 쿼리로 조회 후 결과를 **Python Process**로 전달합니다.
5. **Python Process**에서 **생성된 문장**을 전달받아 **Client**로 전달합니다.

## Python Side
1. 데이터를 전달받았을 때 **질문**(**message**)과 **User ID**(**user_id**)를 전달받았는지 **Query 결과**(**result_query**)와 **Keyword**(**key**)를 전달받았는지 검증합니다.
2. **질문**(**message**)과 **User ID**(**user_id**)를 전달받았을 경우 질문에 대한 의도인식을 진행하고 조회할 수 있는 Query와 Key를 생성합니다.
3. **생성된 Query와 Key**를 **Controller**로 전달합니다.
4. **Query 결과**(**result_query**)와 **Keyword**(**key**)를 전달받았을 경우 **Key**를 **기준**으로 **문장 생성 함수**로 **Query 결과**를 전달합니다.
5. **문장 생성 함수**에서 **Query 결과**로 문장을 생성 후 **Contoller**로 전달합니다.

## Controller Code 
📌 [Python Process Start](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/chatbotController.js#L7-L30)

📌 [User ID 검증](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/controllers/chatbotController.js#L67-L70)
### Python Side Code
📌 [입력값 검증](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/algorithm/script/unified_script.py#L2133-L2227)