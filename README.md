# IITG-CnA-Task
The AgriIntel project aims to build a robust, data-driven machine learning model to accurately predict farmer income. By leveraging an extensive dataset encompassing farmer demography, land holdings, local climatic profiles, and socio-economic indicators, the project seeks to uncover the complex web of interacting variables that influence agricultural income. 
The foundation of the predictive model was established through rigorous data cleaning, preprocessing, and exploratory analysis.
To capture the temporal and seasonal aspects of farming, new features were synthesized. The modeling strategy was designed to handle a mix of numerical and categorical variables while preventing data leakage.

Baseline Model: A baseline LinearRegression model was initially trained on the preprocessed split to establish a benchmark for performance.
Advanced Ensemble Models: Recognizing that farmer income is influenced by non-linear, interacting variables, the team transitioned to tree-based ensemble methods, specifically XGBoost (e.g., model_land_holding and model_xgboost_extended), to capture complex relationships in the data. To optimize the XGBoost models and minimize the Mean Absolute Percentage Error (MAPE), systematic hyperparameter tuning was conducted with GridSearchCV.


