# Hungarian Used Car Market Pipeline (`hun-used-car-pipeline`)

End-to-end Python data pipeline for scraping, cleaning, analyzing, and visualizing Hungarian used car listings from **Használtautó.hu** (focused on Renault Twingo listings).

## Project Structure

- `scraper.py` — Connects to a local Chrome instance via Playwright (CDP on port `9222`), sets the result count to 100, extracts listing title, price, technical details, and URL, and saves raw records to `raw_cars_data.csv`.
- `data_cleaner.py` — Cleans raw pricing data, normalizes listing URLs, extracts numeric features (`Year`, `Engine_cm3`, `Power_LE`, `Mileage_km`) and `Fuel` using regular expressions, and exports `cleaned_cars_data.csv`.
- `eda_twingo.ipynb` — Exploratory Data Analysis (Jupyter Notebook) using Matplotlib and Seaborn to visualize price vs. year and mileage vs. price (including a regression trendline for Mk1 1.2 / 1149 cm³ models).
- `dashboard.py` — Interactive Streamlit + Plotly web dashboard with sidebar filters (production year range and engine displacement), hover details, and an optional raw data table view.

## Tech Stack

- **Python**
- **Playwright** (web scraping)
- **Pandas** (ETL & data cleaning)
- **Matplotlib & Seaborn** (exploratory data analysis)
- **Streamlit & Plotly** (interactive dashboard)

## How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
2. **Collect raw data (requires Chrome running with remote debugging enabled on port 9222):**
   ```bash
   python scraper.py
3. **Clean and transform the data:**
   ```bash
   python data_cleaner.py
4. **Launch the interactive dashboard:**
   ```bash
   streamlit run dashboard.py

Note

Generated CSV datasets (raw_cars_data.csv, cleaned_cars_data.csv) and the local browser profile are excluded via .gitignore.
