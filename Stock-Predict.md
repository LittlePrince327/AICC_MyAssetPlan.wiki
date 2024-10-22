주식 예측은 삼성전자, 애플, 비트코인의 단기 예측 AI를 만들었습니다.

ARIMA, SARIMA, Prophet, GRU, Exponential Smoothing, Seq2Seq, TFT, Support Vector Machine, XGBoost, Longformer, SARIMA, XGBoost

모델을 사용하였고, 그 중에서 삼성전자는 "XGBoost", 애플과 비트코인 "SARIMA"를 사용했습니다.

# 1. 주가 예측 모델의 경제 지표
아래 경제지표는 일부 모델에만 적용했습니다.

## 삼성전자와 관련된 경제지표
- **주요 경제 지표**:
  - `mei_gold`: 금 가격
  - `mei_sp500`: S&P 500
  - `mei_kospi`: 코스피
- **한국 경제 지표**:
  - `kei_m2_avg`: M2 통화 공급 (평잔)
  - `kei_fr`: 외환 보유액

---

## 애플 주가 예측
- **주요 경제 지표**:
  - `환율`: 환율
  - `mei_sp500`: S&P 500
  - `cpi_yoy`: 미국 소비자 물가 지수 (CPI)(전년)
  - `cpi_mom`: 미국 소비자 물가 지수 (CPI)(전월)
  - `personal_expenditure_mom`: 개인 지출 (전월)

---

## 비트코인 가격 예측
- **주요 경제 지표**:
  - `dj_cpi_yoy`: 다우존스 미국 소비자 물가 지수 (CPI)(전년)
  - `무역수지`: 무역 수지
  - `personal_expenditure_mom`: 개인 지출 (전월)
  - `retail_sales_mom`: 소매 판매 (전월)

