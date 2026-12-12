# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for SOL-USD. Long-only. Paper only.**

Data: SOL-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:44:19.727583+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 197 | -0.523 | [-0.8, -0.2] | -0.052 | FAILED_OOS |
| donchian_breakout | 77 | -0.256 | [-0.788, 0.255] | -0.003 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 57 | -0.607 | [-1.136, -0.033] | -0.046 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 39 | -0.661 | [-1.061, -0.238] | -0.128 | INSUFFICIENT_SAMPLE |
| range_bounce | 97 | -0.66 | [-1.0, -0.303] | -0.042 | INSUFFICIENT_SAMPLE |
| btc_lead | 7 | -0.899 | [-2.043, 0.176] | -0.103 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.607 | [-1.167, 0.048] | -0.062 | INSUFFICIENT_SAMPLE |
| swing_breakout | 86 | -0.344 | [-0.797, 0.124] | -0.035 | INSUFFICIENT_SAMPLE |
| steady_scalper | 224 | -0.405 | [-0.527, -0.261] | -0.097 | FAILED_OOS |
| zone_rejection | 3 | -0.437 | [-1.253, 0.894] | -0.089 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 69 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 69, 'mean_difference_R': 0.1, 'ci_low': -0.133, 'ci_high': 0.331, 'atr_exp_R': -0.731, 'chart_exp_R': -0.631}

Baseline (1h trend, one trade a day) OOS: {'trades': 71, 'win_rate': 0.394, 'avg_win_R': 0.971, 'avg_loss_R': -1.498, 'gross_expectancy_R': 0.039, 'net_expectancy_R': -0.524, 'cost_per_trade_R': 0.564, 'total_net_R': -37.23, 'profit_factor': 0.42, 'max_drawdown_R': 40.92, 'longest_losing_streak': 7, 't_stat': -3.37, 'ci_level': 0.9996, 'ci_low': -1.023, 'ci_high': -0.011}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.