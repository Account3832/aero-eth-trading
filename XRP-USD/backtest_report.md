# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for XRP-USD. Long-only. Paper only.**

Data: XRP-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:20:12.030203+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 188 | -0.519 | [-0.782, -0.226] | -0.061 | FAILED_OOS |
| donchian_breakout | 88 | -0.252 | [-0.701, 0.242] | -0.005 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 42 | -0.434 | [-1.134, 0.387] | -0.004 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 22 | -0.422 | [-1.085, 0.315] | -0.041 | INSUFFICIENT_SAMPLE |
| range_bounce | 104 | -0.72 | [-1.054, -0.36] | -0.043 | FAILED_OOS |
| btc_lead | 5 | -0.834 | [-2.533, 0.485] | -0.011 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.301 | [-0.964, 0.348] | 0.025 | INSUFFICIENT_SAMPLE |
| swing_breakout | 94 | -0.351 | [-0.734, 0.15] | -0.033 | INSUFFICIENT_SAMPLE |
| steady_scalper | 213 | -0.326 | [-0.481, -0.162] | -0.07 | FAILED_OOS |
| zone_rejection | 5 | -1.241 | [-1.355, -1.11] | -0.543 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.051, 'ci_low': -0.138, 'ci_high': 0.258, 'atr_exp_R': -0.516, 'chart_exp_R': -0.465}

Baseline (1h trend, one trade a day) OOS: {'trades': 58, 'win_rate': 0.431, 'avg_win_R': 1.216, 'avg_loss_R': -1.412, 'gross_expectancy_R': 0.248, 'net_expectancy_R': -0.279, 'cost_per_trade_R': 0.528, 'total_net_R': -16.21, 'profit_factor': 0.65, 'max_drawdown_R': 19.32, 'longest_losing_streak': 10, 't_stat': -1.51, 'ci_level': 0.9996, 'ci_low': -0.802, 'ci_high': 0.354}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.