# 2. 모델별 설명
1. **[ARIMA ](https://https://wikidocs.net/202626)**  

   시계열 데이터 예측에 많이 사용되는 통계적 모델로 과거의 데이터를 기반으로 미래의 주가를 예측합니다.

2. [**SARIMA**](https://www.geeksforgeeks.org/sarima-seasonal-autoregressive-integrated-moving-average/)

   SARIMA 모델은 '계절성 자기 회귀 통합 이동 평균 모델'이라고 하며, 복잡한 시계열 데이터, 특히 계절적 변동성을 가진 데이터를 분석하는 고급 통계적 방법입니다. 이 모델은 시계열 데이터에서 계절성과 비계절성을 모두 반영할 수 있습니다.

   파라미터로 사용된 경제지표
   
   사리마만 다른 경제지표로 학습하여 주가예측을 진행했습니다.
   - **소비자 물가 지수 (CPI)**
   - **실업률**
   - **연방 준비제도 금리**
   - **달러 환율**
   - **소비자 신뢰 지수**
   - **산업 생산 지수**



3. **[Prophet](https://hyperconnect.github.io/2020/03/09/prophet-package.html)**  
   Facebook에서 개발한 시계열 예측 모델로, 비즈니스 시계열 데이터에서 흔히 발생하는 결측값, 변화하는 계절성, 휴일의 영향을 다룰 수 있도록 설계되었습니다. Prophet 모델은 특정한 사전 지식 없이도 사용하기 쉬운 점이 특징입니다.

4. **[LSTM](https://m.blog.naver.com/beyondlegend/222515160840)**  
   순환 신경망(RNN)의 한 종류로, 장기 의존성 문제를 해결하기 위해 게이트 구조를 사용하여 시계열 데이터를 처리합니다.

5. **[Exponential Smoothing](https://needmorecaffeine.tistory.com/26)**  

   최근 실적 데이터에 많은 비중을 두고 오래된 데이터일수록 적은 비중을 두어 예측하는 방법입니다.  
   - **파라미터 옵션 설정**  
   - `트렌드(추세) 요소(trend)`: 데이터가 장기적인 측면에서 증가하거나 감소하는 모양새를 의미.
   - `순환 요소(cycle)`: 불규칙적이며 반복적인 장기적인 변화 현상을 의미. 급격한 변화가 없다면 지속되는 특징.
   - `계절 요소(seasonal)`: 주, 월, 분기, 반기, 1년 등 특정 주기로 반복되는 특징을 의미.
   - `불규칙 요소(random/residual)`: 일정한 규칙성을 인지할 수 없는 변동의 유형.

   - **옵션 설명**  
     - 'add(덧셈)'옵션: 추세, 순환, 계절, 불규칙의 합. Trend와 Seasonal이 별개.
     - 'mul(곱셈)'옵션: 추세, 순환, 계절, 불규칙의 곱. 시간이 지남에 따라 변동폭이 증가.
     - 'Damping'옵션: 시간의 경과에 따라 추세(trend)가 점차 감소하거나 완화되는 효과.

6. **[Seq2Seq (Sequence to Sequence)](https://velog.io/@lighthouse97/seq2seq-%EB%AA%A8%EB%8D%B8%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B4%ED%95%B4)**

   Seq2seq 모델은 시퀀스 데이터의 시간적 의존성을 모델링하는 데 중점을 두며, 합성곱 커널을 필요로 하지 않습니다. 대신, 각 시간 스텝에서의 정보를 처리하고 다음 스텝으로 전달하는 메커니즘을 사용합니다.

7. **[TFT(Temporal Fusion Transformer)](https://bigwaveai.tistory.com/5)**
   시계열 예측을 위한 트랜스포머 기반 모델로, 다양한 시계열 데이터를 동시에 처리하고 장기적인 의존성을 잘 모델링합니다.

8. **[SVR (Support Vector Regression)](https://m.blog.naver.com/jaehong7719/221928401297)**
   위 모델은 경제지표를 파라미터로 활용했으며, 회귀 분석을 수행하기 위한 서포트 벡터 머신(SVM)의 확장입니다. SVR은 데이터의 패턴을 학습하여 연속적인 값을 예측하는 데 사용됩니다. 커널 함수에 의해 결정되는 손실을 최소화하면서 과적합을 방지하기 위한 적절한 모델을 생성합니다. SVR은 적은 데이터로도 좋은 성능을 보이며, 과적합을 방지하기 위한 규제 기능이 있어 일반화 능력이 뛰어납니다.

9. **[XGBoost](https://www.marketcalls.in/machine-learning/predicting-stock-price-and-market-direction-using-xgboost-machine-learning-algorithm.html)**  
   위 모델은 예측 성능은 뛰어나지만 시계열 데이터를 고려하지 않고 예측을 진행합니다. 따라서 Shift 기법을 적용하여 시계열 데이터로 인식시켜 예측에 사용했습니다

10. **[Longformer](https://velog.io/@kangmin/%EB%85%BC%EB%AC%B8-%EB%A6%AC%EB%B7%B0-Longformer-The-Long-Document-Transformer)**  

    위 모델은 경제지표를 파라미터로 활용했으며, 긴 입력 시퀀스를 처리하기 위해 설계된 트랜스포머 모델로, 효율적인 주의 메커니즘을 사용하여 큰 시계열 데이터 처리에 유리합니다. 위 경제지표를 적용하여 다음 모델을 만들었다.

# 3. 평가지표
| Asset      | Model                |     MSE |    RMSE |    MAE |    R² |
|------------|----------------------|---------|---------|--------|-------|
| 비트코인   | ARIMA                | 22251423 |  4717.14 | 2528.73 | 0.94  |
| 비트코인   | Exponential Smoothing |  4625475 |  4766.56 | 1832.40 | 0.59  |
| 비트코인   | GRU                  | 11994130 |      0.05 |   0.05 | 0.79  |
| 비트코인   | LSTM                 |      0.13 |   0.36 |   0.27 | -1.26 |
| 비트코인   | Prophet              | 22720073 |  4766.56 | 3358.27 | 0.94  |
| 비트코인   | SVR                  | 5.15E+08 | 22699.71 | 16210.10 | 0.47  |
| 비트코인   | TFT                  |        0 |   0.02 |   0.01 | 0.99  |
| 비트코인   | XGBoost              | 68649034 | 8285.47 | 6224.38 | -6.25 |
| 비트코인   | SARIMA               |   1658.31 | 2750000 | 1350.67 | 0.49  |
| 삼성전자   | ARIMA                | 11466049 |  3386.16 | 2477.72 | 0.97  |
| 삼성전자   | Exponential Smoothing |  923547.8 |  2457.07 |  748.74 | 0.86  |
| 삼성전자   | GRU                  |  7075417 |      0.02 |   0.01 | 0.99  |
| 삼성전자   | LSTM                 |        0 |   0.04 |   0.03 | 0.85  |
| 삼성전자   | Prophet              | 6037176 |  2457.07 | 1772.96 | 0.98  |
| 삼성전자   | SVR                  | 17999034 | 4242.53 | 3017.59 | 0.99  |
| 삼성전자   | TFT                  |        0 |   0.02 |   0.01 | 0.98  |
| 삼성전자   | XGBoost              | 83961281 |  9163.00 | 7857.72 | -1.10 |
| 삼성전자   | SARIMA               | 42998299.79 | 6557.30 | 5392.13 | 0.42  |
| 애플       | ARIMA                |     55.49 |   7.45 |   5.14 | 0.99  |
| 애플       | Exponential Smoothing |     20.90 |   7.72 |   3.70 | 0.82  |
| 애플       | GRU                  |     44.06 |   0.02 |   0.01 | 0.98  |
| 애플       | LSTM                 |        0 |   0.02 |   0.01 | 0.97  |
| 애플       | Prophet              |     49.66 |   7.05 |   5.16 | 0.99  |
| 애플       | SVR                  |      2.17 |   7.72 |   5.45 | 0.89  |
| 애플       | TFT                  |        0 |   0.05 |   0.05 | 0.79  |
| 애플       | XGBoost              |      2.65 |   1.63 |   1.02 | 0.99  |
| 애플       | SARIMA               |     12.34 |  12.34 |  10.47 | 0.52  |

# 4. 학습 및 추론 파일
📌 [Apple_predict_model_traing.ipynb (애플 학습 파일)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/algorithm/stock_predict/regression_predict/regression_apple_sarima.ipynb)

📌 [Bitcoin_predict_model_traing.ipynb (비트코인 학습 파일)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/algorithm/stock_predict/regression_predict/regression_bitcoin_sarima.ipynb)

📌 [Samsung_predict_model_traing.ipynb (삼성전자 학습 파일)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/server/src/algorithm/stock_predict/regression_predict/regression_samsung_xgboost.ipynb)

📌 [DB_update.py (SARIMA 예측 함수)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/DB_update.py#L907-L947)

📌 [DB_update.py (XGBoost 예측 함수)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/main/map_database/DB_update.py#L891-L905)

# 5. XGBoost
## 1. 데이터 수집

**학습 데이터 기간**: 2014년 9월 17일 ~ 2024년 8월 24일

**수집된 주가 관련 지표**:
- ** 주가(삼성전자) 일단위 가격 **

## 2. 데이터 전처리

- **목적**: XGBoost는 시계열 데이터를 인식하지 못하여 인식할 수 있도록 합니다.
- **과정**: 
   - **Shift 기법**을 적용시켜 과거의 데이터를 예측할 데이터의 입력 값으로 설정하는 방법으로 컬럼을 새로 만들어 입력 값으로 사용합니다.
   - Shift 기법 : 데이터 값들을 약간 조정해 모델이 더 정확하게 예측할 수 있도록 도와주는 방법
## 3. 학습
- **GridSearch**  : GridSearch를 통해 최적의 파라미터를 찾았습니다.
- **교차검증** : 보다 부족한 데이터를 교차검증을 통해 해결했습니다.
- **neg_mean_squared_error** : MSE의 부호를 반대로 하여 작은 값을 찾는 평가지표로 GridSearch의 파라미터를 평가합니다.
- **모델 설정**: XGBoost 모델을 기반으로 Shift 기법을 사용하여 시계열 데이터를 학습합니다.

## 4. 평가지표

- **MAE**, **MSE**, **RMSE**, **R²**

각 지표를 통해 예측값과 실제값 간의 차이를 분석하고, 모델의 예측 성능을 평가합니다.

---
| 자산     | 모델   | MAE     | MSE       | RMSE    | R²   |
|----------|--------|---------|-----------|---------|------|
| 삼성전자 | XGBoost | 83961280.50064681 | 9163.038824573801 | 7857.725966631356 | -1.1308577596526548 |

## 5. 모델 저장

- 학습된 모델을 **pkl 파일**로 저장하여 재사용할 수 있도록 합니다.
  - 모델 저장 방식: Python의 `pickle` 라이브러리를 사용하여 모델 객체를 직렬화(serialize)한 후 저장.
  - 저장된 모델은 추후 새로운 데이터에 대한 예측에 사용될 수 있습니다.

# 6. Sarima
## 1. 데이터 수집

**학습 데이터 기간**: 2021년 1월 2일 ~ 2024년 8월 24일

**수집된 주가 관련 지표**:
- ** 주가(애플, 비트코인) 일단위 가격
- **소비자 물가 지수 (CPI)**: 시장에서 소비자가 구매하는 상품과 서비스의 가격 변동을 측정한 지수.
- **실업률**: 전체 경제 인구에서 일할 의사와 능력이 있으나 직업을 구하지 못한 사람들의 비율.
- **연방 준비제도 금리**: 미국 중앙은행이 설정한 기준 금리로, 금융 시장에 중요한 영향을 미침.
- **달러 환율**: 미국 달러와 다른 통화 간의 환율.
- **소비자 신뢰 지수**: 소비자들이 경제 상황에 대해 얼마나 낙관적 또는 비관적인지 나타내는 지표.
- **산업 생산 지수**: 제조업, 광업, 전기, 가스 등의 산업 생산 활동을 반영한 지수.

## 2. 데이터 전처리

- **목적**: 학습에 사용할 데이터를 효과적으로 관리하고 분석하기 위해 특정 기간의 데이터를 필터링합니다.
- **과정**: 
   - **시작 날짜**와 **끝 날짜**를 설정하여 해당 기간 내의 데이터를 추출합니다.
   - 불필요한 데이터, 결측값, 이상치를 처리하고, 모델 학습에 적합한 형태로 데이터를 준비합니다.
   - 시간 순서에 따라 데이터 정렬 및 필요한 경우 파생 변수를 생성하여 추가합니다.

## 3. 학습

- **모델 설정**: SARIMA 모델을 기반으로 시계열 데이터를 학습합니다.
   - **비계설정 (p, d, q)**: 비계열 모형의 파라미터 설정
     - `p`: 자기회귀(AR) 항의 차수
     - `d`: 차분을 통해 데이터를 정상화하는 차수
     - `q`: 이동 평균(MA) 항의 차수
   - **계절성 파라미터 (P, D, Q)**: 계절성을 반영하는 추가 파라미터 설정
     - `P`: 계절 자기회귀 항의 차수
     - `D`: 계절 차분 차수
     - `Q`: 계절 이동 평균 항의 차수
   - 설정된 파라미터에 따라 모델을 적합시킵니다.

## 4. 평가지표

- **MAE**, **MSE**, **RMSE**, **R²**

각 지표를 통해 예측값과 실제값 간의 차이를 분석하고, 모델의 예측 성능을 평가합니다.

---

| 자산     | 모델   | MAE     | MSE       | RMSE    | R²   |
|----------|--------|---------|-----------|---------|------|
| 비트코인 | SARIMA | 1658.31 | 2750000   | 1350.67 | 0.49 |
| 애플     | SARIMA | 12.34   | 12.34     | 10.47   | 0.52 |


## 5. 모델 저장

- 학습된 모델을 **pkl 파일**로 저장하여 재사용할 수 있도록 합니다.
  - 모델 저장 방식: Python의 `pickle` 라이브러리를 사용하여 모델 객체를 직렬화(serialize)한 후 저장.
  - 저장된 모델은 추후 새로운 데이터에 대한 예측에 사용될 수 있습니다.
