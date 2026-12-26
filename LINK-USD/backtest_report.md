# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LINK-USD. Long-only. Paper only.**

Data: LINK-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:12:21.795200+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 211 | -0.498 | [-0.745, -0.216] | -0.056 | FAILED_OOS |
| donchian_breakout | 78 | -0.132 | [-0.626, 0.41] | 0.04 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 47 | -0.804 | [-1.319, -0.237] | -0.09 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 28 | -0.666 | [-1.193, 0.045] | -0.131 | INSUFFICIENT_SAMPLE |
| range_bounce | 104 | -0.598 | [-0.883, -0.314] | -0.051 | FAILED_OOS |
| btc_lead | 4 | 0.16 | [-1.332, 1.075] | 0.151 | INSUFFICIENT_SAMPLE |
| support_bounce | 58 | -0.359 | [-1.001, 0.296] | -0.003 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.332 | [-0.769, 0.136] | -0.035 | INSUFFICIENT_SAMPLE |
| steady_scalper | 247 | -0.386 | [-0.526, -0.253] | -0.103 | FAILED_OOS |
| zone_rejection | 6 | -0.192 | [-1.405, 1.805] | 0.018 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.058, 'ci_low': -0.181, 'ci_high': 0.293, 'atr_exp_R': -0.252, 'chart_exp_R': -0.194}

Baseline (1h trend, one trade a day) OOS: {'trades': 71, 'win_rate': 0.31, 'avg_win_R': 1.078, 'avg_loss_R': -1.408, 'gross_expectancy_R': -0.11, 'net_expectancy_R': -0.638, 'cost_per_trade_R': 0.527, 'total_net_R': -45.27, 'profit_factor': 0.34, 'max_drawdown_R': 45.27, 'longest_losing_streak': 8, 't_stat': -4.28, 'ci_level': 0.9996, 'ci_low': -1.071, 'ci_high': -0.168}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.