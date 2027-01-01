# POG public data

Weekly public datasets behind https://davidjcooper.com, updated automatically by the POG pipeline.

- `tracker.json`: the tokenisation and US Treasuries weekly tracker (numbers and dates only).
- `updates.json`: weekly market updates (news summaries with source links and 7-day hourly price charts).
- `updates_metrics.json`: weekly comparative and fundamental protocol series (numbers, dates, and protocol labels only).
- `portfolio_changelog.json`: sanitized portfolio version changelog (sleeves and allocation weights only; no PnL, returns, drawdown, or balances).
- `lessons.json`: sanitized empirical quantitative research lessons grouped by theme (general principles only; no personal names, OPSEC, or PnL).
- `strategies.json`: sanitized systematic trading strategies catalog grouped by theme (concepts, mechanics, and historical backtesting findings only; no personal names, OPSEC, or live results).
- `research.json`: sanitized systematic quantitative research studies catalog grouped by theme (hypotheses, methodologies, historical backtesting findings, and principles only; no personal names, OPSEC, or live results).
- `research_studies/`: full standalone empirical research tearsheets (compact interactive chart data, tables, validation gates, portfolio statistics, and LaTeX mathematical specifications; excludes private patterns, personal names, OPSEC, and live results).

Sources: FRED (Federal Reserve Bank of St. Louis); US Treasury (Fiscal Data, TreasuryDirect); CoinGecko; DefiLlama; Lighter.
Figures are as published by each source. Data provided by CoinGecko: https://www.coingecko.com
