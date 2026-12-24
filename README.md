# India-Trade-Treasury-and-Risk-Monitor
India Trade &amp; Treasury Risk Monitor (Apr 2021–Nov 2026) tracks merchandise and services trade balances, USD/INR depreciation, FX volatility, and forex reserves. Built for corporate treasury risk management, it models unhedged USD payable shocks (+3%/+5%) and provides hedging and risk-trigger guidance using RBI, DGCI&amp;S, and MoSPI data.
# India Trade and Treasury Risk Monitor

**Trade Performance, Foreign Exchange Exposure and Treasury Risk**

**Team:** Mitali | Manoj | Ayush | Kunika | Anna | Jashan

---

## Overview

The **India Trade and Treasury Risk Monitor** tracks India's trade flows, exchange rates, and global macroeconomic conditions together over a 68-month historical window (**April 2021 – November 2026**). From a corporate treasury risk perspective, the project focuses on **identifying and measuring foreign exchange exposure rather than predicting exchange rates**, recognising that national macroeconomic data provides external context rather than a firm's cash flow or liquidity.

### Key Objectives
* **Trade Flow Analysis:** Examine merchandise and services trade balances across Indian financial years (April–March, with FY27 covering April–November 2026).
* **FX & Liquidity Monitoring:** Track USD/INR spot movements, annualised FX volatility, and foreign exchange reserves.
* **Exposure Modelling:** Stress-test a hypothetical unhedged USD 100,000 payable under FX shocks (+3% and +5%).

---

## Key Findings (April 2021 – November 2026)

* **Widening Merchandise Trade Deficit:** Average monthly goods deficits more than doubled from **\$15.9bn in FY22** to **\$33.2bn in FY27 (8M)**. In **November 2026**, the monthly goods deficit reached a 68-month sample record of **\$49.63bn** (widening by \$9.75bn from October as exports fell \$7.39bn and imports rose \$2.36bn).
* **Weakening Services Cushion:** In FY27 (8M), the goods deficit rose 19.5% year-on-year while the services surplus declined 4.7%, pushing the 8-month net trade deficit to **\$127.9bn**—surpassing the full-year FY26 net deficit of **\$116.6bn**. In November 2026, the services balance (+\$16.09bn) offset only **32.4%** of the goods deficit (compared to the FY27 average of 51.8%), resulting in a sample-widest net trade deficit of **\$33.54bn**.
* **Rupee Depreciation & Elevated Volatility:** The USD/INR average spot reached **93.53** (+25.5% since April 2021; +4.6% YoY), closing November 2026 at **94.04**. Annualised FX volatility climbed from **3.69% to 4.77%** over July–November 2026, remaining above the sample's 75th-percentile threshold of **3.31%** for five consecutive months.
* **Reserves vs. Firm-Level Hedging:** Foreign exchange reserves reached a sample high of **\$747.0bn** (+29.1% since April 2021, covering ~8.15 months of November goods imports), but national reserves do not act as a firm's liquidity or hedge.
* **FX Sensitivity Benchmark:** For an unhedged **USD 100,000 payable** at the November 2026 close of 94.04 (base cost: **INR 94.04 lakh**), every 1% INR depreciation shifts settlement cost by **INR 0.94 lakh**, adding **INR 4.70 lakh** under a +5% shock (98.74).

---

## Repository Contents

* **`India_Trade_Treasury_Risk_Monitor_7_Slides.pptx`** — Executive presentation covering project scope, trade balance trends, FX volatility, hypothetical sensitivity analysis, and recommended treasury actions.
* **`india_trade_treasury_monitor_apr2021_nov2026.csv`** — Monthly dataset spanning April 2021 to November 2026 with fields for:
  * **Time & Fiscal Period:** `observation_date`, `financial_year`
  * **Trade Flows:** `merchandise_exports`, `merchandise_imports`, `merchandise_trade_balance`, `core_merchandise_imports`, `services_exports`, `services_imports`, `services_trade_balance`, `total_trade_balance`
  * **Exchange Rates & Volatility:** `usd_inr_average_spot`, `usd_inr_closing_spot`, `usd_inr_monthly_change`, `usd_inr_annual_change`, `usd_inr_volatility`, `neer_index`, `reer_index`, `forward_premium_3m`
  * **Reserves & Macro Indicators:** `foreign_exchange_reserves`, `reserves_monthly_change`, `import_cover`, `brent_crude_price`, `cpi_inflation`, `wpi_inflation`, `rbi_repo_rate`, `us_10y_treasury_yield`

---

## Recommended Treasury Actions

1. **Stress-Test Exposure:** Map net USD positions by maturity and test budgets at **96.86 (+3%)** and **98.74 (+5%)**.
2. **Review Hedge Cover:** Evaluate forward quotes, existing hedges, hedging costs, and policy limits.
3. **Monitor Risk Triggers:** Watch for FX volatility **≥3.31%**, a widening goods trade gap, or declining reserves.

---

## Data Sources

* **Reserve Bank of India (RBI)** — Monthly Bulletin & Database on Indian Economy (DBIE)
* **Directorate General of Commercial Intelligence and Statistics (DGCI&S)** — Merchandise trade statistics compiled from customs records
* **Ministry of Statistics and Programme Implementation (MoSPI)** — Select macroeconomic indicators

---

📄 If you'd like, I can also draft a short methodology or data dictionary section to pair with this README.
