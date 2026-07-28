# Finance Market Analytics — Multi-Currency ETL Pipeline & Dashboard
**[Click here to view the Interactive Power BI Report](https://app.powerbi.com/groups/me/reports/e62bb6aa-7a47-462e-84f5-bd0f84b8af7a/6064d6659e69c0e152c3?experience=power-bi)**
##  Overview

**Finance Market Analytics** is an end-to-end financial data pipeline and interactive business intelligence dashboard. The system ingests, cleanses, transforms, and visualizes high-volume international market feeds, including major global stock market indices (**CAC 40, DAX, Dow Jones, KOSPI**) and exchange rates (**EUR/USD**).

By handling **over 9.3 million in cumulative volume**, the platform provides real-time and historical insights into asset valuations, daily growth variations, dynamic moving averages, and cross-market price movements.

---

##  Key Features

- **Multi-Currency Data Ingestion:** Automated extraction of daily stock price streams and currency exchange ratios using Python APIs.
- **High-Volume Data Processing:** Optimizing query performance over a database containing over **9.3M cumulative trade volumes**.
- **Automated Metric Calculations:** Calculation of global average asset prices (**$2.67K benchmark**), percentage growth variation, daily volatility, and moving averages via optimized SQL & DAX queries.
- **Interactive Power BI Dashboard:**
  - Dynamic **date-range slicers** for custom historical analysis.
  - Interactive **index-filtering cards** (CAC 40, DAX, Dow Jones, KOSPI, EUR/USD).
  - Trend visualization graphs for price fluctuations and volume distribution.

---

| Domain | Technologies |
| :--- | :--- |
| **Data Ingestion** | Python (`pandas`, `yfinance`, `requests`) |
| **Storage & Database** | PostgreSQL / DuckDB |
| **Transformations** | SQL (Window Functions), dbt |
| **Data Modeling** | Star Schema (`fact_financial_trades`, `dim_indices`, `dim_date`) |
| **Visualization & Analytics** | Power BI, DAX (Data Analysis Expressions) |

---

##  Data Model & Metrics

The project uses a star-schema design optimized for fast time-series analytical queries:

- **Fact Table:** `fact_market_trades` (Date, Index_ID, Open, High, Low, Close, Adjusted_Close, Volume, FX_Rate_EUR_USD)
- **Dimension Tables:** `dim_indices`, `dim_date`

### Core Business Metrics (DAX & SQL)
- **Cumulative Volume:** Total volume processed across all traded assets ($> 9.3\text{M}$).
- **Average Market Price:** Rolling average valuation across indices ($\approx \$2.67\text{K}$).
- **Daily Growth Variation (%):**
  $$\text{Growth \%} = \frac{\text{Close}_{\text{today}} - \text{Close}_{\text{yesterday}}}{\text{Close}_{\text{yesterday}}} \times 100$$

