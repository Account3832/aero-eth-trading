# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BTC-USD. Long-only. Paper only.**

Data: BTC-USD 2024-10-18 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (779 days). Generated 2026-12-05 12:05:41.116895+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.02% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 197 | -0.783 | [-1.043, -0.485] | -0.025 | FAILED_OOS |
| donchian_breakout | 90 | -0.574 | [-0.965, -0.035] | -0.022 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 60 | -0.781 | [-1.357, -0.096] | 0.001 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 32 | -0.772 | [-1.306, -0.24] | -0.053 | INSUFFICIENT_SAMPLE |
| range_bounce | 78 | -0.927 | [-1.438, -0.487] | -0.01 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 67 | -0.96 | [-1.507, -0.264] | -0.012 | INSUFFICIENT_SAMPLE |
| swing_breakout | 98 | -0.605 | [-1.023, -0.13] | -0.033 | INSUFFICIENT_SAMPLE |
| steady_scalper | 233 | -0.515 | [-0.647, -0.352] | -0.037 | FAILED_OOS |
| zone_rejection | 6 | -1.414 | [-2.212, 0.171] | -0.107 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 68 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 68, 'mean_difference_R': -0.04, 'ci_low': -0.223, 'ci_high': 0.156, 'atr_exp_R': -0.833, 'chart_exp_R': -0.873}

Baseline (1h trend, one trade a day) OOS: {'trades': 70, 'win_rate': 0.271, 'avg_win_R': 1.012, 'avg_loss_R': -1.667, 'gross_expectancy_R': -0.103, 'net_expectancy_R': -0.94, 'cost_per_trade_R': 0.837, 'total_net_R': -65.8, 'profit_factor': 0.23, 'max_drawdown_R': 66.21, 'longest_losing_streak': 8, 't_stat': -5.91, 'ci_level': 0.9996, 'ci_low': -1.445, 'ci_high': -0.409}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.