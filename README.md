# Yes Bank Stock Price Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning techniques to predict Yes Bank's monthly closing stock price. Historical stock price data is processed and analyzed to build and compare multiple regression models.

The project focuses on time-series feature engineering, model evaluation, hyperparameter tuning, and model interpretation.

## Dataset
- Dataset: Yes Bank Historical Stock Prices
- Original records: 185
- Missing values: 0
- Duplicate rows: 0
- Model-ready records: 173

## Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Time-series feature engineering
5. Training and testing data splitting
6. Machine Learning model comparison
7. Random Forest hyperparameter tuning
8. Feature importance analysis
9. Model saving and reloading

## Model Evaluation

The tuned Random Forest model achieved the following test results:

| Metric | Result |
|---|---:|
| MAE | 26.82 |
| RMSE | 36.96 |
| R² Score | 0.9143 |

### Best Hyperparameters
- n_estimators: 400
- max_depth: 3
- max_features: 0.8
- min_samples_leaf: 2

### Validation
TimeSeriesSplit with 4 splits was used during hyperparameter tuning. The final test period was kept separate from the tuning process.

## Project Structure

```text
YES-BANK-ML-PROJECT/
├── data/
│   └── data_YesBank_StockPrices.csv
├── notebooks/
│   └── Yes_Bank_ML_Project.ipynb
├── models/
│   └── yes_bank_close_price_model.joblib
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook inside the notebooks folder.
4. Ensure the dataset path is correctly configured.
5. Run all notebook cells.

## Saved Model

The trained Random Forest model is saved as:

`yes_bank_close_price_model.joblib`

The saved artifact contains the fitted model and the ordered feature-column list.

## Disclaimer

This project is developed for educational and machine learning practice purposes. Stock price predictions are estimates and should not be considered financial advice.

## Author

Machine Learning Project – Yes Bank Stock Price Prediction
