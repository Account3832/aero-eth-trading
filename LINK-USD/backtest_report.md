# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LINK-USD. Long-only. Paper only.**

Data: LINK-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:32:03.344033+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 212 | -0.508 | [-0.744, -0.202] | -0.06 | FAILED_OOS |
| donchian_breakout | 80 | -0.174 | [-0.694, 0.324] | 0.021 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 42 | -0.829 | [-1.335, -0.163] | -0.091 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 27 | -0.633 | [-1.125, -0.022] | -0.125 | INSUFFICIENT_SAMPLE |
| range_bounce | 108 | -0.573 | [-0.972, -0.243] | -0.047 | FAILED_OOS |
| btc_lead | 4 | 0.16 | [-1.332, 1.075] | 0.151 | INSUFFICIENT_SAMPLE |
| support_bounce | 56 | -0.352 | [-0.901, 0.354] | -0.002 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.3 | [-0.702, 0.172] | -0.024 | INSUFFICIENT_SAMPLE |
| steady_scalper | 245 | -0.383 | [-0.514, -0.227] | -0.102 | FAILED_OOS |
| zone_rejection | 6 | -0.192 | [-1.405, 1.805] | 0.018 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.061, 'ci_low': -0.179, 'ci_high': 0.295, 'atr_exp_R': -0.311, 'chart_exp_R': -0.25}

Baseline (1h trend, one trade a day) OOS: {'trades': 70, 'win_rate': 0.3, 'avg_win_R': 1.125, 'avg_loss_R': -1.407, 'gross_expectancy_R': -0.125, 'net_expectancy_R': -0.647, 'cost_per_trade_R': 0.522, 'total_net_R': -45.32, 'profit_factor': 0.34, 'max_drawdown_R': 48.18, 'longest_losing_streak': 8, 't_stat': -4.3, 'ci_level': 0.9996, 'ci_low': -1.065, 'ci_high': -0.215}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.