# AI-Stock-Nowcasting

Real-time cross-sectional stock nowcasting project by Zefeng Chen and Darcy Pu at Guanghua School of Management, Peking University.

# Can Agentic AI Predict Stock Returns in Real Time?

*(Previously distributed as "Autonomous Market Intelligence: Agentic AI Nowcasting Predicts Stock Returns")*

[![View Interactive Plot](https://img.shields.io/badge/View-Interactive_Plot-blue?style=for-the-badge&logo=html5)](https://mapledust0.github.io/AI-Stock-Nowcasting/plot.html)
[![View Paper PDF](https://img.shields.io/badge/Download-Latest_PDF-green?style=for-the-badge&logo=adobeacrobatreader)](Artificial_Intelligence_ChenPu.pdf)
[![View our paper on SSRN](https://img.shields.io/badge/View-SSRN_Paper-orange?style=for-the-badge&logo=ssrn)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6134446)

> **Zefeng Chen & Darcy Pu**  
> *Guanghua School of Management, Peking University*  
> Market data through December 24, 2026 · Fama–French factors through September 30, 2026

> **Update** — We are releasing our [2025 AI stock scores (CSV)](https://raw.githubusercontent.com/mapledust0/AI-Stock-Nowcasting/main/data/2025/Chen_Pu_Ratings_20250414_20251231.csv) for 1,007 securities across six forecast horizons. [See the data guide](data/2025/README.md) or [explore monthly Top and Bottom portfolios](https://mapledust0.github.io/AI-Stock-Nowcasting/plot.html).

---

> **Disclaimer:**  
> The information and results presented in this project are for academic research and educational purposes only. They do not constitute financial advice or investment recommendations. Past performance is not indicative of future results.

---

## 📝 Abstract

Can an autonomous artificial intelligence agent predict equity returns in *real time*? We build a daily panel of AI-generated stock attractiveness scores for the Russell 1000 universe, where a frontier large language model searches the live internet and scores individual stocks before returns are realized.

Over **406 trading intervals** from **May 14, 2025 through December 24, 2026**, the monthly value-weighted portfolio of the **20 highest-ranked stocks** earns a gross cumulative return of **52.32%**, compared with **24.79%** for the Russell 1000 benchmark (+**27.53 percentage points**). Over the 346 factor-matched trading days through September 30, 2026, the portfolio generates a Fama–French six-factor (FF6) alpha of **8.19 basis points per day** ($t = 1.77$).

The relationship between ratings and subsequent returns varies across horizons. At the monthly and quarterly horizons, higher-rated stocks outperform lower-rated stocks. At the daily horizon, stocks at both ends of the rating distribution tend to experience large price swings in either direction.

---

## ⚙️ Real-Time Protocol & Methodology

* **Universe & Eligibility:** We use the dated Russell 1000 research stocklist. Scores carry forward only within uninterrupted membership episodes and the same model. Stocks leaving the list or delisting drop out of all outstanding baskets for the interval ending on the effective exit date. We redistribute their weights proportionally among surviving stocks without selecting replacements.
* **Agentic Workflow:** Since April 2025, we have submitted a common prompt to a frontier LLM with live web search enabled (Grok web interface through December 18, 2025, and Gemini Flash web interface from December 19, 2025 onward). The model writes its own web queries, reads live public sources and produces a full equity report with numerical scores.
* **Strict Real-Time Archive:** All reports and extracted scores are frozen at collection with no retroactive re-evaluation.
* **Signal:** Stock attractiveness score on $[-5, +5]$ (`-5` Strong Sell to `+5` Strong Buy) across six horizons (1 day, 1 week, 1 month, 1 quarter, 2 quarters, 1 year).
* **Execution & Weighting:** Portfolio formation aligns each report's nominal date to the trading calendar. The monthly strategy forms a new basket every trading day using one-month ratings and holds it for 22 trading sessions. Each basket uses prior-session market capitalization weights with a **20%** single-stock cap at formation. We combine the 22 overlapping baskets with equal weights and measure daily open-to-open price returns.

---

## 📊 Interactive Visualization

**[👉 Launch the Interactive Portfolio Return Viewer](https://mapledust0.github.io/AI-Stock-Nowcasting/plot.html)**

Compare a monthly **Top** or **Bottom** portfolio with the Russell 1000 benchmark. Choose **10 to 200 stocks** (in steps of 5) and any date window between **May 14, 2025** and **December 24, 2026**. Both portfolios hold stocks long. Cumulative returns start at 0% at the first market opening in the selected window.

### Monthly Top-20 and Bottom-20 Value-Weighted Portfolio Cumulative Returns

![Monthly Top-20 and Bottom-20 vs. Russell 1000](figs/monthly_cumulative_returns.png)

---

## 🔑 Key Findings

### 1. Real-Time Winner Selection in Liquid Large-Cap Stocks
The monthly **Top-20 Value-Weighted Portfolio** earns **52.32%** versus **24.79%** for the Russell 1000 and **9.23%** for the monthly Bottom-20 over the same period, before trading costs.

### 2. Multi-Horizon Persistence & Upper-Tail Concentration
[Across weekly, monthly and quarterly horizons](figs/holding_periods.png), Top-20 portfolios outperform the Russell 1000 and Bottom-20 portfolios trail it over their respective holding windows. Expanding the monthly portfolio from 20 to 200 stocks reduces its cumulative return from **52.32%** to **30.94%**.

### 3. Risk and the Forecast Horizon
* **One-day ratings:** The highest- and lowest-rated stocks both tend to have high implied volatility.
* **Longer horizons:** Higher volatility is associated with higher one-year ratings. After controlling for the AI's expected returns implied by its price targets, higher volatility is associated with lower ratings at every horizon.

---

## 📂 Repository Contents

This public repository shares the latest manuscript, interactive return series, published figures and summary tables, and the 2025 stock-level scores. Written reports and daily holdings remain private.

* `Artificial_Intelligence_ChenPu.pdf` — Latest working paper PDF
* [2025 scores (CSV)](https://raw.githubusercontent.com/mapledust0/AI-Stock-Nowcasting/main/data/2025/Chen_Pu_Ratings_20250414_20251231.csv) — 173,754 observations from April 14 through December 31, 2025, before forward filling or portfolio formation. See the [data guide](data/2025/README.md) for variable definitions and reasons for missing scores.
* `plot.html` & `data.json` — Monthly Top and Bottom portfolios (10–200 stocks) vs. the Russell 1000. Daily decimal returns are indexed by interval end date.
* `figs/` & `figs/cumret/` — Updated return charts and earlier manuscript figures (PNG & PDF)
* `tables/` — LaTeX summary tables from the earlier manuscript

---

## 📚 Citation

If you use this project or its results in your research, please cite:

```bibtex
@article{chen_pu_2026,
  title={Can Agentic AI Predict Stock Returns in Real Time?},
  author={Chen, Zefeng and Pu, Darcy},
  journal={Working paper, Guanghua School of Management, Peking University},
  year={2026}
}
```
