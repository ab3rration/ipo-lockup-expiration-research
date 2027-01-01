# IPO & Lockup Expiration Research Knowledge Base

## Target Domain
Empirical falsification of **IPO, Lockup Expiration & Post-IPO Supply-Shock Anomalies** using free public data (`sec_edgar_utils.py` + `yfinance`).

## Core Hypotheses to Test
1. **180-Day IPO Lockup Expiration Supply Shock (`424B4` / `S-1`):** Pre-lockup selling pressure (`T-5` to `T-1` before 180-day lockup unlock) vs. post-lockup oversold rebound (`T+1` to `T+5` after unlock).
2. **Quiet-Period Expiration (`T+25` / `T+40` Post-IPO):** Analyst initiation clustering after SEC quiet-period expiration on liquid recent IPOs (`Price >= $5`, `20D ADV >= $5M`).
3. **Post-IPO Secondary / Follow-On Overhang (`424B5` / `S-3`):** Mechanical rebound after priced secondary offering clears insider overhang (`T+2` to `T+5` post-filing).
4. **De-SPAC / Post-Merger Lockup Release (`8-K` / `S-1`):** Asymmetric post-unlock mean reversion vs. continuation when float expands sharply.

## Explicit Exclusions
- Exclude pre-earnings drift (Repo #1), Form 4/SC 13D large-cap catalysts (Repo #2), micro-cap reverse-split/RVOL (Repo #3), ETF seasonality (Repo #4), PEAD (Repo #5), dividend/split calendars (Repo #6).

## Mandatory Guardrails
- **Zero Look-Ahead:** Entry strictly AFTER SEC filing `acceptanceDateTime` or exact IPO/lockup calendar date close.
- **Real Data Only:** Use `efts_search_filings` / `sec_get_submissions` + `yfinance`. Zero synthetic/random data.
- **Slippage & Realism:** `20-30 bps` round-trip slippage, `< $2,000` Fidelity cash account, long-only.
- **Kill Gates:** `OOS (2025-2026) Events >= 60`, `OOS Profit Factor >= 1.25`, `date-clustered t-stat >= 2.5`, `Control Diff >= +0.25%`, `top1_trade_profit_share <= 0.40`.
