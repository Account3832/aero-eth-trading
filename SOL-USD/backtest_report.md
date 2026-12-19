# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for SOL-USD. Long-only. Paper only.**

Data: SOL-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:20:24.557366+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 196 | -0.479 | [-0.773, -0.138] | -0.043 | FAILED_OOS |
| donchian_breakout | 79 | -0.239 | [-0.687, 0.225] | 0.004 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 57 | -0.607 | [-1.136, -0.033] | -0.046 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 39 | -0.654 | [-1.037, -0.238] | -0.13 | INSUFFICIENT_SAMPLE |
| range_bounce | 98 | -0.638 | [-0.998, -0.225] | -0.04 | INSUFFICIENT_SAMPLE |
| btc_lead | 7 | -0.899 | [-2.043, 0.176] | -0.103 | INSUFFICIENT_SAMPLE |
| support_bounce | 55 | -0.622 | [-1.18, 0.061] | -0.066 | INSUFFICIENT_SAMPLE |
| swing_breakout | 88 | -0.307 | [-0.718, 0.184] | -0.022 | INSUFFICIENT_SAMPLE |
| steady_scalper | 228 | -0.385 | [-0.542, -0.239] | -0.091 | FAILED_OOS |
| zone_rejection | 3 | -0.437 | [-1.253, 0.894] | -0.089 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 70 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 70, 'mean_difference_R': 0.096, 'ci_low': -0.154, 'ci_high': 0.332, 'atr_exp_R': -0.701, 'chart_exp_R': -0.605}

Baseline (1h trend, one trade a day) OOS: {'trades': 72, 'win_rate': 0.389, 'avg_win_R': 0.971, 'avg_loss_R': -1.496, 'gross_expectancy_R': 0.026, 'net_expectancy_R': -0.536, 'cost_per_trade_R': 0.562, 'total_net_R': -38.62, 'profit_factor': 0.41, 'max_drawdown_R': 40.92, 'longest_losing_streak': 7, 't_stat': -3.48, 'ci_level': 0.9996, 'ci_low': -1.008, 'ci_high': 0.012}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.