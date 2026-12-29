# Machine Learning Failure Studies
## Overview
Experiments on when and why machine learning models fail, and what fixes them.

## Studies
| # | Question | Key finding | Status |
|---|---|---|---|
| 01 | [When do simple classifiers fail?](01-when-classifiers-fail) | No model was best everywhere. With rare classes, accuracy rose while recall collapsed. | Complete |

## Approach
1. Change one main factor at a time.
2. Repeat with different random seeds.
3. Explain why each failure happens.
4. Test a fix where possible.

## Structure
Each study has its own folder with a `README.md`, `experiments.ipynb` and `figures/`.
## Tools
Python, NumPy, Matplotlib, scikit-learn, Jupyter.

## Setup
```
pip install -r requirements.txt
```
Open a study's `experiments.ipynb` and choose **Run All**.

## License
MIT
