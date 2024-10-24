# 데이터 수집
### 학습용 데이터 수집은 각 모델 설명을 참고해주세요.

* **pykrx** : [Library git Link](https://github.com/sharebook-kr/pykrx, "pykrx")
* **yfinance** : [Library git Link](https://github.com/ranaroussi/yfinance, "yfinance")
* **NAVER API** : [NAVER Developer Link](https://developers.naver.com/main/, "NAVER API")
* **FRED API** : [Fred API Site Link](https://fred.stlouisfed.org/docs/api/fred/, "Fred API")
* **한국은행 API** : [한국은행 Link](https://ecos.bok.or.kr/api/#/, "한국은행 API")

---------------------------------------
## Python Library
| yfinance | pykrx |
| --- | --- |
| 삼성전자 종가 기준 주가 | 삼성전자 PER |
| 삼성전자 Outstanding | 삼성전자 PBR |
| Apple 종가 기준 주가 | - |
| Apple Outstanding | - |
| Apple PER | - |
| Apple PBR | - |
| BitCoin 종가 기준 주가 | - |
| NASDAQ | - |
| S&P500 | - |
| (DJI)DOW Jones | - |
| KOSPI | - |
| Gold | - |
| Oil | - |
| 환율 | - |

* Outstanding은 시가총액을 구하기 위해 수집
* 시가총액 = 종가 기준 주가 \* Outstanding
* ROE = PBR \/ PER


---------------------------------------
## Open API
| Fred Open API | 한국은행 Open API | 네이버 Open API |
| --- | --- | --- |
| 미국 GDP | 한국 GDP | 한국 경제 뉴스 | 
| 미국 중앙은행 기준 금리 | 한국 M2 통화 공급 (말잔) | - |
| 미국 수입 물가 지수 | 한국 M2 통화 공급 (평잔) | - |
| PPI(미국 생산자 물가 지수) | 한국 중앙은행 기준 금리 | - |
| CPI(전년대비 미국 소비자 물가 지수) | 생산자 물가 지수 | - |
| CPI(전월대비 미국 소비자 물가 지수) | 수입 물가 지수 | - |
| 미국 무역 수지 | 소비자 물가 지수 | - |
| 미국 CB 소비자 신뢰지수 | 수입 지수 | - |
| 미국 전월대비 개인 지출 | 수출 지수 | - |
| 미국 전월대비 소매 판매 | 소비자 심리 지수 | - |
| 미시간대 소비자 심리 지수 | 기업 경기 실사 지수 | - |
