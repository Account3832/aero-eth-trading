# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AVAX-USD. Long-only. Paper only.**

Data: AVAX-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:07:18.495899+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 22 | -0.567 | [-1.183, 0.254] | -0.105 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 11 | -0.46 | [-1.265, 1.05] | -0.162 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 5 | -0.365 | [-1.472, 1.716] | -0.019 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 13 | -0.36 | [-1.174, 0.608] | -0.056 | INSUFFICIENT_SAMPLE |
| range_bounce | 21 | -0.559 | [-1.219, 0.336] | -0.056 | INSUFFICIENT_SAMPLE |
| btc_lead | 1 | -0.701 | n/a | -0.203 | INSUFFICIENT_SAMPLE |
| support_bounce | 8 | -0.907 | [-1.504, 0.754] | -0.2 | INSUFFICIENT_SAMPLE |
| swing_breakout | 15 | -0.668 | [-1.245, 0.409] | -0.234 | INSUFFICIENT_SAMPLE |
| steady_scalper | 30 | -0.366 | [-0.789, -0.004] | -0.115 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 13 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 13, 'mean_difference_R': -0.609, 'ci_low': -1.02, 'ci_high': -0.198, 'atr_exp_R': -0.132, 'chart_exp_R': -0.741}

Baseline (1h trend, one trade a day) OOS: {'trades': 10, 'win_rate': 0.3, 'avg_win_R': 0.872, 'avg_loss_R': -1.455, 'gross_expectancy_R': -0.271, 'net_expectancy_R': -0.757, 'cost_per_trade_R': 0.486, 'total_net_R': -7.57, 'profit_factor': 0.26, 'max_drawdown_R': 6.67, 'longest_losing_streak': 4, 't_stat': -1.97, 'ci_level': 0.9996, 'ci_low': -1.51, 'ci_high': 0.596}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.