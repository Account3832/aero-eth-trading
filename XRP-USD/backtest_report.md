# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for XRP-USD. Long-only. Paper only.**

Data: XRP-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:11:00.306975+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 189 | -0.508 | [-0.802, -0.184] | -0.056 | FAILED_OOS |
| donchian_breakout | 89 | -0.264 | [-0.722, 0.243] | -0.01 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 43 | -0.383 | [-1.017, 0.321] | 0.009 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 24 | -0.46 | [-1.103, 0.213] | -0.047 | INSUFFICIENT_SAMPLE |
| range_bounce | 105 | -0.728 | [-1.023, -0.4] | -0.045 | FAILED_OOS |
| btc_lead | 5 | -0.834 | [-2.533, 0.485] | -0.011 | INSUFFICIENT_SAMPLE |
| support_bounce | 55 | -0.27 | [-0.884, 0.423] | 0.032 | INSUFFICIENT_SAMPLE |
| swing_breakout | 96 | -0.373 | [-0.782, 0.151] | -0.041 | INSUFFICIENT_SAMPLE |
| steady_scalper | 218 | -0.325 | [-0.475, -0.166] | -0.068 | FAILED_OOS |
| zone_rejection | 6 | -1.259 | [-1.354, -1.125] | -0.508 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.041, 'ci_low': -0.141, 'ci_high': 0.248, 'atr_exp_R': -0.516, 'chart_exp_R': -0.475}

Baseline (1h trend, one trade a day) OOS: {'trades': 60, 'win_rate': 0.433, 'avg_win_R': 1.242, 'avg_loss_R': -1.418, 'gross_expectancy_R': 0.264, 'net_expectancy_R': -0.266, 'cost_per_trade_R': 0.53, 'total_net_R': -15.93, 'profit_factor': 0.67, 'max_drawdown_R': 21.61, 'longest_losing_streak': 10, 't_stat': -1.45, 'ci_level': 0.9996, 'ci_low': -0.869, 'ci_high': 0.265}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.