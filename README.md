# Portfolio Management App

**Skills:** Python (pandas, yfinance) · Streamlit · FIFO cost basis · cash ledger accounting

**Keywords:** Portfolio management · Performance tracking · Cost basis accounting · Investment reporting · Python

**[Live app](https://portfolio-management-app.streamlit.app)**

A portfolio tracker I built to see the mechanics that brokerage apps usually hide. Most of them don't show how cost basis, realized gains and cash actually move, so this one records every trade and cash entry in CSV files you can open and check.

![Dashboard](screenshots/Dashboard.png)

**What it does**
- Pulls live prices from Yahoo Finance and shows market value, cost and unrealized gain for each holding
- Records buys and sells and calculates realized gains on a first-in, first-out basis
- Keeps a cash ledger, so net worth = holdings + cash
- Saves value history over time and charts it
- Exports an account statement to CSV

![Transactions](screenshots/Transactions.png)
![Charts](screenshots/Charts.png)

**Run it:**
```bash
pip install -r requirements.txt
streamlit run app.py
```

**Notes:** data lives in `portfolio.csv`, `transactions.csv`, `cash_ledger.csv`, `cash_balance.csv` and `value_history.csv`, so it persists between sessions without a database.

## Pipeline

```mermaid
flowchart LR
    S0["Trades and<br/>cash entries"]
    S1["CSV ledgers"]
    S2["Live prices<br/>yfinance"]
    S3["FIFO cost basis<br/>and P&L"]
    S4["Streamlit pages"]
    S0 --> S1 --> S2 --> S3 --> S4
```
