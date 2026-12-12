# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AVAX-USD. Long-only. Paper only.**

Data: AVAX-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:45:15.419626+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 28 | -0.478 | [-1.041, 0.217] | -0.078 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 14 | -0.365 | [-1.168, 0.885] | -0.113 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 6 | 0.022 | [-1.47, 1.989] | 0.107 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 13 | -0.36 | [-1.174, 0.608] | -0.056 | INSUFFICIENT_SAMPLE |
| range_bounce | 28 | -0.526 | [-1.19, 0.153] | -0.049 | INSUFFICIENT_SAMPLE |
| btc_lead | 1 | -0.701 | n/a | -0.203 | INSUFFICIENT_SAMPLE |
| support_bounce | 9 | -0.733 | [-1.499, 0.658] | -0.149 | INSUFFICIENT_SAMPLE |
| swing_breakout | 18 | -0.629 | [-1.189, 0.2] | -0.225 | INSUFFICIENT_SAMPLE |
| steady_scalper | 37 | -0.355 | [-0.725, -0.028] | -0.114 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 13 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 13, 'mean_difference_R': -0.609, 'ci_low': -1.02, 'ci_high': -0.198, 'atr_exp_R': -0.132, 'chart_exp_R': -0.741}

Baseline (1h trend, one trade a day) OOS: {'trades': 13, 'win_rate': 0.308, 'avg_win_R': 1.137, 'avg_loss_R': -1.427, 'gross_expectancy_R': -0.173, 'net_expectancy_R': -0.638, 'cost_per_trade_R': 0.465, 'total_net_R': -8.29, 'profit_factor': 0.35, 'max_drawdown_R': 9.33, 'longest_losing_streak': 6, 't_stat': -1.74, 'ci_level': 0.9996, 'ci_low': -1.472, 'ci_high': 0.677}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.