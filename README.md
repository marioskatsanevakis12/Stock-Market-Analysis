# 📈 Financial Data Extraction & Dashboard: Tesla & GameStop

A comprehensive Python and Jupyter Notebook project focusing on extracting, cleaning, and visualizing stock and financial performance metrics (historical stock prices and quarterly/annual revenue) for **Tesla (TSLA)** and **GameStop (GME)**.

---

## 📌 Project Overview
Evaluating historical stock data alongside revenue trajectories provides deep insights into company performance, market sentiment, and volatility. This project demonstrates:
- **API Extraction:** Leveraging the `yfinance` library to fetch full historical trading data, stock splits, and dividends.
- **Web Scraping:** Utilizing `requests` and `BeautifulSoup` to parse quarterly and annual revenue data directly from web archives/financial tables.
- **Data Cleansing:** Stripping special characters (currency symbols, commas) using regular expressions and converting figures into clean numeric values.
- **Interactive Visualization:** Building custom financial subplots (`make_graph`) that display stock price trends vs. revenue growth on a synchronized timeline.

---

## 🛠️ Technologies & Libraries
- **Language:** Python 3
- **Data Gathering:** `yfinance`, `requests`, `BeautifulSoup (bs4)`
- **Data Processing:** `pandas`, `numpy`
- **Visualization:** `matplotlib`

---

## 📂 Project Structure
```text
├── Stock_Analysis.ipynb    # Jupyter Notebook with data scraping, cleaning & graphs
├── requirements.txt         # Required Python packages
└── README.md                # Project overview and documentation
