# Week 2 — Task 04: Feature Engineering and Your First Baseline Model

## What I Did

- Loaded `titanic_clean.csv` (775 rows × 9 numeric columns, with no missing values) from Week 2 Task 03 into `W02-T02_Features.ipynb`.
- Created **4 new features** using domain knowledge:
  1. **`family_size = sibsp + parch + 1`** — Calculates the total number of family members traveling together, including the passenger.
  2. **`is_alone = (family_size == 1).astype(int)`** — Identifies passengers traveling alone (1) or with family members (0).
  3. **`fare_per_person = fare / family_size`** — Calculates the fare per family member to account for shared ticket costs.
  4. **`age_group` (0–4 ordinal categories: Child `<12`, Teen `12–17`, Young Adult `18–35`, Adult `36–55`, Senior `56+`)** — Groups passengers by life stage to capture different survival patterns across age categories.
- Divided the dataset into **80% training and 20% testing data** (620 training rows and 155 testing rows) using `random_state=42`.
- Applied `StandardScaler`, fitting it only on `X_train` before transforming both training and testing data to prevent data leakage.
- Trained a baseline **Logistic Regression** model using the four engineered features and compared it with another model trained using only the original eight features.
- **Pro Challenge:** Extracted passenger titles (`Mr`, `Mrs`, `Miss`, `Master`, and `Rare`) from the `Name` column in Kaggle's `train.csv` and `test.csv`. Compared model performance with and without the `Title` feature and generated `kaggle_titanic_submission.csv` containing 418 predictions.
- **Dataset Hunt (Bonus):** Created `datasets.md` containing two freely available tabular datasets: UCI Adult and Palmer Penguins, with their source and license links.

## Model Comparison — With vs. Without Engineered Features

| Model Variant | Features | Test Accuracy | Test F1 Score | 5-Fold CV Accuracy |
|---|---:|---:|---:|---:|
| Without New Features (Base 8) | 8 | 76.77% (0.7677) | 0.7000 | 75.87% (0.7587) |
| With New Features (Base + 4) | 12 | **80.65% (0.8065)** | **0.7581** | **77.03% (0.7703)** |
| Improvement | +4 | **+3.87 pp** | **+0.0581** | **+1.16 pp** |

### Did Feature Engineering Improve the Model?

Yes. Adding `family_size`, `is_alone`, `fare_per_person`, and `age_group` improved the model's holdout test accuracy from **76.77% to 80.65%**, an increase of **3.87 percentage points**.

The F1 score also increased from 0.7000 to 0.7581, while 5-fold cross-validation accuracy improved by 1.16 percentage points. These results suggest that the additional features helped the model identify useful patterns in passenger survival.

## Pro Challenge — Impact of the Kaggle `Title` Feature

| Kaggle Model Variant (891 Training Rows) | 80/20 Test Accuracy | 5-Fold CV Accuracy |
|---|---:|---:|
| Engineered Features (Without `Title`) | 80.45% (0.8045) | 79.13% (0.7913) |
| Engineered Features + `Title` | **81.56% (0.8156)** | **82.38% (0.8238)** |

Adding the extracted `Title` feature improved both test accuracy and cross-validation accuracy, suggesting that passenger titles provide additional information useful for predicting survival.

## Files in This Folder

- `W02-T02_Features.ipynb` — Executed Jupyter Notebook containing feature engineering, visualizations, confusion matrix, standardized coefficients, model comparisons, and the Kaggle Title Pro Challenge.
- `README.md` — Project overview, feature engineering explanations, and model performance comparisons.
- `datasets.md` — Bonus Dataset Hunt containing two open-license tabular datasets and their source links.