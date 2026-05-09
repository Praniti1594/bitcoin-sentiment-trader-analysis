# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using Hyperliquid historical trading data combined with the Bitcoin Fear & Greed Index.

The goal is to uncover how market psychology influences:
- trader profitability,
- trading behavior,
- risk appetite,
- trade sizing,
- and long/short performance.

---

## Datasets Used

### 1. Hyperliquid Historical Trader Data
The dataset includes:
- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side
- Closed PnL
- Fees
- Timestamps

### 2. Bitcoin Fear & Greed Index
The dataset includes:
- sentiment classification
- sentiment score
- daily timestamps

---

## Project Workflow

### 1. Data Cleaning & Preprocessing
- timestamp conversion
- missing value checks
- dataset formatting

### 2. Feature Engineering
Created custom features such as:
- profitability flags
- large trade indicators
- absolute PnL metrics

### 3. Dataset Merging
Merged trader data with daily market sentiment classification.

### 4. Exploratory Data Analysis
Performed:
- profitability analysis
- win-rate analysis
- trading volume analysis
- long vs short performance analysis
- top trader analysis
- risk behavior analysis

### 5. Correlation Analysis
Generated correlation heatmaps to identify relationships between trading variables.

### 6. Machine Learning Model
Implemented a Random Forest Classifier to predict trade profitability using:
- execution price,
- trade size,
- fees,
- and sentiment indicators.

---

## Key Insights

- Market sentiment strongly affects trader behavior.
- Extreme Greed periods are associated with larger trade sizes and increased market participation.
- Trader profitability changes significantly across sentiment conditions.
- Risk exposure increases during emotionally driven market phases.
- Trade profitability can be partially predicted using trading and sentiment features.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```text
bitcoin-sentiment-trader-analysis/
│
├── notebooks/
│   └── analysis.ipynb
│
├── reports/
│   └── analysis.html
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/Praniti1594/bitcoin-sentiment-trader-analysis.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

4. Run:

```text
notebooks/analysis.ipynb
```

---

## Conclusion

This project demonstrates how sentiment-driven market conditions impact cryptocurrency trader performance and risk behavior. The analysis highlights the importance of disciplined trading strategies and sentiment-aware decision making in volatile crypto markets.