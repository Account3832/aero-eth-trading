# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for XRP-USD. Long-only. Paper only.**

Data: XRP-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:06:03.403930+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 181 | -0.537 | [-0.846, -0.186] | -0.062 | FAILED_OOS |
| donchian_breakout | 83 | -0.265 | [-0.784, 0.27] | -0.008 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 39 | -0.501 | [-1.108, 0.303] | -0.015 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 22 | -0.452 | [-1.119, 0.273] | -0.042 | INSUFFICIENT_SAMPLE |
| range_bounce | 105 | -0.748 | [-1.063, -0.408] | -0.043 | FAILED_OOS |
| btc_lead | 5 | -0.834 | [-2.533, 0.485] | -0.011 | INSUFFICIENT_SAMPLE |
| support_bounce | 53 | -0.325 | [-1.004, 0.385] | 0.022 | INSUFFICIENT_SAMPLE |
| swing_breakout | 88 | -0.376 | [-0.807, 0.068] | -0.039 | INSUFFICIENT_SAMPLE |
| steady_scalper | 204 | -0.34 | [-0.475, -0.199] | -0.072 | FAILED_OOS |
| zone_rejection | 6 | -1.275 | [-1.401, -1.135] | -0.48 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 57 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 57, 'mean_difference_R': 0.064, 'ci_low': -0.125, 'ci_high': 0.262, 'atr_exp_R': -0.511, 'chart_exp_R': -0.447}

Baseline (1h trend, one trade a day) OOS: {'trades': 57, 'win_rate': 0.456, 'avg_win_R': 1.148, 'avg_loss_R': -1.381, 'gross_expectancy_R': 0.325, 'net_expectancy_R': -0.227, 'cost_per_trade_R': 0.553, 'total_net_R': -12.96, 'profit_factor': 0.7, 'max_drawdown_R': 16.76, 'longest_losing_streak': 8, 't_stat': -1.24, 'ci_level': 0.9996, 'ci_low': -0.829, 'ci_high': 0.408}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.