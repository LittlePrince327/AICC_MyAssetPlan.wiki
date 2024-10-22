# AI 모델을 이용한 뉴스의 호재/악재 분류

이 프로젝트는 매일 가져오는 뉴스 데이터를 AI 모델을 사용하여 '호재' 또는 '악재'로 분류하는 모델링 과정입니다. 

주식의 변동률을 기준으로 뉴스를 분류하고, 다양한 AI 모델을 평가하여 최적의 성능을 도출합니다.

## 1. 프로젝트 목표

- 매일 갱신되는 뉴스 데이터를 AI 모델로 분석하여 호재, 악재로 분류
- 주식의 변동률과 뉴스의 상관관계를 바탕으로 데이터 라벨링 및 모델 학습
- 여러 한국어 기반 AI 모델을 평가하고, 성능을 비교하여 최적의 모델 선정

## 2. 파일 경로
[Samsung_News_model_traing.ipynb (삼성전자 학습 파일)](https://github.com/LittlePrince327/AICC_MyAssetPlan/blob/junwoo/server/src/algorithm/stock_predict/news_predict/news_KF-DeBERTa_samsung_addData.ipynb)


## 3. 데이터 전처리

주식 데이터의 변동률을 기준으로 뉴스를 '호재', '악재', '중립'으로 라벨링합니다.

주식 변동률이 4% 이상 상승하면 '호재', 4% 이상 하락하면 '악재'로 분류하며, 그 외의 경우는 '중립'으로 처리합니다. NaN 값은 제외됩니다.

### 주식 변동률에 따른 라벨링

```python
# 4% 이상 상승 = '호재', -4% 이상 하락 = '악재'로 분류
for date, change in stock_data['Change (%)'].items():
    if pd.notna(change):  # NaN 값 제외
        if change >= 4:
            result['날짜'].append(date.date())
            result['분류'].append('호재')
        elif change <= -4:
            result['날짜'].append(date.date())
            result['분류'].append('악재')
        else:
            result['날짜'].append(date.date())
            result['분류'].append('중립')
```
| 모델         | 자산        | 데이터 편향 해결방법        |
|--------------|-------------|-------------------|
| Kf-DeBERTa   | Samsung   | 오버샘플링 호재/악재 * 1.9   |
| Kf-DeBERTa   | Apple       | 오버샘플링 호재/악재 * 1.2   |
| Kf-DeBERTa   | Bitcoin   | 오버샘플링 호재/악재 * 1.9   |
| Kc-BERT      | Samsung   | 오버샘플링 호재 * 1.25 /악재 * 1.35   |
| Kc-BERT      | Apple       | 오버샘플링 |
| Kc-BERT      | Bitcoin   | 오버샘플링 |



## 4. 학습
1. GridSearch를 통한 최적의 파라미터 찾기

2. 과적합 및 과소적합 & 혼동행렬에 값이 0이 없는 파라미터 설정

3. Accuracy를 기준으로 좋은 모델을 저장

4. Kf-DeBERTa-safetensors 확장자로 모델 저장 / 

## 5. 모델 성능 평가 지표

여러 한국어 기반 AI 모델을 사용하여 뉴스 분류 성능을 평가합니다. 각 모델의 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 그리고 F1-Score를 기준으로 성능을 비교합니다.

### 모델 성능 비교 테이블

| Model     | Category  | Accuracy | Precision | Recall | F1-Score |
|-----------|-----------|----------|-----------|--------|----------|
| KcBERT    | Samsung   | 0.69     | 0.81      | 0.68   | 0.65     |
| KcBERT    | Apple     | 0.73     | 0.82      | 0.73   | 0.71     |
| KcBERT    | Bitcoin   | 0.72     | 0.83      | 0.71   | 0.69     |
| KcELECTRA | Samsung   | 0.54     | 0.54      | 0.53   | 0.49     |
| KcELECTRA | Apple     | 0.52     | 0.26      | 0.50   | 0.34     |
| KcELECTRA | Bitcoin   | 0.48     | 0.24      | 0.50   | 0.32     |
| KF-DeBERTa| Samsung   | 0.75     | 0.82      | 0.75   | 0.69     |
| KF-DeBERTa| Apple     | 0.70     | 0.68      | 0.90   | 0.77     |
| KF-DeBERTa| Bitcoin   | 0.72     | 1.00      | 0.41   | 0.58     |
| KoBERT    | Samsung   | 0.51     | 0.26      | 0.50   | 0.34     |
| KoBERT    | Apple     | 0.51     | 0.26      | 0.50   | 0.34     |
| KoBERT    | Bitcoin   | 0.51     | 0.26      | 0.50   | 0.34     |
| Keyword   | Samsung   | 0.50     | 0.33      | 0.30   | 0.31     |
| Keyword   | Apple     | 0.47     | 0.33      | 0.30   | 0.32     |
| Keyword   | Bitcoin   | 0.35     | 0.34      | 0.23   | 0.27     |


## 6. Keyword Classification
뉴스에서 자주 등장한 단어를 "호재" 혹은 "악재"로 분류하여 해당 뉴스 요약문에 어느 단어가 많이 포함돼 있는지에 따라 "호재", "악재"로 분류했다.

nagative_word의 3 단어 이상 겹치면 "악재", posative_word의 3 단어 이상 겹치면 "호재"로 그밖의 중복되거나 포함되지 않으면 "부정확"으로 분류했다.

## 7. 결론
데이터를 직접 라벨링도 한게 아니고, 학습데이터 수가 적다보니 실제 결과값이 만족스럽지못했다.

4%의 기준으로 호재/악재로 분류를 나누기보단 직접 라벨링하고, 데이터 수도 증가시켜야 올바른 학습이 이루어지겠다.

평가지표가 가장 좋게 나온 Kf-DeBERTa모델도 그렇다보니 모델 하나만으로 서비스하기 어려웠다.

그래서 Kf-DeBERTa, KcBERT 모델 두개를 동시에 쓰며, Keyword Classification까지 사용하여 Accuracy, F1-Score를 높였다.

Keyword Classification 결과와 앞서 Kf-DeBERTa, KcBERT 모델 중 하나를 겹치면 최종 분류했다.

<img src="https://github.com/user-attachments/assets/1d258b51-88ce-4cc7-909d-50cdaf39bc8b" width="800"/>

