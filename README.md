# Machine learning exercises: M2 Physics & Energy Engineering, Université Paris-Saclay

*[Version française plus bas](#version-française)*

Six exercise notebooks from my M2 **Machine Learning** course (grade 15.70/20), written in Python with scikit-learn.
The questions were set by the course instructors. Some exercises were done in small groups with classmates and others individually; the analysis and answers in these notebooks are mine.
The course was taught in French. Each notebook is available in English (`en/`) and in the original French (`fr/`), with the same code and results.

## Contents

| # | Topic | Main result | English | Français |
|---|---|---|---|---|
| 01 | **Simple linear regression**: ordinary least squares implemented by hand and checked against scikit-learn; ordered vs random train/test splits with 20 %, 50 % and 80 % training data | Same coefficients as scikit-learn (R² = 0.97). With only 20 % training data, an ordered split gives a test R² of 0.34 against 0.63 for a random split | [en](en/01_simple_linear_regression.ipynb) | [fr](fr/01_simple_linear_regression.ipynb) |
| 02 | **Multiple linear regression**: predicting sales from TV, radio and newspaper advertising budgets | Test R² 0.79 with TV alone → 0.87 with all three budgets (test RMSE 2.02 → 1.62) | [en](en/02_multiple_linear_regression.ipynb) | [fr](fr/02_multiple_linear_regression.ipynb) |
| 03 | **Polynomial regression** on a non-linear dataset | Degree 2: test R² = 0.72, RMSE = 1.07 | [en](en/03_polynomial_regression.ipynb) | [fr](fr/03_polynomial_regression.ipynb) |
| 04 | **KNN vs SVC**: classification of iris species from petal size; effect of k; confusion matrices | KNN (k = 3) and linear SVC both reach 0.93 test accuracy; accuracy falls to 0.65 when k is larger than one class | [en](en/04_knn_vs_svc_classification.ipynb) | [fr](fr/04_knn_vs_svc_classification.ipynb) |
| 05 | **Cross-validation**: overfitting of a decision tree on California housing; 10-fold cross-validation | Training error ≈ 0 but test MAE = 0.45 (≈ $45,000); cross-validated MAE = 0.460 ± 0.014 | [en](en/05_cross_validation_decision_tree.ipynb) | [fr](fr/05_cross_validation_decision_tree.ipynb) |
| 06 | **SVM hyperparameter tuning**: Titanic survival; GridSearchCV and RandomizedSearchCV | Test accuracy 0.80 (linear kernel, default settings) → 0.85 (tuned RBF kernel) | [en](en/06_svm_hyperparameter_tuning.ipynb) | [fr](fr/06_svm_hyperparameter_tuning.ipynb) |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Open any notebook in `en/` or `fr/`. Both read their data from the shared `data/` folder with relative paths. Every train/test split and model uses a fixed random seed, so the results above can be reproduced.

## Data

| File | Used in | Source |
|---|---|---|
| `I_U.csv`, `dataset.csv` | 01 | provided with the course |
| `advertising.csv` | 02 | Advertising dataset from *An Introduction to Statistical Learning* (James et al.) |
| `data_RP.csv` | 03 | provided with the course |
| `iris.csv` | 04 | Iris dataset (Fisher, 1936), course copy |
| `California_housing_data.csv` | 05 | California housing (Pace & Barry, 1997), also available through `sklearn.datasets.fetch_california_housing` |
| `titanic.csv` | 06 | Titanic passenger data, as distributed for teaching (e.g. Kaggle, OpenML) |

Revised in December 2026: bug fixes, reproducible splits, relative paths, fresh outputs and English translation.

---

## Version française

Six notebooks d'exercices de mon cours de **Machine Learning** du Master 2 Physique et Ingénierie de l'Énergie (Université Paris-Saclay, note 15,70/20), en Python avec scikit-learn.
Les questions ont été posées par les enseignants du cours. Certains exercices ont été faits en groupe avec des camarades, d'autres individuellement ; l'analyse et les réponses de ces notebooks sont les miennes.
Les notebooks originaux en français sont dans `fr/`, et leur traduction anglaise dans `en/` : même code, mêmes résultats.

Thèmes : régression linéaire simple (moindres carrés implémentés à la main) et multiple, régression polynomiale, classification KNN et SVC, validation croisée d'un arbre de décision, réglage des hyperparamètres d'un SVM. Les principaux résultats sont dans le tableau ci-dessus.

Pour lancer les notebooks : `pip install -r requirements.txt`, puis `jupyter notebook`.
