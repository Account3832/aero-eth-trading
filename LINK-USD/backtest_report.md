# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LINK-USD. Long-only. Paper only.**

Data: LINK-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:45:05.626298+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 199 | -0.511 | [-0.779, -0.208] | -0.059 | FAILED_OOS |
| donchian_breakout | 75 | -0.172 | [-0.668, 0.343] | 0.023 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 48 | -0.885 | [-1.353, -0.294] | -0.114 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 28 | -0.562 | [-1.106, 0.177] | -0.1 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.597 | [-0.94, -0.273] | -0.049 | FAILED_OOS |
| btc_lead | 3 | 0.001 | [-1.332, 1.075] | 0.1 | INSUFFICIENT_SAMPLE |
| support_bounce | 57 | -0.472 | [-1.034, 0.188] | -0.034 | INSUFFICIENT_SAMPLE |
| swing_breakout | 92 | -0.314 | [-0.728, 0.169] | -0.027 | INSUFFICIENT_SAMPLE |
| steady_scalper | 233 | -0.393 | [-0.528, -0.235] | -0.105 | FAILED_OOS |
| zone_rejection | 6 | -0.192 | [-1.405, 1.805] | 0.018 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.025, 'ci_low': -0.201, 'ci_high': 0.266, 'atr_exp_R': -0.294, 'chart_exp_R': -0.268}

Baseline (1h trend, one trade a day) OOS: {'trades': 68, 'win_rate': 0.309, 'avg_win_R': 1.028, 'avg_loss_R': -1.415, 'gross_expectancy_R': -0.132, 'net_expectancy_R': -0.66, 'cost_per_trade_R': 0.528, 'total_net_R': -44.9, 'profit_factor': 0.32, 'max_drawdown_R': 46.5, 'longest_losing_streak': 8, 't_stat': -4.42, 'ci_level': 0.9996, 'ci_low': -1.133, 'ci_high': -0.217}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.