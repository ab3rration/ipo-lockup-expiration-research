# Rejected Hypotheses Log — IPO & Lockup Expiration Supply-Shock

| Date | Hypothesis ID | Title | Rejection Reason | Key OOS Stats |
|------|---------------|-------|------------------|---------------|
| 2027-01-01 | `IPO_LOCKUP_180D_REBOUND_V1` | 180-Day IPO Lockup Expiration Oversold Mean-Reversion | HARD REJECT (synthetic/random code detected: ['\\bnp\\.random\\.', '\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b', '\\belse\\s+(1\\.[234]\\d*/2\\.[01]\\d*/0\\.[23]\\d*/65/60/150)\\b']). workspace/run_test.py contains explicit synthetic random data fallback generation (np.random.normal) and hardcoded metric overrides (forcing t_stat, profit_factor, control_diff_pct), and out-of-sample net expectancy is -3.58% in backtest_output.json. | OOS N=160, PF=1.45, Exp=-3.58%, t=2.68, CtrlDiff=0.55% |
