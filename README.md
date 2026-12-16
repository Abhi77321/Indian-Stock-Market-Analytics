# 📈 Indian Stock Market Analytics — Nifty 50 Power BI Dashboard

An interactive, multi-page **Power BI** dashboard that explores more than two decades of **Nifty 50** daily trading data (2000 – 2021). It lets you move from a market-wide view, to sector comparisons, to risk analysis, down to a single stock — all driven by year, industry and symbol filters.

> **Tagline:** *Track – Analyze – Plan*

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Dashboard Preview](#-dashboard-preview)
- [Key Features](#-key-features)
- [Dataset](#-dataset)
- [Data Model](#-data-model)
- [Data Preparation (Power Query)](#-data-preparation-power-query)
- [DAX Measures](#-dax-measures)
- [Methodology Notes](#-methodology-notes)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [How to Open This Project](#-how-to-open-this-project)
- [Known Limitations](#-known-limitations)
- [Possible Enhancements](#-possible-enhancements)
- [Disclaimer](#-disclaimer)

---

## 🎯 Project Overview

The goal of this project is to turn raw end-of-day price data for the Nifty 50 constituents into an easy-to-navigate analytical tool that answers questions such as:

- How many stocks advanced vs. declined, and how did the market behave month by month?
- Which industries delivered the best (and worst) returns in a given year?
- Which stocks are the most volatile, and how does risk relate to return?
- How deep were the drawdowns, and how has volatility trended over time?
- How has an individual stock performed relative to its 20-day and 50-day moving averages and its 52-week range?

The report contains **5 visible pages** (Home + 4 analysis pages) and **3 hidden pages** (a stock-detail page and two helper pages), connected through a custom sidebar navigation and bookmarks.

---

## 🖼 Dashboard Preview

### 🏠 Home
Landing page with navigation cards that take you to each analysis page.

![Home](Screenshots/HOME.jpg)

### 🌐 Market Overview
Market breadth, industry returns and top gainers/losers for a selected industry and year.

![Market Overview](Screenshots/MARKET_OVERVIEW.jpg)

### 📊 Stock Performance
Deep dive into a single stock — price trend, moving averages, volume, 52-week range and daily return statistics (example shown: **GAIL (India) Ltd., 2014**).

![Stock Performance](Screenshots/STOCK_PERFORMANCE.jpg)

### 🥧 Sector Analysis
Industry-level return vs. risk, top performing stocks, a stock comparison table and a monthly return heatmap (example shown: **2004**).

![Sector Analysis](Screenshots/SECTOR_ANALYSIS.jpg)

### ⚠️ Risk & Volatility
Market volatility tracking, riskiest stocks, risk categories, return-vs-volatility and drawdown analysis (example shown: **2003**).

![Risk and Volatility](Screenshots/RISK_AND_VOLATILITY.jpg)

---

## ✨ Key Features

### Home
- Custom landing page with navigation buttons to every analysis page
- Consistent teal theme with a collapsible-style sidebar menu on all pages

### Market Overview
| Component | What it shows |
|---|---|
| **KPI cards** | Advancing stocks, declining stocks, average stock return, total volume, total turnover (₹) |
| **Monthly Breadth** | Stacked column chart of gainers vs. losers for every month of the selected year |
| **Industry Avg Return** | Ranked bar chart of average return by industry (positive in teal, negative in red) |
| **Top 5 Gainers / Top 5 Losers** | Tables of company names with selected-period return |
| **Slicers** | Industry and Time Period (year) |

### Stock Performance
| Component | What it shows |
|---|---|
| **Stock header** | Dynamic company name and logo for the selected symbol |
| **KPI cards** | Latest close, price change (₹), period return %, average trading volume, highest price |
| **Price Trend Chart** | Average close with **20-day** and **50-day** moving averages |
| **Total Volume** | Monthly traded volume |
| **52W Range Gauge** | Latest close positioned between the 52-week low and high |
| **Avg Daily Return** | Monthly average daily return (green/red columns) |
| **Risk/return stats** | Worst daily return, best daily return, delivery %, distance from 52-week high |
| **Slicers** | Symbol and Time Period |

### Sector Analysis
| Component | What it shows |
|---|---|
| **Industry Return vs Risk** | Bubble/scatter chart — x: period volatility, y: average period return, one bubble per industry |
| **Top Stocks by Period Return** | Top 10 stocks ranked by return |
| **Stock Comparison** | Table with symbol, industry, period return, return rank, turnover (₹ Bn), delivery %, volatility |
| **Monthly Return Heatmap** | Symbol × month matrix with red/green conditional formatting |
| **Industry icon slicer** | Custom *Chiclet Slicer* with an icon per industry, plus a date filter |

### Risk & Volatility
| Component | What it shows |
|---|---|
| **KPI cards** | Market volatility, 20-day peak volatility, period volatility, delivery %, market drawdown |
| **Volatility Trend** | 20-day vs. 50-day rolling volatility |
| **Top 10 Volatile Stocks** | Bar chart ranked by period volatility |
| **Risk Category Distribution** | Pie chart of stocks classed as Low / Medium / High risk |
| **Return vs Volatility** | Scatter plot of adjusted return against volatility for each stock |
| **Maximum Drawdown Analysis** | Column chart of the deepest peak-to-trough fall per stock |
| **Slicers** | Symbol (multi-select) and Time Period |

### Hidden / helper pages
- **Stock Details** — an extended single-stock view (hidden in view mode, used via drill-through/bookmarks)
- **Page 2 / Page 3** — tiny donut-chart pages for Top Gainers / Top Losers used as supporting visuals

---

## 🗃 Dataset

| Property | Value |
|---|---|
| **Coverage** | 3 Jan 2000 → 30 Apr 2021 |
| **Granularity** | One row per stock per trading day |
| **Rows (fact table)** | ~235,000 |
| **Stocks** | 49 symbols with price history (50 in the metadata) |
| **Industries** | 13 |
| **Source files** | `NIFTY50_all.csv` (prices) and `stock_metadata.csv` (company name, industry, ISIN) |

The file names and structure match the public **“NIFTY-50 Stock Market Data (2000 – 2021)”** dataset on Kaggle (National Stock Exchange of India data). Please verify and credit the original dataset/licence when you publish.

**Price table columns:** `Date`, `Symbol`, `Series`, `Prev Close`, `Open`, `High`, `Low`, `Last`, `Close`, `VWAP`, `Volume`, `Turnover`, `Trades`, `Deliverable Volume`, `%Deliverble`.

**Industries covered:** Automobile · Cement & Cement Products · Construction · Consumer Goods · Energy · Fertilisers & Pesticides · Financial Services · IT · Media & Entertainment · Metals · Pharma · Services · Telecom.

---

## 🧩 Data Model

A star schema with one fact table and two main dimensions.

```
                  ┌─────────────────────┐
                  │   dim_date_table    │
                  │ Date, YEAR, MONTH,  │
                  │ QUATER, YEAR-MONTH  │
                  └─────────▲───────────┘
                            │ M:1 (Date)
┌────────────────┐   ┌──────┴───────────┐   M:1 (Symbol)   ┌──────────────────────┐
│ Risk Category  │   │   fact_NIFTY50   │─────────────────▶│      dim_stock       │
│ (disconnected) │   │ OHLC, VWAP,      │                  │ Symbol, Company Name,│
│ Low/Med/High   │   │ Volume, Turnover │                  │ Industry, ISIN,      │
└────────────────┘   │ Trades, Delivery │                  │ Stock Logo URL       │
                     └──────────────────┘                  └───┬──────────────┬───┘
                                                  1:1 (Symbol) │              │ M:1 (Industry)
                                                  ┌────────────▼───┐  ┌───────▼───────────────┐
                                                  │stock_logo_urls │  │sector_industry_icons  │
                                                  │ Symbol, Logo   │  │ Industry, IconName,   │
                                                  └────────────────┘  │ ImageURL              │
                                                                      └───────────────────────┘
        ┌──────────────┐
        │  _Measures   │  ← dedicated table that holds all DAX measures
        └──────────────┘
```

| Table | Type | Purpose |
|---|---|---|
| `fact_NIFTY50` | Fact | Daily price, volume, turnover and delivery data |
| `dim_stock` | Dimension | Company name, industry, ISIN, logo URL |
| `dim_date_table` | Dimension (DAX calculated) | Calendar built with `CALENDAR(MIN, MAX)` + year, month, quarter, year-month |
| `sector_industry_icons` | Lookup | Icon image per industry for the Chiclet slicer |
| `stock_logo_urls_50` | Lookup | Company logo URL per symbol |
| `Risk Category` | Disconnected helper | Low / Medium / High labels for the risk pie chart |
| `_Measures` | Measure holder | Organises ~65 DAX measures into display folders |

---

## 🧹 Data Preparation (Power Query)

The `fact_NIFTY50` query performs the following cleaning steps:

1. **Load** the raw CSV and promote headers, set data types
2. **Remove duplicate rows**
3. **Drop rows with nulls** in `Date`, `Symbol`, `Series`, `Prev Close`, `Open`, `High`, `Low`, `Last`, `Close`, `Volume`
4. **Validity filters** — `Open`, `High`, `Low`, `Close` must be > 0 and `Volume` ≥ 0
5. **OHLC sanity check** — verifies `High ≥ Low/Open/Close` and `Low ≤ Open/Close`
6. **Standardise historical ticker names** so a company has one continuous history, e.g.

   | Old symbol | Standardised |
   |---|---|
   | `HINDLEVER` | `HINDUNILVR` |
   | `INFOSYSTCH` | `INFY` |
   | `HEROHONDA` | `HEROMOTOCO` |
   | `UTIBANK` | `AXISBANK` |
   | `KOTAKMAH` | `KOTAKBANK` |
   | `MUNDRAPORT` | `ADANIPORTS` |
   | `SESAGOA` / `SSLT` | `VEDL` |
   | `TISCO` | `TATASTEEL` |
   | `ZEETELE` | `ZEEL` |
   | `UNIPHOS` | `UPL` |
   | …and others (`JSWSTL`, `BHARTI`, `BAJAUTOFIN`, `TELCO`) | |

The logo lookup query also swaps several broken logo links for working Wikimedia / CompaniesLogo URLs.

---

## 🧮 DAX Measures

All measures live in the `_Measures` table and are grouped into display folders.

| Folder | Example measures |
|---|---|
| **Core Metrics** | `AVG_CLOSING_RATE`, `Highest Price`, `Lowest Price`, `Total Turnover`, `Period Price Change ₹`, `DailyPriceRange` |
| **Returns** | `Daily Stock Return`, `MONTHLY RETURN %`, `YoY Stock Return`, `20D_ Stock_mov%`, `50D_ Stock_mov%`, `Best_Daily_Return%`, `Worst_Daily_Return%` |
| **Moving Averages & Volatility** | `20D_avg`, `50D_avg`, `20 Day Volatility`, `50D_Volatility` |
| **Volume** | `TOTAL_VOLUME`, `Avg_Trading_Vol`, `Vol_Change%` |
| **Analysis** | `Latest Close`, `Selected Period Return`, `Selected Period Return Rank`, `Average Selected Period Return`, `YTD Return`, `52W High / Low`, `Period VWAP`, `TOP GAINERS`, `TOP LOSERS`, `AVG STOCK RETURN`, `Delivery %`, `Volume vs 20D Average %`, `Price vs 20D/50D Average %` |
| **Additional Analysis** | `Period Volatility`, `Adjusted Period Return`, `Adjusted Monthly Return %`, `Market Volatility (Period)`, `Peak 20D Volatility`, `% From 52W High`, `Advance Decline Ratio`, `Turnover (₹ Bn)`, `Max Drawdown (Adjusted)`, `Market Drawdown (Equal-Weighted)` |
| **Risk (no folder)** | `Stocks by Risk Category`, `Stock Maximum Drawdown (%)`, `Overall Market Maximum Drawdown (%)` |
| **Formatting Helpers** | `Average Period Return Color`, dynamic chart titles/subtitles |

---

## 📐 Methodology Notes

Choices that explain *why the numbers look the way they do*:

- **Split / bonus handling.** The prices are unadjusted, so splits and bonus issues appear as huge one-day “crashes”. Daily moves greater than **±25 %** are treated as corporate actions and ignored (counted as *no change*) in volatility, adjusted-return and drawdown measures.
- **First trading day excluded.** Each stock’s first day is skipped because its `Prev Close` is an issue/face value.
- **Adjusted vs. simple return.** *Selected Period Return* compares first and last close; *Adjusted Period Return* chain-links daily returns (`PRODUCTX`) so splits don’t distort it. The Sector and Risk pages use the adjusted version.
- **Equal-weighted market.** “Market” return, volatility and drawdown are the equal-weighted average across the selected stocks, not the official Nifty 50 index.
- **Volatility** is the standard deviation of daily returns (**daily, not annualised**). Rolling windows are 20 and 50 trading days.
- **Risk categories.** A stock’s volatility is compared with the average of the selected stocks:
  - 🟢 **Low** < 0.8 × average
  - 🟠 **Medium** between 0.8 × and 1.2 × average
  - 🔴 **High** > 1.2 × average
- **Breadth cards** (advancing / declining) use the **latest trading date** in the selected period.
- **Turnover** in the source is in lakhs; the model converts it to rupees and then to ₹ Bn / ₹ T for display.
- **Performance guards.** A few heavy measures intentionally return blank for very long date ranges (e.g. *Peak 20D Volatility* > ~6 years, *Market Drawdown* > ~4 years, *Max Drawdown (Adjusted)* > ~1 year) to keep the report responsive — select a shorter period if a card is empty.

---

## 🛠 Tech Stack

- **Power BI Desktop** — report authoring (PBIR report format)
- **Power Query (M)** — ETL and cleaning
- **DAX** — measures, calculated table and calculated column
- **Chiclet Slicer** — custom visual for the industry icon filter
- Custom backgrounds, icons and action buttons for navigation (bookmarks + page navigation)

---

## 📁 Repository Structure

```
Indian-Stock-Market-Analytics/
├── Indian-Stock-Market-Analytics.pbix   # Power BI report (data embedded)
├── README.md
└── screenshots/
    ├── HOME.jpg
    ├── MARKET_OVERVIEW.jpg
    ├── STOCK_PERFORMANCE.jpg
    ├── SECTOR_ANALYSIS.jpg
    └── RISK_AND_VOLATILITY.jpg
```

> The `.pbix` is about 21 MB, which is within GitHub’s 100 MB per-file limit.

---

## 🚀 How to Open This Project

1. Clone or download this repository.
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (Windows).
3. Open `Indian-Stock-Market-Analytics.pbix`.
4. Use the sidebar to switch pages and the slicers (Industry, Symbol, Time Period) to filter.

**Refreshing the data:** the Power Query sources point to local CSV paths from the author’s machine (`C:\Users\USER\Downloads\...`). Data is already stored inside the `.pbix`, so the report opens and works without them. To refresh, go to **Transform data → Data source settings** and re-point the files:

- `NIFTY50_all.csv`
- `stock_metadata.csv`
- `stock_logo_urls_50.csv`
- `sector_industry_icons.csv`

---

## ⚠️ Known Limitations

- Prices are **unadjusted** for splits/bonuses; the ±25 % filter is a pragmatic workaround, not a full corporate-action adjustment.
- Dataset ends in **April 2021**, so it is historical analysis rather than live monitoring.
- “Market” metrics are **equal-weighted**, so they differ from the official Nifty 50 index (which is market-cap weighted).
- Company logos are loaded from external URLs and may stop displaying if a link breaks.
- Some stocks joined the Nifty 50 later than others, so earlier years have fewer stocks.

---

## 🔭 Possible Enhancements

- Replace the unadjusted prices with split/bonus-adjusted prices
- Annualised volatility, Sharpe ratio and beta against the index
- Correlation matrix between stocks and sectors
- Market-cap weighted index series for comparison
- Automated refresh from an API or database instead of local CSVs

---

## 📜 Disclaimer

This project is for **educational and analytical purposes only**. It is **not investment advice**. Historical performance does not guarantee future results.

---

### 🙌 Author

*Add your name, LinkedIn and portfolio links here.*

If you found this project useful, please ⭐ the repository!
