# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for DOGE-USD. Long-only. Paper only.**

Data: DOGE-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:44:38.079485+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 161 | -0.514 | [-0.801, -0.179] | -0.059 | FAILED_OOS |
| donchian_breakout | 67 | -0.261 | [-0.798, 0.328] | -0.004 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 33 | -0.503 | [-1.288, 0.461] | -0.018 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 30 | -0.392 | [-1.042, 0.16] | -0.026 | INSUFFICIENT_SAMPLE |
| range_bounce | 91 | -0.759 | [-1.075, -0.348] | -0.064 | INSUFFICIENT_SAMPLE |
| btc_lead | 6 | -0.59 | [-1.775, 0.767] | -0.019 | INSUFFICIENT_SAMPLE |
| support_bounce | 64 | -0.737 | [-1.254, -0.22] | -0.086 | INSUFFICIENT_SAMPLE |
| swing_breakout | 82 | -0.458 | [-0.862, 0.019] | -0.065 | INSUFFICIENT_SAMPLE |
| steady_scalper | 182 | -0.335 | [-0.49, -0.184] | -0.07 | FAILED_OOS |
| zone_rejection | 2 | 2.608 | [2.154, 3.063] | 1.161 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 46 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 46, 'mean_difference_R': 0.049, 'ci_low': -0.257, 'ci_high': 0.375, 'atr_exp_R': -0.463, 'chart_exp_R': -0.413}

Baseline (1h trend, one trade a day) OOS: {'trades': 55, 'win_rate': 0.491, 'avg_win_R': 0.987, 'avg_loss_R': -1.488, 'gross_expectancy_R': 0.312, 'net_expectancy_R': -0.273, 'cost_per_trade_R': 0.586, 'total_net_R': -15.03, 'profit_factor': 0.64, 'max_drawdown_R': 20.01, 'longest_losing_streak': 6, 't_stat': -1.51, 'ci_level': 0.9996, 'ci_low': -0.82, 'ci_high': 0.289}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.