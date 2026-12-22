# Machine Learning Projects

A small portfolio of supervised machine-learning projects built with Python, pandas, visualization libraries, and scikit-learn. Each project includes an exploratory analysis, data preparation, model training, and evaluation, with the full reasoning written out in the notebook.

## Projects

| # | Project | Algorithm | Task | Main result |
|---|---|---|---|---:|
| 01 | [Used Car Price Prediction](01-Used-Car-Price-Prediction/used_car_price_prediction_linear_regression.ipynb) | Linear Regression | Regression | **R²: 0.6984** |
| 02 | [Airline Passenger Satisfaction](02-Airline-Passenger-Satisfaction/airline_passenger_satisfaction_logistic_regression.ipynb) | Logistic Regression | Binary classification | **Accuracy: 83.12%** |

## Project details

### 01 — Used Car Price Prediction
Predicts the selling price of a used car using features such as manufacturing year, kilometres driven, fuel type, transmission, mileage, engine capacity, maximum power, seats, and brand.

**Evaluation:** R² = 0.6984, MAE = 133,415.52, MSE = 66,147,620,737.26, RMSE = 257,191.80.
For reference, always predicting the average training price gives MAE = 275,313.48 and R² ≈ 0.00, so the model halves the typical error.
R² is a regression metric, not classification accuracy.

### 02 — Airline Passenger Satisfaction
Classifies passengers as `satisfied` or `neutral or dissatisfied` using passenger details, travel information, service ratings, and flight-related features.

**Evaluation:** Accuracy = 83.12%, ROC-AUC = 0.9092, against a 54.27% majority-class baseline. Per-class precision, recall, and F1-score, the confusion matrix, and the ROC curve are all in the notebook.

## How the models are built

Both notebooks use a scikit-learn `Pipeline` with a `ColumnTransformer`:

- the train/test split happens **before** any preprocessing, so nothing is learned from the test rows;
- missing values are filled with statistics from the training rows only (median for numeric columns, most frequent value for categorical ones);
- categorical columns are one-hot encoded with `handle_unknown="ignore"`;
- numeric columns are standardized with a scaler fitted on the training rows;
- the random seed is fixed at 42, so a rerun reproduces the same numbers.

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
│   ├── DATASET.md
│   └── used_car_price_prediction_linear_regression.ipynb
├── 02-Airline-Passenger-Satisfaction/
│   ├── DATASET.md
│   └── airline_passenger_satisfaction_logistic_regression.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting started

1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download or obtain the datasets separately (they are not redistributed in this repository); each folder's `DATASET.md` says which file is needed.
4. Put each CSV in the same folder as its corresponding notebook, using the exact filename referenced at the top of that notebook.
5. Open the notebook in Jupyter and run the cells from top to bottom.

## Notes on reproducibility

Every metric quoted above comes from the executed notebook in this repository: the notebooks are committed with their outputs, so the charts and result tables render on GitHub without running anything.

The used-car notebook previously filled missing values before splitting the data, which leaked test-set information into training. That is fixed: preprocessing now lives inside the pipeline and is fitted on the training rows only. The effect on this dataset was small, because only about 3% of the rows have missing measurements, and the metrics above are the corrected ones.

Datasets are not committed; `.gitignore` excludes `*.csv` so a local copy can never be pushed by accident.

## Author

Ziad Yasser
