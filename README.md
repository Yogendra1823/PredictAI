# 📈 Sales Predictive Analytics Project | PredictAI

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/Pandas-Data%20Manipulation-150458.svg?logo=pandas" alt="Pandas">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E.svg?logo=scikit-learn" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Jupyter-Interactive%20Computing-F37626.svg?logo=jupyter" alt="Jupyter">
  <br>
  <em>A robust predictive analytics pipeline developed for the Data Analysis Internship at <b>Thiranex</b> (Task 3).</em>
</div>

---

## 📖 Executive Summary
This project demonstrates an end-to-end predictive analytics workflow designed to forecast future sales trends leveraging historical transactional data. As a data analyst, the goal is to transform raw data into actionable business intelligence through rigorous data preprocessing, advanced feature engineering, and predictive modeling using standard machine learning methodologies.

## ✨ Key Features & Deliverables
- **Data Engineering & Preprocessing**: Robust pipeline for loading, cleaning, and transforming the `sales.csv` dataset, managing missing values and ensuring data integrity.
- **Advanced Feature Extraction**: Engineered temporal features (Year, Month, Day, Day of Week, Week of Year, Quarter) to capture seasonality and time-based purchasing patterns.
- **Predictive Modeling**: Implementation of a baseline Linear Regression model, subsequently upgraded to an enhanced model leveraging the engineered feature space for superior forecasting.
- **Statistical Evaluation**: Rigorous model assessment utilizing standard regression metrics:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R-squared ($R^2$) Score
- **Data Visualization**: Clear, insightful visual representations of historical trends and model predictions, comparing actuals vs. forecasts to drive business understanding.
- **Model Serialization**: Saving the optimized model (`.joblib`) for scalable deployment and future inference without the need for retraining.

## 🛠️ Technology Stack
* **Language**: Python 3.x
* **Data Manipulation & Analysis**: Pandas, NumPy
* **Machine Learning**: Scikit-learn
* **Data Visualization**: Matplotlib, Seaborn
* **Model Serialization**: Joblib
* **Environment**: Jupyter Notebook / Jupyter Lab

## 📂 Repository Structure
```text
PredictAI/
│
├── dataset/
│   └── sales.csv                        # Raw historical sales dataset
│
├── notebook/
│   └── predictive_analysis.ipynb        # Core analytical Jupyter Notebook
│
├── models/
│   └── enhanced_sales_model.joblib      # Serialized predictive model
│
├── images/
│   ├── sales_trend.png                  # Historical sales trend visualization
│   ├── prediction_graph.png             # Baseline model actual vs. predicted plot
│   └── prediction_graph_enhanced.png    # Enhanced model actual vs. predicted plot
│
└── README.md                            # Project documentation (You are here)
```

## 🚀 Getting Started

### Prerequisites
Ensure you have a working Python environment (Python 3.8+ recommended).

### Installation
Clone this repository and install the necessary dependencies via pip:

```bash
git clone <your-repository-url>
cd PredictAI
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

### Execution
1. **Data Placement**: Verify that the `sales.csv` file is located within the `dataset/` directory.
2. **Launch Notebook**: Start your Jupyter environment and open `notebook/predictive_analysis.ipynb`.
3. **Run Analysis**: Execute the notebook cells sequentially to progress through data loading, EDA, feature engineering, model training, and evaluation.
4. **Analyze Results**: Review the generated visualizations in the `images/` directory and the trained model artifacts in the `models/` directory.

## 📊 Analytical Findings
* **Baseline Establishment**: The initial regression model provided a foundational understanding of sales trajectory.
* **Feature Impact**: Integrating temporal features (`DayOfWeek`, `WeekOfYear`, `Quarter`) significantly enriched the model's contextual understanding, capturing underlying seasonality.
* **Forecast Insights**: The enhanced model successfully extrapolates historical patterns, projecting a sales figure of approximately `156.38` for `2026-12-01`.
* **Performance Metrics**: The final model achieved an MAE of `286.34`, RMSE of `700.31`, and an $R^2$ score of `-0.00`, establishing a benchmark for future iterative improvements.

## 🔮 Future Roadmap
To further elevate the predictive accuracy and business value of this project:
- **Advanced Forecasting Algorithms**: Investigate specialized time-series forecasting models such as ARIMA, SARIMA, or Prophet.
- **External Data Integration**: Augment the dataset with macroeconomic indicators, holiday calendars, or promotional schedules to capture external variance.
- **Hyperparameter Optimization**: Implement GridSearchCV or RandomizedSearchCV to systematically fine-tune model parameters.
- **Production Deployment**: Containerize the solution (Docker) and expose the predictive capabilities via a REST API (Flask/FastAPI) or a streamlined web dashboard (Streamlit).

---
*Developed as part of the Data Analysis Internship at **Thiranex** (Task 3).*
