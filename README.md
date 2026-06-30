# Google Stock Price Prediction using Deep Learning

A deep learning-based time series forecasting project that predicts next-day Google (GOOGL) stock prices using Long Short-Term Memory (LSTM) networks. The project combines historical market data with technical indicators to learn temporal market behavior and generate reliable short-term price forecasts.

---

## Project Overview

Financial markets exhibit complex temporal dependencies and nonlinear patterns that traditional statistical models often fail to capture. This project develops an LSTM-based forecasting pipeline capable of learning these sequential patterns from historical stock data.

The model is trained on over **2,500 daily trading sessions** of Google stock prices and utilizes multiple technical indicators to improve predictive performance. Forecast quality is evaluated using regression and directional metrics to assess both numerical accuracy and trend prediction capability.

---

## Dataset

- **Source:** Yahoo Finance (`yfinance`)
- **Stock:** Google (GOOGL)
- **Period:** 2010 – 2024
- **Frequency:** Daily
- **Observations:** 2,500+ trading sessions

Features include:

- Open
- High
- Low
- Close
- Adjusted Close
- Trading Volume

---

## Feature Engineering

To enhance the model's ability to capture market trends, several technical indicators were engineered, including:

- Simple Moving Average (SMA-10)
- Simple Moving Average (SMA-20)
- Daily Returns
- Log Returns
- Rolling Volatility
- Percentage Price Change
- Lagged Closing Prices

The dataset was normalized prior to training using Min-Max Scaling to improve convergence during optimization.

---

## Model Architecture

The forecasting model was developed using TensorFlow/Keras and consists of:

- Two-layer LSTM Network
- Dense Output Layer
- Dropout Regularization
- Adam Optimizer
- Mean Squared Error (MSE) Loss Function

The network contains approximately **93,000 trainable parameters**, enabling it to capture complex temporal relationships in financial time-series data.

---

## Model Evaluation

Performance was evaluated using multiple regression metrics:

| Metric | Value |
|---------|--------|
| R² Score | **0.91** |
| Directional Accuracy | **70%** |
| RMSE | Evaluated |
| MAE | Evaluated |
| MAPE | Evaluated |

The model demonstrated strong predictive capability while correctly identifying the direction of price movement in approximately **70%** of unseen test observations.

---

## Visualizations

The project includes multiple exploratory and model evaluation visualizations, including:

- Historical Stock Price Trends
- Correlation Heatmap
- Technical Indicator Analysis
- Actual vs Predicted Prices
- Training & Validation Loss Curves
- Reconstructed Candlestick Charts

These visualizations were used to validate model behavior and assess forecasting reliability.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- yfinance

---

## Project Workflow

1. Download historical Google stock data from Yahoo Finance.
2. Perform exploratory data analysis (EDA).
3. Engineer technical indicators and lag-based features.
4. Normalize data using Min-Max Scaling.
5. Generate sequential input windows for LSTM training.
6. Train and validate the LSTM model.
7. Evaluate forecasting performance using multiple regression metrics.
8. Visualize predicted vs actual stock prices and market trends.

---

## Repository Structure

```
google-stock-price-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_lstm_training.ipynb
│
├── models/
│   └── lstm_model.keras
│
├── reports/
│   └── figures/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Future Improvements

Potential enhancements include:

- Compare LSTM with XGBoost and Transformer-based architectures
- Hyperparameter optimization
- Multi-stock forecasting
- Attention-based sequence models
- Deployment using FastAPI or Streamlit
- Real-time market inference

---

## Author

**Dhruv Gupta**  
Indian Institute of Technology Kharagpur

---
