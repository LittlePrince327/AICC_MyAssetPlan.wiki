매일 가져오는 뉴스를 뉴스를 호재 혹은 악재로 분류하기위한 AI모델링입니다.

# 3. 평가지표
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