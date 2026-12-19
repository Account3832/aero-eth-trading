# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LTC-USD. Long-only. Paper only.**

Data: LTC-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:21:21.144054+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 191 | -0.544 | [-0.833, -0.27] | -0.064 | FAILED_OOS |
| donchian_breakout | 63 | -0.48 | [-0.952, 0.101] | -0.089 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 32 | -0.572 | [-1.264, 0.166] | -0.033 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 11 | -0.401 | [-1.315, 0.662] | -0.03 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.678 | [-1.06, -0.307] | -0.046 | FAILED_OOS |
| btc_lead | 14 | -0.578 | [-1.4, 0.358] | -0.037 | INSUFFICIENT_SAMPLE |
| support_bounce | 61 | -0.377 | [-0.947, 0.212] | 0.005 | INSUFFICIENT_SAMPLE |
| swing_breakout | 86 | -0.432 | [-0.885, 0.022] | -0.078 | INSUFFICIENT_SAMPLE |
| steady_scalper | 223 | -0.353 | [-0.496, -0.212] | -0.076 | FAILED_OOS |
| zone_rejection | 6 | -0.587 | [-1.637, 1.251] | -0.076 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 75 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 75, 'mean_difference_R': 0.065, 'ci_low': -0.182, 'ci_high': 0.32, 'atr_exp_R': -0.329, 'chart_exp_R': -0.264}

Baseline (1h trend, one trade a day) OOS: {'trades': 69, 'win_rate': 0.406, 'avg_win_R': 1.307, 'avg_loss_R': -1.521, 'gross_expectancy_R': 0.193, 'net_expectancy_R': -0.374, 'cost_per_trade_R': 0.567, 'total_net_R': -25.77, 'profit_factor': 0.59, 'max_drawdown_R': 29.59, 'longest_losing_streak': 9, 't_stat': -2.07, 'ci_level': 0.9996, 'ci_low': -0.93, 'ci_high': 0.289}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.