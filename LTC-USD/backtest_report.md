# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LTC-USD. Long-only. Paper only.**

Data: LTC-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:45:25.771937+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 183 | -0.598 | [-0.854, -0.313] | -0.072 | FAILED_OOS |
| donchian_breakout | 61 | -0.51 | [-0.958, 0.075] | -0.098 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 32 | -0.639 | [-1.256, 0.127] | -0.043 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 12 | -0.504 | [-1.44, 0.508] | -0.055 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.683 | [-1.035, -0.284] | -0.043 | FAILED_OOS |
| btc_lead | 13 | -0.581 | [-1.42, 0.478] | -0.032 | INSUFFICIENT_SAMPLE |
| support_bounce | 61 | -0.468 | [-1.073, 0.131] | -0.014 | INSUFFICIENT_SAMPLE |
| swing_breakout | 83 | -0.485 | [-0.885, -0.046] | -0.093 | INSUFFICIENT_SAMPLE |
| steady_scalper | 212 | -0.408 | [-0.556, -0.256] | -0.093 | FAILED_OOS |
| zone_rejection | 6 | -0.587 | [-1.637, 1.251] | -0.076 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 69 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 69, 'mean_difference_R': 0.083, 'ci_low': -0.202, 'ci_high': 0.347, 'atr_exp_R': -0.373, 'chart_exp_R': -0.291}

Baseline (1h trend, one trade a day) OOS: {'trades': 67, 'win_rate': 0.388, 'avg_win_R': 1.309, 'avg_loss_R': -1.491, 'gross_expectancy_R': 0.181, 'net_expectancy_R': -0.404, 'cost_per_trade_R': 0.585, 'total_net_R': -27.1, 'profit_factor': 0.56, 'max_drawdown_R': 31.1, 'longest_losing_streak': 9, 't_stat': -2.24, 'ci_level': 0.9996, 'ci_low': -0.959, 'ci_high': 0.185}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.