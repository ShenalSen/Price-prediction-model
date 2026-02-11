# Algorithmic Trading Prediction with LSTM

## 📌 Project Overview

This project explores the application of Artificial Intelligence in the financial sector, specifically focusing on **Time-Series Forecasting**. The application predicts the closing price of Apple Inc. (AAPL) stocks using a **Long Short-Term Memory (LSTM)** deep learning model.

The goal is to demonstrate how deep learning can identify non-linear patterns in historical financial data to forecast future market movements.

---

## 🚀 Key Features

* **Real-time Data Acquisition:** Uses the `yfinance` API to fetch up-to-date historical stock data.
* **Deep Learning Architecture:** Implements a stacked LSTM network with Dropout layers to prevent overfitting.
* **Data Pipeline:** Includes automated data preprocessing, MinMax scaling, and sliding window sequence generation.
* **Performance Evaluation:** Quantifies accuracy using Root Mean Squared Error (RMSE) and Mean Absolute Error (MAE).
* **Visual Analysis:** Generates interactive plots comparing actual historical prices against model predictions.

---

## 🧠 AI Techniques Compared

Before selecting the LSTM model, three primary techniques were evaluated:

1. **Linear Regression:** Efficient but limited by its inability to capture non-linear market complexities.
2. **Multi-Layer Perceptron (MLP):** Capable of learning non-linear patterns but lacks "memory" for sequential data.
3. **LSTM (Selected):** Specifically designed for sequence prediction, allowing the model to "remember" past trends which is crucial for financial time-series.

---

## 🛠️ Installation & Setup

### Prerequisites

Ensure you have Python 3.10 or higher installed. It is recommended to use a virtual environment or a Jupyter/Kaggle notebook environment.

### 1. Clone the repository

```bash
git clone https://github.com/your-username/trading-prediction-ai.git
cd trading-prediction-ai

```

### 2. Install Dependencies

```bash
pip install yfinance tensorflow matplotlib scikit-learn pandas numpy

```

---

## 📊 Methodology & Workflow

The application follows a structured pipeline as illustrated below:

1. **Data Acquisition:** Downloading 5 years of daily AAPL stock data.
2. **Preprocessing:** Filtering for 'Close' prices and applying **MinMaxScaler** (range 0 to 1).
3. **Sequence Creation:** Transforming data into 60-day windows to predict the 61st day.
4. **Model Training:** A 2-layer LSTM model with 50 units each, trained using the Adam optimizer.
5. **Evaluation:** Reverting scaled predictions to original USD values for error calculation.

---

## ⚖️ Ethics and Sustainability

This project acknowledges the broader impact of AI in finance:

* **EDI (Equality, Diversity, and Inclusion):** Discussion on how algorithmic bias and high-frequency trading hardware costs can create barriers to entry for retail investors.
* **Sustainability:** Implementation of "Green AI" strategies, such as using daily data instead of high-frequency tick data to reduce computational energy consumption and carbon footprints.

---

## 📈 Evaluation Results

The model is evaluated based on:

* **RMSE:** Measures the standard deviation of prediction errors.
* **MAE:** Measures the average magnitude of the errors.
* **Visual Inspection:** Checking for "Lag" and "Trend Capture" in the final price plots.
