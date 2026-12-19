# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ADA-USD. Long-only. Paper only.**

Data: ADA-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:20:51.662878+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 173 | -0.331 | [-0.614, 0.015] | -0.052 | NOT_DEMONSTRATED |
| donchian_breakout | 74 | -0.358 | [-0.798, 0.163] | -0.13 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 30 | -0.929 | [-1.337, -0.301] | -0.248 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 18 | -0.569 | [-1.264, 0.227] | -0.156 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.502 | [-0.817, -0.162] | -0.046 | FAILED_OOS |
| btc_lead | 9 | -0.168 | [-1.153, 0.762] | 0.054 | INSUFFICIENT_SAMPLE |
| support_bounce | 46 | -0.573 | [-1.166, -0.06] | -0.109 | INSUFFICIENT_SAMPLE |
| swing_breakout | 101 | -0.553 | [-0.905, -0.161] | -0.221 | FAILED_OOS |
| steady_scalper | 197 | -0.217 | [-0.41, -0.075] | -0.067 | FAILED_OOS |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 79 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 79, 'mean_difference_R': 0.193, 'ci_low': -0.002, 'ci_high': 0.423, 'atr_exp_R': -0.258, 'chart_exp_R': -0.065}

Baseline (1h trend, one trade a day) OOS: {'trades': 57, 'win_rate': 0.386, 'avg_win_R': 1.198, 'avg_loss_R': -1.341, 'gross_expectancy_R': 0.016, 'net_expectancy_R': -0.361, 'cost_per_trade_R': 0.377, 'total_net_R': -20.58, 'profit_factor': 0.56, 'max_drawdown_R': 23.77, 'longest_losing_streak': 12, 't_stat': -2.06, 'ci_level': 0.9996, 'ci_low': -0.947, 'ci_high': 0.182}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.