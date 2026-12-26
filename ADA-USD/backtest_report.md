# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ADA-USD. Long-only. Paper only.**

Data: ADA-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:12:03.287239+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 177 | -0.35 | [-0.626, -0.024] | -0.058 | FAILED_OOS |
| donchian_breakout | 74 | -0.271 | [-0.711, 0.312] | -0.072 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 33 | -0.814 | [-1.354, -0.23] | -0.203 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 20 | -0.573 | [-1.202, 0.238] | -0.135 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.493 | [-0.798, -0.111] | -0.043 | FAILED_OOS |
| btc_lead | 9 | -0.168 | [-1.153, 0.762] | 0.054 | INSUFFICIENT_SAMPLE |
| support_bounce | 46 | -0.573 | [-1.166, -0.06] | -0.109 | INSUFFICIENT_SAMPLE |
| swing_breakout | 99 | -0.509 | [-0.914, -0.136] | -0.191 | INSUFFICIENT_SAMPLE |
| steady_scalper | 200 | -0.225 | [-0.384, -0.072] | -0.07 | FAILED_OOS |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 76 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 76, 'mean_difference_R': 0.201, 'ci_low': -0.001, 'ci_high': 0.434, 'atr_exp_R': -0.246, 'chart_exp_R': -0.046}

Baseline (1h trend, one trade a day) OOS: {'trades': 59, 'win_rate': 0.373, 'avg_win_R': 1.198, 'avg_loss_R': -1.348, 'gross_expectancy_R': -0.015, 'net_expectancy_R': -0.399, 'cost_per_trade_R': 0.384, 'total_net_R': -23.53, 'profit_factor': 0.53, 'max_drawdown_R': 27.47, 'longest_losing_streak': 12, 't_stat': -2.33, 'ci_level': 0.9996, 'ci_low': -0.935, 'ci_high': 0.14}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.