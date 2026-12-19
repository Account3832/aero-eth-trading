# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for DOGE-USD. Long-only. Paper only.**

Data: DOGE-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:20:39.962538+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 166 | -0.439 | [-0.773, -0.047] | -0.036 | FAILED_OOS |
| donchian_breakout | 71 | -0.254 | [-0.725, 0.337] | -0.001 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 32 | -0.467 | [-1.207, 0.426] | -0.01 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 30 | -0.381 | [-0.923, 0.168] | -0.026 | INSUFFICIENT_SAMPLE |
| range_bounce | 88 | -0.729 | [-1.082, -0.345] | -0.061 | INSUFFICIENT_SAMPLE |
| btc_lead | 6 | -0.59 | [-1.775, 0.767] | -0.019 | INSUFFICIENT_SAMPLE |
| support_bounce | 64 | -0.735 | [-1.264, -0.173] | -0.086 | INSUFFICIENT_SAMPLE |
| swing_breakout | 84 | -0.427 | [-0.905, 0.024] | -0.055 | INSUFFICIENT_SAMPLE |
| steady_scalper | 191 | -0.313 | [-0.462, -0.161] | -0.061 | FAILED_OOS |
| zone_rejection | 2 | 2.608 | [2.154, 3.063] | 1.161 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 47 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 47, 'mean_difference_R': 0.052, 'ci_low': -0.243, 'ci_high': 0.361, 'atr_exp_R': -0.485, 'chart_exp_R': -0.433}

Baseline (1h trend, one trade a day) OOS: {'trades': 55, 'win_rate': 0.473, 'avg_win_R': 0.985, 'avg_loss_R': -1.484, 'gross_expectancy_R': 0.262, 'net_expectancy_R': -0.317, 'cost_per_trade_R': 0.579, 'total_net_R': -17.44, 'profit_factor': 0.59, 'max_drawdown_R': 21.37, 'longest_losing_streak': 6, 't_stat': -1.75, 'ci_level': 0.9996, 'ci_low': -0.86, 'ci_high': 0.301}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.