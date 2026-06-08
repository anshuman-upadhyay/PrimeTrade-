# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using:

1. Bitcoin Fear & Greed Index Dataset
2. Hyperliquid Historical Trader Dataset

The objective is to uncover patterns between market sentiment and trading outcomes and derive actionable insights for improving trading strategies.

---

## Dataset Sources

### Fear & Greed Index
Contains:
- Date
- Classification
    - Fear
    - Extreme Fear
    - Greed
    - Extreme Greed
    - Neutral

### Hyperliquid Historical Trader Data
Contains:
- account
- symbol
- side
- size
- leverage
- execution price
- closedPnL
- time
- startPosition

---

## Project Structure

```text
.
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── reports/
│   └── final_report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore