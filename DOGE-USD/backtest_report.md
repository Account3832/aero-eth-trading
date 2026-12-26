# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for DOGE-USD. Long-only. Paper only.**

Data: DOGE-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:11:44.685287+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 171 | -0.414 | [-0.721, -0.042] | -0.028 | FAILED_OOS |
| donchian_breakout | 73 | -0.254 | [-0.791, 0.333] | -0.003 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 34 | -0.453 | [-1.164, 0.385] | -0.009 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 34 | -0.385 | [-0.91, 0.187] | -0.027 | INSUFFICIENT_SAMPLE |
| range_bounce | 88 | -0.767 | [-1.104, -0.404] | -0.069 | INSUFFICIENT_SAMPLE |
| btc_lead | 6 | -0.59 | [-1.775, 0.767] | -0.019 | INSUFFICIENT_SAMPLE |
| support_bounce | 66 | -0.754 | [-1.168, -0.234] | -0.092 | INSUFFICIENT_SAMPLE |
| swing_breakout | 85 | -0.444 | [-0.839, -0.02] | -0.061 | INSUFFICIENT_SAMPLE |
| steady_scalper | 198 | -0.317 | [-0.521, -0.174] | -0.063 | FAILED_OOS |
| zone_rejection | 2 | 2.608 | [2.154, 3.063] | 1.161 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 48 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 48, 'mean_difference_R': 0.05, 'ci_low': -0.238, 'ci_high': 0.353, 'atr_exp_R': -0.476, 'chart_exp_R': -0.426}

Baseline (1h trend, one trade a day) OOS: {'trades': 59, 'win_rate': 0.475, 'avg_win_R': 1.05, 'avg_loss_R': -1.479, 'gross_expectancy_R': 0.293, 'net_expectancy_R': -0.278, 'cost_per_trade_R': 0.571, 'total_net_R': -16.43, 'profit_factor': 0.64, 'max_drawdown_R': 22.76, 'longest_losing_streak': 6, 't_stat': -1.56, 'ci_level': 0.9996, 'ci_low': -0.83, 'ci_high': 0.311}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.