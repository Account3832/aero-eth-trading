# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AERO-USD. Long-only. Paper only.**

Data: AERO-USD 2024-10-18 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (793 days). Generated 2026-12-19 09:19:41.717084+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.1% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 210 | -0.224 | [-0.503, 0.09] | -0.016 | NOT_DEMONSTRATED |
| donchian_breakout | 87 | -0.261 | [-0.758, 0.231] | -0.089 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 43 | -0.519 | [-1.126, 0.186] | -0.103 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 19 | -0.258 | [-0.995, 0.593] | -0.021 | INSUFFICIENT_SAMPLE |
| range_bounce | 97 | -0.634 | [-0.955, -0.24] | -0.102 | INSUFFICIENT_SAMPLE |
| btc_lead | 7 | -0.514 | [-1.4, 1.088] | -0.193 | INSUFFICIENT_SAMPLE |
| support_bounce | 53 | -0.111 | [-0.757, 0.514] | 0.046 | INSUFFICIENT_SAMPLE |
| swing_breakout | 99 | -0.09 | [-0.499, 0.475] | 0.04 | INSUFFICIENT_SAMPLE |
| steady_scalper | 233 | -0.195 | [-0.331, -0.042] | -0.071 | FAILED_OOS |
| zone_rejection | 6 | -0.58 | [-1.311, 1.309] | -0.343 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 70 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 70, 'mean_difference_R': 0.027, 'ci_low': -0.223, 'ci_high': 0.263, 'atr_exp_R': -0.385, 'chart_exp_R': -0.358}

Baseline (1h trend, one trade a day) OOS: {'trades': 63, 'win_rate': 0.413, 'avg_win_R': 1.333, 'avg_loss_R': -1.295, 'gross_expectancy_R': 0.186, 'net_expectancy_R': -0.211, 'cost_per_trade_R': 0.397, 'total_net_R': -13.27, 'profit_factor': 0.72, 'max_drawdown_R': 19.52, 'longest_losing_streak': 6, 't_stat': -1.19, 'ci_level': 0.9996, 'ci_low': -0.769, 'ci_high': 0.438}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.