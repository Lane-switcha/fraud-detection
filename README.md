# Card fraud detection

A Python project that finds fraudulent card transactions in data where only 0.17% of transactions are fraud, and sets the alert threshold by what each kind of mistake costs.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lane-switcha/fraud-detection/blob/main/fraud_detection.ipynb)

## Results

Measured on a test set of 56,962 transactions that the model never saw during training:

| Measure | Result |
| --- | --- |
| Fraud caught | 82.8% (82 of 99 cases) |
| Alerts that were real fraud | 89.1% |
| False alarms | 10 out of 56,863 genuine transactions (1.8 per 10,000) |
| Value of fraud caught | 72.7% (€7,175 of €9,874) |
| PR-AUC | 0.872 |

Choosing the alert threshold by cost (0.23) instead of the usual default (0.5) cut the cost of mistakes on the validation set from €7,065 to €4,382, a 38% reduction.

<img src="images/confusion_matrix.png" width="320"> <img src="images/cost_by_threshold.png" width="480">

## Approach

1. **Data.** 284,807 card transactions made by European cardholders over two days in September 2013, of which 492 are fraud. Features `V1` to `V28` are anonymised principal components, plus the transaction amount.
2. **Split.** 60% training, 20% validation and 20% test, each with the same fraud rate. The test set is used only once, at the end.
3. **Models.** Logistic regression as a baseline, a random forest and gradient boosting. The first two give fraud cases extra weight so they are not drowned out.
4. **Judging the models.** Accuracy is useless here, since labelling everything as genuine scores 99.8%. I compare models on PR-AUC, which measures how well they catch fraud without raising false alarms.
5. **Alert threshold.** A missed fraud costs the transaction amount, and a false alarm is assumed to cost €5 in staff time and customer goodwill. I pick the threshold with the lowest total cost on the validation set.
6. **What drives the predictions.** Permutation importance shows which features the model relies on most. The top five are V4, V14, V10, V11 and V17.

### Model comparison (validation set)

| Model | PR-AUC | ROC-AUC |
| --- | --- | --- |
| Random forest | 0.800 | 0.940 |
| Logistic regression | 0.685 | 0.979 |
| Gradient boosting | 0.631 | 0.883 |

Logistic regression has the best ROC-AUC but a much lower PR-AUC. This shows why ROC-AUC can be misleading when fraud is this rare.

<img src="images/pr_curves.png" width="480">

## Limitations and next steps

- The features are anonymised, so the model's reasoning cannot be explained in business terms.
- The data covers two days and was split randomly. A production model should be tested on data from later than it was trained on.
- The €5 false alarm cost is an assumption. A bank would use its own figures.
- Next: tune gradient boosting, validate on later time periods, and calibrate the scores so fraud teams can prioritise alerts.

## Run it yourself

Click **Open in Colab** above, then choose **Runtime > Run all**. The data downloads automatically from OpenML.

To run it on your own machine:

```
pip install -r requirements.txt
jupyter notebook fraud_detection.ipynb
```

## Data source

Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson and Gianluca Bontempi. *Calibrating Probability with Undersampling for Unbalanced Classification.* IEEE Symposium on Computational Intelligence and Data Mining, 2015. Available as [OpenML dataset 1597](https://www.openml.org/d/1597).
