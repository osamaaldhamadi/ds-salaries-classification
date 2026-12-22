# Data Science Salaries: Company Size Classification
University of Hail, machine learning course project.

Predicts company size (S / M / L) from the `ds_salaries.csv` dataset (Kaggle), comparing several scikit-learn and XGBoost classifiers.

Note: the classes are imbalanced, so compare accuracy with the majority-class share and check per-class recall.

The dataset is not included. Place `ds_salaries.csv` next to the notebook.

Best test accuracy: 89%, against 84% for always predicting the majority class (M). Recall on the small class S is low (19%).
