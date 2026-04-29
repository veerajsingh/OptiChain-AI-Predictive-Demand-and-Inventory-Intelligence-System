# OptiChain AI Project Roadmap

## Phase 1 - Data Preparation

- Collect product sales, region, store type, category, price, discount, promotion, holiday, weather, competitor price, and economic index data.
- Clean missing values and remove invalid records.
- Encode categorical fields such as region, store type, and product category.
- Create time-based features from date.
- Create lag and rolling average demand features.

## Phase 2 - Machine Learning

- Train baseline demand models.
- Train XGBoost Regressor for future demand prediction.
- Train inventory risk classifier for Overstock, Stockout, and Balanced categories.
- Evaluate using MAE, RMSE, R2 score for regression.
- Evaluate using accuracy, precision, recall, F1 score, and confusion matrix for classification.
- Save model artifacts using Joblib.

## Phase 3 - Backend API

- Build Flask API.
- Add `/data` endpoint for dashboard data.
- Add `/predict` endpoint for future demand prediction.
- Enable CORS for React frontend.
- Load trained model and feature columns from backend artifacts.

## Phase 4 - Dashboard UI

- Build React dashboard with dark professional BI styling.
- Add KPI cards for total sales, predicted demand, revenue, risk count, top category, and best region.
- Add demand forecast, inventory risk, analytics, smart insights, and product search pages.
- Add Indian rupee formatting for revenue values.
- Add interactive filters and charts.

## Phase 5 - Deployment / GitHub

- Add README documentation.
- Add requirements file.
- Add `.gitignore`.
- Remove `node_modules`, build files, and local logs from Git.
- Push clean source code and model artifacts to GitHub.

## Recommended Algorithms

### Future Demand Prediction

Main model:

- XGBoost Regressor

Baseline models:

- Linear Regression
- Random Forest Regressor

Optional time-series models:

- Prophet
- SARIMAX
- LSTM or GRU for larger sequential datasets

### Inventory Risk Prediction

Recommended models:

- Random Forest Classifier
- XGBoost Classifier
- Logistic Regression baseline

### Explainability

- SHAP for feature importance and business explainability.

## Future Improvements

- Upload new CSV files from the UI.
- Add user authentication.
- Add live database support.
- Add PDF and Excel reports.
- Add deployment on Render, Vercel, Railway, or AWS.
- Add SHAP charts inside the dashboard.
