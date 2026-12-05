# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LTC-USD. Long-only. Paper only.**

Data: LTC-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:07:29.542711+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 177 | -0.579 | [-0.86, -0.277] | -0.064 | FAILED_OOS |
| donchian_breakout | 58 | -0.537 | [-1.049, 0.18] | -0.103 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 32 | -0.639 | [-1.256, 0.127] | -0.043 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 12 | -0.504 | [-1.44, 0.508] | -0.055 | INSUFFICIENT_SAMPLE |
| range_bounce | 102 | -0.687 | [-1.015, -0.351] | -0.043 | FAILED_OOS |
| btc_lead | 13 | -0.581 | [-1.42, 0.478] | -0.032 | INSUFFICIENT_SAMPLE |
| support_bounce | 60 | -0.515 | [-1.084, 0.068] | -0.023 | INSUFFICIENT_SAMPLE |
| swing_breakout | 81 | -0.523 | [-0.91, -0.109] | -0.103 | INSUFFICIENT_SAMPLE |
| steady_scalper | 205 | -0.402 | [-0.559, -0.256] | -0.088 | FAILED_OOS |
| zone_rejection | 6 | -0.587 | [-1.637, 1.251] | -0.076 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 67 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 67, 'mean_difference_R': 0.082, 'ci_low': -0.203, 'ci_high': 0.361, 'atr_exp_R': -0.346, 'chart_exp_R': -0.264}

Baseline (1h trend, one trade a day) OOS: {'trades': 64, 'win_rate': 0.375, 'avg_win_R': 1.249, 'avg_loss_R': -1.495, 'gross_expectancy_R': 0.132, 'net_expectancy_R': -0.466, 'cost_per_trade_R': 0.598, 'total_net_R': -29.84, 'profit_factor': 0.5, 'max_drawdown_R': 29.8, 'longest_losing_streak': 8, 't_stat': -2.58, 'ci_level': 0.9996, 'ci_low': -0.975, 'ci_high': 0.179}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.