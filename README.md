# Machine Learning Projects

A small portfolio of supervised machine-learning projects built with Python, pandas, visualization libraries, and scikit-learn. Each project includes an exploratory analysis, data preparation, model training, and evaluation.

## Projects

| # | Project | Algorithm | Task | Main result |
|---|---|---|---|---:|
| 01 | [Used Car Price Prediction](01-Used-Car-Price-Prediction/used_car_price_prediction_linear_regression.ipynb) | Linear Regression | Regression | **R²: 0.6984** |
| 02 | [Airline Passenger Satisfaction](02-Airline-Passenger-Satisfaction/airline_passenger_satisfaction_logistic_regression.ipynb) | Logistic Regression | Binary classification | **Accuracy: 82.94%** |

## Project details

### 01 — Used Car Price Prediction
Predicts the selling price of a used car using features such as manufacturing year, kilometres driven, fuel type, transmission, mileage, engine capacity, maximum power, seats, and brand.

**Evaluation:** R² = 0.6984, MAE = 133,415.93, RMSE = 257,191.91.  
R² is a regression metric, not classification accuracy.

### 02 — Airline Passenger Satisfaction
Classifies passengers as `satisfied` or `neutral or dissatisfied` using passenger details, travel information, service ratings, and flight-related features.

**Evaluation:** Accuracy = 82.94%; class-wise precision, recall, and F1-score are included in the notebook.

## Tech stack

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## Repository structure

```text
Machine-Learning-Projects/
├── 01-Used-Car-Price-Prediction/
│   └── used_car_price_prediction_linear_regression.ipynb
├── 02-Airline-Passenger-Satisfaction/
│   └── airline_passenger_satisfaction_logistic_regression.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting started

1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download or obtain the datasets separately (they are not redistributed in this repository).
4. Put each CSV in the same folder as its corresponding notebook, using the exact filename referenced at the top of that notebook.
5. Open the notebook in Jupyter and run the cells from top to bottom.

## Notes on reproducibility

The metrics shown here are the results recorded in the supplied notebooks. The used-car notebook currently performs missing-value imputation before splitting the data; this can introduce information leakage. A next improvement is to move preprocessing into a scikit-learn pipeline and recompute the metrics.

## Author

Ziad Yasser
