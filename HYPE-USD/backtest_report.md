# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for HYPE-USD. Long-only. Paper only.**

Data: HYPE-USD 2026-02-05 19:30:00+00:00 to 2027-01-02 10:00:00+00:00 (332 days). Generated 2027-01-02 10:31:23.760013+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.08% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 71 | -0.541 | [-1.007, -0.055] | -0.127 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 28 | -0.152 | [-0.903, 0.892] | 0.012 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 16 | -0.687 | [-1.368, 0.027] | -0.142 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 12 | -0.843 | [-1.317, -0.005] | -0.289 | INSUFFICIENT_SAMPLE |
| range_bounce | 59 | -0.627 | [-1.081, -0.246] | -0.108 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.053 | [-1.327, -0.473] | -0.47 | INSUFFICIENT_SAMPLE |
| support_bounce | 19 | -0.911 | [-1.483, 0.026] | -0.215 | INSUFFICIENT_SAMPLE |
| swing_breakout | 32 | -0.401 | [-1.049, 0.377] | -0.113 | INSUFFICIENT_SAMPLE |
| steady_scalper | 82 | -0.325 | [-0.553, -0.073] | -0.121 | INSUFFICIENT_SAMPLE |
| zone_rejection | 1 | -1.296 | n/a | -0.512 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 15 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 15, 'mean_difference_R': 0.081, 'ci_low': -0.177, 'ci_high': 0.329, 'atr_exp_R': -0.397, 'chart_exp_R': -0.316}

Baseline (1h trend, one trade a day) OOS: {'trades': 27, 'win_rate': 0.296, 'avg_win_R': 1.173, 'avg_loss_R': -1.375, 'gross_expectancy_R': -0.176, 'net_expectancy_R': -0.62, 'cost_per_trade_R': 0.444, 'total_net_R': -16.74, 'profit_factor': 0.36, 'max_drawdown_R': 17.22, 'longest_losing_streak': 6, 't_stat': -2.57, 'ci_level': 0.9996, 'ci_low': -1.289, 'ci_high': 0.23}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.