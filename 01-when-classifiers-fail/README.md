# When Do Simple Classifiers Fail?
## Question
When do logistic regression, KNN and a decision tree fail, why, and can it be fixed?

## Method
- Models: logistic regression (default), KNN (K = 5), decision tree (depth 3).
- One main factor is changed per experiment.
- Results are averaged over 10 random seeds (30 for training size).
- Code: `experiments.ipynb`

## 1. Noise (more class overlap)
| noise | Logistic | KNN | Tree | best possible* |
|---|---|---|---|---|
| 0.5 | 99.8% | 99.8% | 99.2% | 99.8% |
| 1.0 | 92.1% | 90.9% | 89.6% | 92.1% |
| 1.5 | 82.3% | 79.2% | 77.3% | 82.7% |
| 2.0 | 75.2% | 73.0% | 72.1% | 76.0% |
| 3.0 | 67.0% | 63.2% | 64.3% | 68.1% |

*Theoretical limit for two Gaussian classes: Φ(√2 / noise).
All models drop. Logistic regression stays close to the limit, so most of the loss comes from the data itself.

![Noise](figures/noise.png)

## 2. Class imbalance
| rare share | accuracy (Logistic) | recall: Logistic | KNN | Tree |
|---|---|---|---|---|
| 50% | 83.5% | 84.1% | 81.3% | 77.2% |
| 10% | 91.9% | 42.3% | 40.0% | 42.7% |
| 2% | 98.2% | 20.0% | 8.3% | 18.3% |
Accuracy rises while recall collapses. At 2%, always predicting the common class would already score 98%.
![Imbalance](figures/imbalance.png)

**Fix (5% rare), class weights:**
| model | recall | precision | accuracy |
|---|---|---|---|
| Logistic, before → after | 24% → 84% | 64% → 20% | 95% → 82% |
| Tree, before → after | 25% → 80% | 58% → 19% | 95% → 80% |
Far more rare cases are caught, but with many more false alarms.

## 3. Curved data (circles)
| Logistic | KNN | Tree |
|---|---|---|
| 45.2% | 99.9% | 87.3% |
A straight line cannot separate a ring from its centre. KNN follows any shape, and the tree builds a rough box.
**Fix:** adding squared and interaction features raised logistic regression from 45.2% to 99.9%.

![Curved](figures/curved.png)

## 4. Little training data
| examples | Logistic | KNN | Tree |
|---|---|---|---|
| 20 | 80.3% | 78.1% | 73.1% |
| 50 | 81.9% | 79.5% | 76.2% |
| 200 | 82.6% | 80.3% | 79.6% |
| 1000 | 82.7% | 80.2% | 80.8% |
The tree needs the most data and varies the most with 20 examples.

![Little data](figures/little_data.png)

## 5. Real data check (breast cancer)
Malignant cases were removed from the training data only. Recall on the normal test set:
| cancer share in training | Logistic | KNN | Tree |
|---|---|---|---|
| original (~37%) | 93.9% | 91.6% | 86.6% |
| 10% | 86.1% | 71.9% | 76.7% |
| 5% | 82.7% | 58.9% | 71.7% |
| 2% | 67.7% | 35.2% | 61.3% |
The same pattern appears on real data, with KNN hit hardest.

## Conclusion
No model was best everywhere. Logistic regression handled noise and small data well but failed on circles. KNN handled circles but suffered most from rare classes on real data.

## Limitations
- Mostly synthetic, two-feature data.
- Default settings; no hyperparameter tuning.
- Only one real dataset.
- In the real data check, removing cancer cases also shrinks the training set, so two things change.
