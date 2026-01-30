### Corporate Distress Predicition

#### Problem Statement
- Predicting distress is important to investors to avoid loss in investment. By knowing the early sign, they can cope earlier and prevent/reduce losses.
- It is also important to corporate management to identify the future of the company. They can take action earlier by focusing on survival (low risk project) rather than expansion (high risk project).
- We use items from financial statement to predict distress company using ML model, a more modern approach compared to Altman Z-score.

#### Cost Discussion
- If we overpredict distress, it will cost the investors an oppurtunity to gain from that company.
- If we underpredict distress, it will cost the investors their whole investment.

- If we overpredict distress, it will cost the management opportunity to expand their business earlier.
- If we underpredict distress, it will cost the management bankruptcy.

- Therefore, it is riskier to underpredict. So, we need to prioritize getting high true positive even if false positive increase.
- As such, the best metrics to optimize would be Recall = TP/(TP+FN) accompanied by Precision = TP/(TP+FP).
- We can look at the Precision-Recall curve and choose a suitable threshold with high recall.

- We add a constraint that recall must be more than 0.7, from there we will maximize precision.

#### Objective
- Choose a model that can predict financial distress of companies in Bursa Malaysia Market.
- Determine important items in financial statement that gives signal of distress.