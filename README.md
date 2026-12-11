# retail-demand-forecasting-ml
Machine Learning-based Retail Demand Forecasting using Python, Linear Regression, Random Forest and XGBoost. Includes model evaluation, feature importance analysis and business demand prediction.
# AI-Based Retail Demand Forecasting 📊

### Machine Learning | Python | Supply Chain Analytics

An end-to-end machine learning project to predict retail product demand using pricing, advertising expenditure, promotional activities, and seasonal factors.

## 🎯 Project Objective

Develop and compare machine learning regression models to forecast retail demand and demonstrate how predictive analytics can support inventory planning and supply chain decision-making.

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

## 📁 Dataset

Synthetic dataset containing 1,000 observations.

| Feature | Description |
|---|---|
| Price | Product selling price |
| Advertising | Advertising expenditure |
| Promotion | Promotional activity (0/1) |
| Season | Season indicator (1–4) |
| Demand | Target variable (units) |

## ⚙️ Methodology

1. Synthetic dataset generation
2. Data inspection and preprocessing
3. Train-test split (80:20)
4. Regression model development
5. Model performance evaluation
6. Permutation feature importance
7. Business scenario prediction

## 🤖 Models Implemented

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

## 📈 Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 20.53 | 26.26 | 0.9558 |
| Random Forest | 27.74 | 35.34 | 0.9200 |
| XGBoost | 24.28 | 31.02 | 0.9384 |

**Best Model: Linear Regression**

R² Score: 95.58%

### Model Comparison Graph

![Model Performance Comparison](model_comparison.png)


### Feature Importance Analysis

This visualization compares the impact of Price, Advertising, Promotion, and Season on demand prediction across three machine learning models.

![Feature Importance Comparison](feature_importance.png)


## 🔍 Feature Importance

Permutation importance analysis identified:

1. Price
2. Advertising
3. Season
4. Promotion

Price was the most influential predictive feature in this experiment.

## 💼 Business Application

Example business scenario:

| Parameter | Value |
|---|---:|
| Product Price | ₹120 |
| Advertising Budget | ₹7,500 |
| Promotion | Active |
| Season | 3 |
| Predicted Demand | 670.75 units |

The model demonstrates how demand predictions can support retail planning, inventory replenishment, and procurement decisions.

## 📚 Key Learnings

- End-to-end supervised machine learning workflow
- Regression algorithms and model comparison
- MAE, RMSE and R² interpretation
- Feature importance analysis
- Business-oriented model interpretation
- Application of ML in retail and supply chain analytics

## 🚀 Future Improvements

- Real-world retail dataset integration
- Time-series demand forecasting
- Feature engineering and hyperparameter tuning
- Inventory optimization integration
- Interactive forecasting dashboard

## ⚠️ Disclaimer

This project uses synthetic data generated for educational and experimental purposes. Model performance does not represent validated real-world retail forecasting accuracy.

## 👨‍💻 Author

**Aman Kumar**

Interested in Artificial Intelligence, Machine Learning, Operations Research, Demand Forecasting and Supply Chain Optimization.
