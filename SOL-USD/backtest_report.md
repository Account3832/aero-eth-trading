# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for SOL-USD. Long-only. Paper only.**

Data: SOL-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:06:18.725787+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 194 | -0.527 | [-0.786, -0.223] | -0.051 | FAILED_OOS |
| donchian_breakout | 76 | -0.267 | [-0.743, 0.218] | -0.006 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 57 | -0.607 | [-1.136, -0.033] | -0.046 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 39 | -0.735 | [-1.233, -0.292] | -0.146 | INSUFFICIENT_SAMPLE |
| range_bounce | 101 | -0.745 | [-1.115, -0.342] | -0.059 | FAILED_OOS |
| btc_lead | 7 | -0.899 | [-2.043, 0.176] | -0.103 | INSUFFICIENT_SAMPLE |
| support_bounce | 52 | -0.614 | [-1.202, 0.051] | -0.06 | INSUFFICIENT_SAMPLE |
| swing_breakout | 85 | -0.356 | [-0.872, 0.095] | -0.039 | INSUFFICIENT_SAMPLE |
| steady_scalper | 221 | -0.409 | [-0.544, -0.274] | -0.095 | FAILED_OOS |
| zone_rejection | 3 | -0.437 | [-1.253, 0.894] | -0.089 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 69 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 69, 'mean_difference_R': 0.1, 'ci_low': -0.133, 'ci_high': 0.331, 'atr_exp_R': -0.731, 'chart_exp_R': -0.631}

Baseline (1h trend, one trade a day) OOS: {'trades': 70, 'win_rate': 0.4, 'avg_win_R': 0.923, 'avg_loss_R': -1.505, 'gross_expectancy_R': 0.04, 'net_expectancy_R': -0.534, 'cost_per_trade_R': 0.574, 'total_net_R': -37.35, 'profit_factor': 0.41, 'max_drawdown_R': 39.68, 'longest_losing_streak': 7, 't_stat': -3.46, 'ci_level': 0.9996, 'ci_low': -1.008, 'ci_high': 0.019}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.