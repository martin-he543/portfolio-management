# Portfolio Management Project

This repository contains code, data, and analysis for a comprehensive portfolio management and stock screening project, including coursework for FR2209 and extended research on multi-factor stock selection.

## Project Overview

- **Coursework Analysis**: Implements mean-variance portfolio theory, risk/return analysis, and performance metrics for a selected set of stocks.
- **Options-Adjusted Portfolio Model**: Extends the coursework with option-implied risk metrics (ATM IV, Greeks) for dynamic portfolio weighting.
- **Stock Screening**: Conducts multi-factor screening of 999 global stocks using size, fundamentals, sentiment, momentum, and risk metrics.
- **Data Collection**: Includes robust scripts and notebooks for collecting, cleaning, and correcting stock data and tickers.

## Main Components

- **coursework.ipynb**: FR2209 coursework notebook. Downloads price data, computes monthly returns, Sharpe ratios, and provides commentary on portfolio performance.
- **options_model.ipynb**: Extends the coursework with options data and implied volatility for advanced risk analysis.
- **archive/stock_screening_analysis.ipynb**: Multi-factor screening and ranking of 999 stocks, including composite scoring and sector/sentiment breakdowns.
- **jonah/Stock_Data_Collection_Complete.ipynb**: Collects comprehensive stock data using validated and corrected tickers, with detailed metric definitions and data quality checks.
- **jonah/master_ticker_corrections.py**: Python module for mapping and correcting ticker symbols across data sources.
- **tickers/**: Contains CSVs for tickers, corrections, and screening results.
- **assessment.csv**: Example assessment data for coursework.

## Data Files

- `final_tickers.csv`, `final_tickers_ISIN.csv`: Master lists of tickers and ISINs for analysis.
- `stock_screening_results.csv`, `stock_screening_top100.csv`: Output from screening and ranking processes.
- `jonah/stock_data_complete_*.csv`: Full datasets collected for all stocks.

## How to Use

1. **Set up Python environment**: Install required packages (see notebooks for `yfinance`, `pandas`, `polars`, `matplotlib`, etc.).
2. **Run Notebooks**: Open and execute the Jupyter notebooks in order of interest:
   - Start with `coursework.ipynb` for basic portfolio analysis.
   - Use `options_model.ipynb` for options-based risk analysis.
   - Explore `archive/stock_screening_analysis.ipynb` and `jonah/Stock_Data_Collection_Complete.ipynb` for large-scale stock screening and data collection.
3. **Data Correction**: Use `jonah/master_ticker_corrections.py` to ensure ticker consistency across sources.

## Folder Structure

- `/archive`: Historical and supporting notebooks and data.
- `/jonah`: Data collection, ticker correction scripts, and full datasets.
- `/tickers`: All ticker lists, corrections, and screening outputs.
- `/instructions`: Coursework instructions and supporting files.

## Requirements

- Python 3.8+
- Jupyter Notebook
- pandas, numpy, polars, yfinance, matplotlib, seaborn (see notebook cells for pip install commands)

## License

This project is for educational and research purposes.
