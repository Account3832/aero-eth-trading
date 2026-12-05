# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BNB-USD. Long-only. Paper only.**

Data: BNB-USD 2025-10-22 18:45:00+00:00 to 2026-12-05 11:45:00+00:00 (410 days). Generated 2026-12-05 12:05:52.390649+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 85 | -0.905 | [-1.381, -0.474] | -0.069 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 37 | -0.86 | [-1.353, -0.198] | -0.121 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 15 | -0.464 | [-1.48, 0.903] | 0.03 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 16 | -0.428 | [-1.24, 0.297] | 0.001 | INSUFFICIENT_SAMPLE |
| range_bounce | 57 | -1.109 | [-1.524, -0.559] | -0.068 | INSUFFICIENT_SAMPLE |
| btc_lead | 5 | -0.32 | [-1.753, 0.77] | 0.035 | INSUFFICIENT_SAMPLE |
| support_bounce | 27 | -0.877 | [-1.571, 0.084] | -0.05 | INSUFFICIENT_SAMPLE |
| swing_breakout | 35 | -0.668 | [-1.261, -0.024] | -0.066 | INSUFFICIENT_SAMPLE |
| steady_scalper | 89 | -0.616 | [-0.859, -0.351] | -0.09 | INSUFFICIENT_SAMPLE |
| zone_rejection | 1 | 1.463 | n/a | 0.894 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 40 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 40, 'mean_difference_R': -0.072, 'ci_low': -0.324, 'ci_high': 0.161, 'atr_exp_R': -0.829, 'chart_exp_R': -0.901}

Baseline (1h trend, one trade a day) OOS: {'trades': 30, 'win_rate': 0.267, 'avg_win_R': 0.994, 'avg_loss_R': -1.602, 'gross_expectancy_R': -0.062, 'net_expectancy_R': -0.91, 'cost_per_trade_R': 0.848, 'total_net_R': -27.3, 'profit_factor': 0.23, 'max_drawdown_R': 28.85, 'longest_losing_streak': 13, 't_stat': -3.8, 'ci_level': 0.9996, 'ci_low': -1.581, 'ci_high': -0.072}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.