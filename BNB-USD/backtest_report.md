# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BNB-USD. Long-only. Paper only.**

Data: BNB-USD 2025-10-22 18:45:00+00:00 to 2026-12-26 09:45:00+00:00 (431 days). Generated 2026-12-26 10:10:46.235397+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 93 | -0.835 | [-1.245, -0.393] | -0.064 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 37 | -0.706 | [-1.264, -0.083] | -0.094 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 17 | -0.612 | [-1.709, 0.567] | 0.004 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 15 | -0.358 | [-1.17, 0.496] | 0.021 | INSUFFICIENT_SAMPLE |
| range_bounce | 56 | -1.087 | [-1.515, -0.681] | -0.068 | INSUFFICIENT_SAMPLE |
| btc_lead | 3 | -0.771 | [-1.789, 0.834] | -0.091 | INSUFFICIENT_SAMPLE |
| support_bounce | 27 | -1.039 | [-1.739, -0.162] | -0.087 | INSUFFICIENT_SAMPLE |
| swing_breakout | 38 | -0.645 | [-1.224, -0.015] | -0.065 | INSUFFICIENT_SAMPLE |
| steady_scalper | 103 | -0.561 | [-0.802, -0.322] | -0.084 | FAILED_OOS |
| zone_rejection | 1 | 1.463 | n/a | 0.894 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 38 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 38, 'mean_difference_R': -0.026, 'ci_low': -0.293, 'ci_high': 0.22, 'atr_exp_R': -0.848, 'chart_exp_R': -0.874}

Baseline (1h trend, one trade a day) OOS: {'trades': 30, 'win_rate': 0.267, 'avg_win_R': 0.873, 'avg_loss_R': -1.556, 'gross_expectancy_R': -0.036, 'net_expectancy_R': -0.909, 'cost_per_trade_R': 0.873, 'total_net_R': -27.26, 'profit_factor': 0.2, 'max_drawdown_R': 27.86, 'longest_losing_streak': 13, 't_stat': -3.93, 'ci_level': 0.9996, 'ci_low': -1.622, 'ci_high': -0.179}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.