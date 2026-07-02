# Trader Behavior Analysis using Bitcoin Fear & Greed Index

## 📌 Project Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical trading data from Hyperliquid. The objective is to identify behavioral patterns, profitability trends, and trading activity under different market sentiment conditions.

---

## 🎯 Objective

- Analyze the impact of Bitcoin market sentiment on trader behavior.
- Compare trader performance during Fear, Greed, and Neutral market conditions.
- Generate actionable insights that can support data-driven trading strategies.

---

## 📂 Datasets Used

### 1. Bitcoin Fear & Greed Index
- Date
- Sentiment Classification
- Fear & Greed Score

### 2. Hyperliquid Historical Trader Data
- Account
- Coin
- Execution Price
- Trade Size
- Side (Buy/Sell)
- Closed PnL
- Fees
- Timestamp
- Trade Direction

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Project Workflow

1. Load both datasets.
2. Clean and preprocess the data.
3. Convert timestamps into dates.
4. Merge datasets using the trading date.
5. Perform Exploratory Data Analysis (EDA).
6. Generate visualizations.
7. Extract business insights and recommendations.

---

## 📈 Key Analysis Performed

- Profitability Analysis (Closed PnL)
- Trade Volume Analysis
- Buy vs Sell Comparison
- Fear vs Greed Performance Comparison
- Market Sentiment Analysis

---

## 📌 Key Findings

- Trading activity increases during Greed market conditions.
- Traders execute more Buy and Sell orders during Greed phases.
- Fear periods show comparatively cautious trading behavior.
- Market sentiment has a noticeable impact on profitability and trading volume.

---

## 📁 Repository Structure

```
primetrade-fear-greed-analysis/
│
├── notebook_1.ipynb
├── ds_report.pdf
├── csv_files/
│   ├── profit_summary.csv
│   ├── volume_summary.csv
│   └── final_summary.csv
│
├── outputs/
│   ├── avg_pnl_fear_vs_greed.png
│   ├── volume_fear_vs_greed.png
│   └── buy_sell_fear_vs_greed.png
│
└── README.md
```

---

## 🚀 How to Run

1. Clone this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Place the datasets in the project folder.
4. Open `notebook_1.ipynb`.
5. Run all cells.

---

## 📄 Report

The complete analysis and insights are available in **ds_report.pdf**.

---

## 👤 Author

**Ajay Dnyaneshwar Zodge**

GitHub: https://github.com/ajayzodge2906-hash

LinkedIn: https://www.linkedin.com/in/ajay-zodge