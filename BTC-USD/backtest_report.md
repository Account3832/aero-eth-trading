# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BTC-USD. Long-only. Paper only.**

Data: BTC-USD 2024-10-18 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (793 days). Generated 2026-12-19 09:19:54.582918+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.02% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 210 | -0.733 | [-1.072, -0.389] | -0.022 | FAILED_OOS |
| donchian_breakout | 92 | -0.527 | [-0.957, -0.087] | -0.015 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 62 | -0.712 | [-1.296, -0.118] | 0.007 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 36 | -0.79 | [-1.285, -0.295] | -0.065 | INSUFFICIENT_SAMPLE |
| range_bounce | 80 | -0.846 | [-1.465, -0.329] | -0.005 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 71 | -0.917 | [-1.474, -0.386] | -0.013 | INSUFFICIENT_SAMPLE |
| swing_breakout | 97 | -0.569 | [-0.936, -0.201] | -0.027 | INSUFFICIENT_SAMPLE |
| steady_scalper | 251 | -0.489 | [-0.631, -0.363] | -0.036 | FAILED_OOS |
| zone_rejection | 6 | -1.414 | [-2.212, 0.171] | -0.107 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 74 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 74, 'mean_difference_R': -0.049, 'ci_low': -0.22, 'ci_high': 0.121, 'atr_exp_R': -0.779, 'chart_exp_R': -0.828}

Baseline (1h trend, one trade a day) OOS: {'trades': 73, 'win_rate': 0.274, 'avg_win_R': 1.128, 'avg_loss_R': -1.646, 'gross_expectancy_R': -0.081, 'net_expectancy_R': -0.886, 'cost_per_trade_R': 0.805, 'total_net_R': -64.67, 'profit_factor': 0.26, 'max_drawdown_R': 65.67, 'longest_losing_streak': 10, 't_stat': -5.51, 'ci_level': 0.9996, 'ci_low': -1.413, 'ci_high': -0.323}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.