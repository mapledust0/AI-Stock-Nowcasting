# Chen and Pu | AI stock ratings for 2025

Zefeng Chen and Darcy Pu, Guanghua School of Management, Peking University

[Can Agentic AI Predict Stock Returns in Real Time?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6134446)

The CSV contains the 2025 portion of the paper's stock ratings file, covering April 14 through December 31. It includes 173,754 observations for 1,007 securities across 194 report dates. Each row represents one report date and ISIN before forward filling or portfolio formation.

- `date` is the nominal report date (YYYY-MM-DD), including non-trading days.
- `company_name`, `ticker` and `isin` identify the security.
- `model` is Grok through December 18 and Gemini from December 19.
- `rating_1d`, `rating_1w`, `rating_1m`, `rating_1q`, `rating_2q` and `rating_1y` give the individual stock ratings for one day, one week, one month, three months, six months and one year.

The paper's file keeps the last successful response with a valid one-day score for each report date and ISIN. Early ratings through May 17 were extracted from the original reports. Later ratings come from structured fields. The intended scale runs from −5 (strong sell) to +5 (strong buy). Blank cells denote missing values. Three longer-horizon values outside the scale remain as recorded. The 2025 subset preserves the original columns, row order and score values without further screening.

## Why coverage varies

We stop collecting reports as soon as the U.S. market opening auction begins. If a run is incomplete at that point, we record no new rating for any stock still in the queue or awaiting a complete report. VPN failures, workflow failures and account suspensions can also interrupt collection, occasionally for an entire day.

We collect ratings in real time. A later query would give the model access to news and prices unavailable at the original cutoff, so we leave these gaps in the ratings file.
