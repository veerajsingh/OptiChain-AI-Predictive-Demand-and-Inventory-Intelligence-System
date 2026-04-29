# OptiChain AI - Supply Chain Demand Forecasting Dashboard

OptiChain AI is a final-year project for supply chain analytics, demand forecasting, and inventory risk monitoring. It combines a Flask machine learning backend with a React business dashboard inspired by professional BI tools.

## Project Objective

The project helps businesses understand product demand, revenue movement, promotion performance, inventory risk, and category-wise performance using historical supply chain data and a trained machine learning model.

## Core Features

- Future demand prediction using a trained XGBoost model
- Inventory overstock and stockout risk analysis
- Region-wise and category-wise demand forecasting
- Promotion and discount impact analysis
- Competitor price impact visualization
- Revenue and sales KPI dashboard in Indian currency
- Product search with forecast, risk level, sales, and revenue
- Smart business recommendations for inventory optimization
- Dark professional dashboard UI with charts and tables

## Final Input Features

- Date
- Product ID
- Region
- Store Type
- Product Category
- Price
- Discount Percentage
- Promotion Applied
- Holiday Season
- Weather Impact
- Competitor Price Index
- Economic Index
- Sales Units
- Sales Revenue
- Month
- Quarter
- Weekend Indicator
- Festive Season Indicator
- Revenue Per Unit
- Discount Bucket
- Price Difference from Competitor
- Lag Demand Features
- Rolling Average Demand
- Inventory Risk Category
- Demand Trend Category

## Final Outcomes

- Future Demand Prediction
- Inventory Overstock Risk
- Inventory Stockout Risk
- Region-wise Demand Forecast
- Product Category Performance
- Promotion Effectiveness
- Discount Impact Analysis
- Seasonal Demand Analysis
- Competitor Price Impact
- Revenue Forecasting
- Top Selling Products
- Slow Moving Products
- Store Type Performance
- Demand Trend Dashboard
- Inventory Optimization Suggestions

## Tech Stack

### Frontend

- React
- React Router
- Axios
- Recharts
- CSS

### Backend

- Python
- Flask
- Flask-CORS
- Pandas
- Joblib
- XGBoost
- Scikit-learn

### ML / Notebook Environment

- Google Colab
- Pandas and NumPy for preprocessing
- Scikit-learn for feature processing and metrics
- XGBoost for demand prediction
- Optional SHAP for explainability

## Recommended ML Algorithms

### Demand Forecasting

Use `XGBoostRegressor` as the main model because the dataset contains tabular business features such as price, discount, promotion, region, category, lag values, and rolling averages.

Recommended comparison models:

- Linear Regression as a baseline
- Random Forest Regressor
- XGBoost Regressor
- Prophet or SARIMAX for pure time-series forecasting
- LSTM or GRU only if the dataset becomes larger and more time-sequence focused

### Inventory Risk Prediction

Use a classification model to classify products into:

- Overstock Risk
- Stockout Risk
- Balanced

Recommended models:

- Random Forest Classifier
- XGBoost Classifier
- Logistic Regression as a baseline

### Explainability

Use SHAP values to explain how price, discount, promotion, festive season, competitor price, and region affect demand.

## Project Structure

```text
SupplyChainProject/
  backend/
    app.py
    processed_supply_chain_data.csv
    feature_columns.pkl
    scaler.pkl
    xgboost_supply_chain_model.pkl
  optichain-ui/
    public/
    src/
      components/
      pages/
      utils/
    package.json
    package-lock.json
  .env.example
  .gitignore
  README.md
  requirements.txt
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd SupplyChainProject
```

### 2. Backend Setup

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r ..\requirements.txt
python app.py
```

Backend runs at:

```text
http://127.0.0.1:5000
```

### 3. Frontend Setup

Open a second terminal:

```bash
cd optichain-ui
npm install
npm start
```

Frontend runs at:

```text
http://127.0.0.1:3000
```

If `localhost` is slow on Windows, use `127.0.0.1`.

## API Endpoints

### Health Check

```http
GET /
```

Returns a simple backend running message.

### Dataset

```http
GET /data
```

Returns processed supply chain records.

### Prediction

```http
POST /predict
```

Returns future demand prediction from the trained model.

Example request:

```json
{
  "product_id": 51,
  "price": 126.93,
  "discount_percentage": 0,
  "promotion_applied": 0,
  "holiday_season": 0,
  "competitor_price_index": 0.98,
  "economic_index": 1.31,
  "sales_units": 99
}
```

Example response:

```json
{
  "prediction": 95.0
}
```

## Dashboard Pages

- Home Page: KPIs, revenue, demand, inventory risk, category, region, and trends
- Demand Forecast Page: product-wise and monthly demand forecast with filters
- Inventory Risk Page: overstock alerts, stockout alerts, risk score meters
- Analytics Page: region, category, store type, promotion, discount, and competitor impact
- Smart Insights Page: automatic business recommendations
- Product Search Page: product-level sales, forecast, revenue, and risk

## Google Colab Workflow

1. Upload raw supply chain dataset.
2. Clean missing values and encode categorical features.
3. Create date features such as month, quarter, weekend, and festive indicator.
4. Create lag demand features such as `Lag_1`, `Lag_7`, and `Lag_30`.
5. Create rolling averages such as `Rolling_Mean_7` and `Rolling_Mean_30`.
6. Train XGBoost Regressor for future demand prediction.
7. Train a classifier for inventory risk category.
8. Save model artifacts using Joblib.
9. Download `.pkl` files into the `backend` folder.
10. Connect Flask API with React dashboard.

## Notes for GitHub

- Do not upload `node_modules`.
- Do not upload frontend `build` unless you specifically want static deployment files.
- Keep `package-lock.json` for reproducible frontend installs.
- Keep `.pkl` model files only if GitHub accepts the file size. If the model grows beyond GitHub limits, use Git LFS or cloud storage.

## Future Enhancements

- Add authentication for business users
- Add CSV upload for new product demand prediction
- Add live inventory database integration
- Add SHAP-based model explanation charts
- Add export to PDF or Excel
- Deploy backend and frontend separately
