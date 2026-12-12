# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ADA-USD. Long-only. Paper only.**

Data: ADA-USD 2024-10-20 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (783 days). Generated 2026-12-11 19:44:51.917521+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 169 | -0.397 | [-0.732, -0.081] | -0.079 | FAILED_OOS |
| donchian_breakout | 73 | -0.39 | [-0.858, 0.146] | -0.153 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 30 | -0.929 | [-1.337, -0.301] | -0.248 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 18 | -0.665 | [-1.26, 0.176] | -0.188 | INSUFFICIENT_SAMPLE |
| range_bounce | 96 | -0.534 | [-0.852, -0.246] | -0.056 | INSUFFICIENT_SAMPLE |
| btc_lead | 9 | -0.168 | [-1.153, 0.762] | 0.054 | INSUFFICIENT_SAMPLE |
| support_bounce | 46 | -0.576 | [-1.141, 0.073] | -0.108 | INSUFFICIENT_SAMPLE |
| swing_breakout | 101 | -0.553 | [-0.905, -0.161] | -0.221 | FAILED_OOS |
| steady_scalper | 191 | -0.232 | [-0.402, -0.071] | -0.077 | FAILED_OOS |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 79 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 79, 'mean_difference_R': 0.193, 'ci_low': -0.002, 'ci_high': 0.423, 'atr_exp_R': -0.258, 'chart_exp_R': -0.065}

Baseline (1h trend, one trade a day) OOS: {'trades': 57, 'win_rate': 0.368, 'avg_win_R': 1.232, 'avg_loss_R': -1.349, 'gross_expectancy_R': -0.013, 'net_expectancy_R': -0.398, 'cost_per_trade_R': 0.385, 'total_net_R': -22.7, 'profit_factor': 0.53, 'max_drawdown_R': 23.77, 'longest_losing_streak': 12, 't_stat': -2.26, 'ci_level': 0.9996, 'ci_low': -0.969, 'ci_high': 0.111}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.