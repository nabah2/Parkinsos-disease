Project Overview

This project explores Parkinson's disease classification using biomedical voice measurements and supervised machine learning.

Author: Nagendra Bahadur

Dataset:

Source: Kaggle Parkinson's Disease Dataset

Total recordings: 195

Participants: 31

Input features: 22

Target variable: Status (0 = Healthy, 1 = Parkinson's disease)

Methodology:

Data collection and cleaning

Exploratory data analysis

Feature standardization

Patient-level training and testing split

Model training and evaluation

Four-fold cross-validation

Feature importance analysis

Machine Learning Algorithms

Logistic Regression

K-Nearest Neighbors

Support Vector Machine

Decision Tree

Random Forest

XGBoost

Final Results:

Logistic Regression was selected based on its highest cross-validation Macro F1 score.

Evaluation Metric

Result:

Cross-validation accuracy
75.45%

Cross-validation Macro F1
65.96%

Test accuracy
86.05%

Precision
83.78%

Recall
100%

Positive-class F1-score
91.18%

ROC-AUC
95.70%

Top Three Predictive Features:

PPE

MDVP:APQ

spread1

Technologies Used:

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Google Colab and GitHub.

Research References:

Shokrpour et al. (2025)

Rabie and Akhloufi (2025)

Conclusion:

The results demonstrate the potential of machine learning for voice-based Parkinson's disease classification. However, the small and imbalanced dataset requires further independent validation.

This project is intended for educational and research purposes only, not clinical diagnosis.
