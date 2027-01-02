# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for XRP-USD. Long-only. Paper only.**

Data: XRP-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:30:58.131357+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 185 | -0.509 | [-0.776, -0.182] | -0.057 | FAILED_OOS |
| donchian_breakout | 88 | -0.27 | [-0.743, 0.208] | -0.012 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 41 | -0.383 | [-1.151, 0.516] | 0.009 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 23 | -0.444 | [-1.117, 0.275] | -0.045 | INSUFFICIENT_SAMPLE |
| range_bounce | 105 | -0.729 | [-1.063, -0.403] | -0.045 | FAILED_OOS |
| btc_lead | 5 | -0.834 | [-2.533, 0.485] | -0.011 | INSUFFICIENT_SAMPLE |
| support_bounce | 57 | -0.304 | [-0.982, 0.443] | 0.024 | INSUFFICIENT_SAMPLE |
| swing_breakout | 95 | -0.343 | [-0.802, 0.099] | -0.03 | INSUFFICIENT_SAMPLE |
| steady_scalper | 212 | -0.322 | [-0.471, -0.193] | -0.068 | FAILED_OOS |
| zone_rejection | 6 | -1.259 | [-1.354, -1.125] | -0.508 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 63 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 63, 'mean_difference_R': 0.052, 'ci_low': -0.131, 'ci_high': 0.247, 'atr_exp_R': -0.527, 'chart_exp_R': -0.475}

Baseline (1h trend, one trade a day) OOS: {'trades': 59, 'win_rate': 0.424, 'avg_win_R': 1.288, 'avg_loss_R': -1.42, 'gross_expectancy_R': 0.254, 'net_expectancy_R': -0.272, 'cost_per_trade_R': 0.526, 'total_net_R': -16.07, 'profit_factor': 0.67, 'max_drawdown_R': 22.6, 'longest_losing_streak': 10, 't_stat': -1.46, 'ci_level': 0.9996, 'ci_low': -0.93, 'ci_high': 0.39}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.