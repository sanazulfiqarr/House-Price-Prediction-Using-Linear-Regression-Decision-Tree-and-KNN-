# House-Price-Prediction-Using-Linear-Regression-Decision-Tree-and-KNN-
Project Description
# House Price Prediction using Linear Regression, Decision Tree & KNN

This project presents a **House Price Prediction System** developed using Data Science, Machine Learning, and Power BI. It predicts real‑estate prices based on features such as area, number of rooms, bathrooms, and location using an updated Zameen.com dataset. Three regression models – **Linear Regression**, **Decision Tree Regressor**, and **K‑Nearest Neighbors (KNN)** – are trained, evaluated, and compared. An interactive Power BI dashboard provides visual insights and city‑adjusted price estimates.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Models](#models)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Dashboard](#dashboard)
- [Conclusion](#conclusion)
- [License](#license)

## Overview
Manual house price estimation is slow and inconsistent. This project automates the process using AI and data‑driven techniques. The workflow includes:
- Data loading & cleaning (handling missing values, encoding)
- Exploratory data analysis (univariate & bivariate visualizations)
- Feature engineering & selection
- Training three regression models
- Evaluation using MAE, RMSE, R², and cross‑validation
- Building a Power BI dashboard for interactive price prediction

## Dataset
The dataset is sourced from **Zameen.com** (Kaggle CSV) and contains **168,446 records** with 20 columns, including:
- `property_type`, `price`, `location`, `city`, `province_name`
- `baths`, `bedrooms`, `area`, `Area Size`, `Area Type`
- `latitude`, `longitude`, `purpose` (for sale / rent), etc.

After cleaning (removing nulls, handling outliers), the data is split into **sale** and **rent** subsets for separate modeling.

## Models
| Model | Key Parameters | Preprocessing |
|-------|---------------|----------------|
|Linear Regression| default | Scaling (StandardScaler) |
| Decision Tree| max_depth=10, min_samples_split=10, min_samples_leaf=5 | No scaling needed |
| KNN| n_neighbors=7, weights='distance' | Scaling (StandardScaler) |

- For highly skewed `price`, a log transformation is applied.
- Cross‑validation (5‑fold) is used to evaluate model stability.
 Installation

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/house-price-prediction.git
   cd house-price-prediction
   ```

2. reate a virtual environment (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3.Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

   `requirements.txt`:
   ```
   pandas
   numpy
   scikit-learn
   matplotlib
   seaborn
   jupyter
   ```
Run the training script
```bash
python train.py --data data/zameen.csv --model all
```
Options:
- `--data` : path to CSV file
- `--model` : `linear`, `decision_tree`, `knn`, or `all`

 Or open the Jupyter notebook
```bash
jupyter notebook House_Price_Prediction.ipynb
 Example code snippet (from report)
```python
from sklearn.linear_model import LinearRegression
from sklearn.tree import DecisionTreeRegressor
from sklearn.neighbors import KNeighborsRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import mean_absolute_error, r2_score

# Assume X_train, X_test, y_train, y_test are prepared
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Linear Regression
lr = LinearRegression()
lr.fit(X_train_scaled, y_train)
y_pred_lr = lr.predict(X_test_scaled)

# Decision Tree
dt = DecisionTreeRegressor(max_depth=10, min_samples_split=10, min_samples_leaf=5)
dt.fit(X_train, y_train)
y_pred_dt = dt.predict(X_test)

# KNN
knn = KNeighborsRegressor(n_neighbors=7, weights='distance')
knn.fit(X_train_scaled, y_train)
y_pred_knn = knn.predict(X_test_scaled)
```

 Results
The models were evaluated on both **sale** and **rent** subsets. Typical performance (sale data):

| Model              | MAE (PKR) | RMSE (PKR) | R² Score |
|-------------------|-----------|------------|----------|
| Linear Regression | 5,420,000 | 8,150,000  | 0.71     |
| Decision Tree     | 4,890,000 | 7,620,000  | 0.74     |
| KNN (k=7, distance) | 5,110,000 | 7,980,000  | 0.72     |

**Best Model**: Decision Tree (lowest MAE and highest R²)

Cross‑validation confirmed the Decision Tree’s stability (MAE std ~ 0.02).

Dashboard
A **Power BI** dashboard provides:
- Interactive filters (city, purpose, bedrooms, baths, area)
- Predicted price with city adjustment factor
- Visual summaries: price by property type, bedrooms, location

 Conclusion
The House Price Prediction System successfully applies Data Science and AI to estimate property prices using real Zameen.com data. Among the three models, **Decision Tree** performed best, offering accurate and reliable predictions. The Power BI dashboard makes the system accessible for buyers, sellers, and agents.


