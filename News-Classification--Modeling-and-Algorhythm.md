# AI 모델을 이용한 뉴스의 호재/악재 분류

이 프로젝트는 매일 가져오는 뉴스 데이터를 AI 모델을 사용하여 '호재' 또는 '악재'로 분류하는 모델링 과정입니다. 

주식의 변동률을 기준으로 뉴스를 분류하고, 다양한 AI 모델을 평가하여 최적의 성능을 도출합니다.

## 1. 프로젝트 목표

- 매일 갱신되는 뉴스 데이터를 AI 모델로 분석하여 호재, 악재로 분류
- 주식의 변동률과 뉴스의 상관관계를 바탕으로 데이터 라벨링 및 모델 학습
- 여러 한국어 기반 AI 모델을 평가하고, 성능을 비교하여 최적의 모델 선정

## 2. 데이터 전처리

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


## 3. 학습

## 4. 모델 성능 평가 지표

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


## 5. Kiword Classification

## 6. 결론
