# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AERO-USD. Long-only. Paper only.**

Data: AERO-USD 2024-10-18 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (785 days). Generated 2026-12-11 19:43:29.315275+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.1% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 201 | -0.265 | [-0.535, 0.025] | -0.036 | NOT_DEMONSTRATED |
| donchian_breakout | 83 | -0.276 | [-0.736, 0.219] | -0.101 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 38 | -0.537 | [-1.061, 0.193] | -0.109 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 20 | -0.319 | [-1.042, 0.591] | -0.046 | INSUFFICIENT_SAMPLE |
| range_bounce | 102 | -0.654 | [-1.023, -0.345] | -0.108 | FAILED_OOS |
| btc_lead | 7 | -0.514 | [-1.4, 1.088] | -0.193 | INSUFFICIENT_SAMPLE |
| support_bounce | 51 | -0.106 | [-0.68, 0.58] | 0.048 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.081 | [-0.564, 0.424] | 0.046 | INSUFFICIENT_SAMPLE |
| steady_scalper | 218 | -0.207 | [-0.368, -0.068] | -0.081 | FAILED_OOS |
| zone_rejection | 6 | -0.58 | [-1.311, 1.309] | -0.343 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 65 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 65, 'mean_difference_R': 0.036, 'ci_low': -0.226, 'ci_high': 0.297, 'atr_exp_R': -0.432, 'chart_exp_R': -0.396}

Baseline (1h trend, one trade a day) OOS: {'trades': 59, 'win_rate': 0.424, 'avg_win_R': 1.332, 'avg_loss_R': -1.286, 'gross_expectancy_R': 0.213, 'net_expectancy_R': -0.177, 'cost_per_trade_R': 0.389, 'total_net_R': -10.42, 'profit_factor': 0.76, 'max_drawdown_R': 17.21, 'longest_losing_streak': 6, 't_stat': -0.96, 'ci_level': 0.9996, 'ci_low': -0.714, 'ci_high': 0.384}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.