# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for XRP-USD. Long-only. Paper only.**

Data: XRP-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:44:05.445713+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 182 | -0.528 | [-0.827, -0.223] | -0.063 | FAILED_OOS |
| donchian_breakout | 85 | -0.266 | [-0.784, 0.415] | -0.01 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 40 | -0.383 | [-1.167, 0.489] | 0.009 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 23 | -0.415 | [-1.128, 0.201] | -0.032 | INSUFFICIENT_SAMPLE |
| range_bounce | 104 | -0.708 | [-1.055, -0.365] | -0.039 | FAILED_OOS |
| btc_lead | 5 | -0.834 | [-2.533, 0.485] | -0.011 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.309 | [-1.055, 0.317] | 0.024 | INSUFFICIENT_SAMPLE |
| swing_breakout | 89 | -0.346 | [-0.802, 0.164] | -0.029 | INSUFFICIENT_SAMPLE |
| steady_scalper | 205 | -0.341 | [-0.486, -0.178] | -0.077 | FAILED_OOS |
| zone_rejection | 6 | -1.275 | [-1.401, -1.135] | -0.48 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 60 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 60, 'mean_difference_R': 0.029, 'ci_low': -0.159, 'ci_high': 0.227, 'atr_exp_R': -0.487, 'chart_exp_R': -0.458}

Baseline (1h trend, one trade a day) OOS: {'trades': 58, 'win_rate': 0.448, 'avg_win_R': 1.217, 'avg_loss_R': -1.413, 'gross_expectancy_R': 0.298, 'net_expectancy_R': -0.234, 'cost_per_trade_R': 0.532, 'total_net_R': -13.57, 'profit_factor': 0.7, 'max_drawdown_R': 19.32, 'longest_losing_streak': 10, 't_stat': -1.26, 'ci_level': 0.9996, 'ci_low': -0.9, 'ci_high': 0.382}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.