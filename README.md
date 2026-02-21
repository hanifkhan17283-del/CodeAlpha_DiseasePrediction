# Disease Prediction using Machine Learning

## Objective
Predict whether a patient has heart disease based on medical data using Machine Learning models.

## Dataset
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)
- Columns include age, sex, chest pain type (cp), blood pressure, cholesterol, fasting blood sugar (fbs), etc.
- Target column: `num` (0 = No Disease, 1 = Disease)

## Data Preprocessing
- Removed unnecessary columns: `id`, `dataset`
- Converted categorical variables using One-Hot Encoding
- Scaled numerical features using StandardScaler
- Converted multi-class target into binary: 0 = No Disease, 1 = Disease

## Models Used
- Logistic Regression
- Random Forest Classifier

## Results
| Model                 | Accuracy | ROC-AUC |
|-----------------------|----------|---------|
| Logistic Regression    | ~83–85% | ~0.83   |
| Random Forest          | ~88%    | 0.88    |

## Instructions to Run
1. Clone the repo.
2. Make sure `heart_disease_uci.csv` is in the same folder.
3. Install dependencies:

```bash
pip install -r requirements.txt