================================================================================
  PREDICTIVE MODELING OF CONSUMER CREDIT CARD DEFAULT
  README
================================================================================

Project Team: Inzwi Zunga, Walter Hernandez, Emmanuel Williams, Colby Papadakis


OVERVIEW
--------
This project develops and evaluates predictive models of consumer credit card
default using the UCI Default of Credit Card Clients dataset (30,000
observations, 23 features). The analysis covers the full data mining lifecycle:
exploratory data analysis, preprocessing, supervised classification,
unsupervised clustering, hyperparameter tuning, and comprehensive evaluation.


REPOSITORY STRUCTURE
--------------------
  credit_default_prediction.ipynb    Main analysis notebook (run this)
  default_of_credit_card_clients.xls UCI dataset (place in same directory)
  README.txt                         This file


HOW TO RUN
----------
Prerequisites:
  Install the required Python packages by running:

    pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xlrd openpyxl

Execution:
  1. Place default_of_credit_card_clients.xls in the same directory as the
     notebook.
  2. Open credit_default_prediction.ipynb in Jupyter Notebook or JupyterLab.
  3. Run all cells sequentially (Kernel > Restart & Run All).
  4. Full execution takes approximately 15-25 minutes depending on hardware.
     The GridSearchCV steps for SVM and Gradient Boosting are the most
     compute-intensive.


NOTEBOOK SECTIONS
-----------------
  1. Environment Setup
     Library imports and configuration.

  2. Data Loading
     Read and inspect the raw dataset.

  3. Exploratory Data Analysis
     Target distribution, demographic and financial feature analysis,
     correlation heatmap.

  4. Data Preprocessing
     Categorical cleaning, feature engineering (6 new derived features),
     train-test split, StandardScaler normalization, SMOTE for class imbalance.

  5. Supervised Learning
     Five models with GridSearchCV hyperparameter tuning:
       - Logistic Regression
       - Decision Tree
       - Random Forest
       - Gradient Boosting
       - Support Vector Machine (SVM)

  6. Model Evaluation
     Accuracy, Precision, Recall, F1 Score, ROC-AUC, confusion matrices,
     ROC curves, classification reports, and feature importance analysis.

  7. Unsupervised Learning
     PCA for dimensionality reduction, K-Means clustering with elbow and
     silhouette analysis, Hierarchical clustering with linkage comparison
     (ward, complete, average).

  8. Cluster Profiling
     Cluster-level feature means and radar chart visualization to identify
     distinct consumer risk segments.

  9. Summary and Discussion
     Hypothesis evaluation, limitations, and future work.


DATASET
-------
  Source:          UCI Machine Learning Repository
  Link:           https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients
  Size:           30,000 observations x 23 features
  Target Variable: Binary - default payment next month (0 = No, 1 = Yes)


KEY DEPENDENCIES
----------------
  Package             Purpose
  ------------------  --------------------------------
  numpy               Numerical computation
  pandas              Data manipulation
  matplotlib          Visualization
  seaborn             Statistical visualization
  scikit-learn        ML models and evaluation
  imbalanced-learn    SMOTE oversampling
  xlrd                Reading .xls files
  openpyxl            Reading .xlsx files

================================================================================
