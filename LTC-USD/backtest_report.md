# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LTC-USD. Long-only. Paper only.**

Data: LTC-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:12:49.223280+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 197 | -0.573 | [-0.829, -0.269] | -0.073 | FAILED_OOS |
| donchian_breakout | 65 | -0.504 | [-1.099, 0.095] | -0.099 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 32 | -0.603 | [-1.223, 0.207] | -0.039 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 14 | -0.485 | [-1.332, 0.456] | -0.065 | INSUFFICIENT_SAMPLE |
| range_bounce | 103 | -0.664 | [-0.978, -0.312] | -0.045 | FAILED_OOS |
| btc_lead | 17 | -0.573 | [-1.186, 0.182] | -0.044 | INSUFFICIENT_SAMPLE |
| support_bounce | 64 | -0.403 | [-0.878, 0.139] | -0.003 | INSUFFICIENT_SAMPLE |
| swing_breakout | 84 | -0.423 | [-0.824, 0.037] | -0.074 | INSUFFICIENT_SAMPLE |
| steady_scalper | 231 | -0.371 | [-0.538, -0.229] | -0.086 | FAILED_OOS |
| zone_rejection | 6 | -0.587 | [-1.637, 1.251] | -0.076 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 76 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 76, 'mean_difference_R': 0.069, 'ci_low': -0.177, 'ci_high': 0.318, 'atr_exp_R': -0.365, 'chart_exp_R': -0.296}

Baseline (1h trend, one trade a day) OOS: {'trades': 71, 'win_rate': 0.394, 'avg_win_R': 1.307, 'avg_loss_R': -1.514, 'gross_expectancy_R': 0.162, 'net_expectancy_R': -0.401, 'cost_per_trade_R': 0.563, 'total_net_R': -28.5, 'profit_factor': 0.56, 'max_drawdown_R': 29.59, 'longest_losing_streak': 9, 't_stat': -2.28, 'ci_level': 0.9996, 'ci_low': -0.984, 'ci_high': 0.188}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.