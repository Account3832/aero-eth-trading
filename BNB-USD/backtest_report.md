# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BNB-USD. Long-only. Paper only.**

Data: BNB-USD 2025-10-22 18:45:00+00:00 to 2027-01-02 10:00:00+00:00 (438 days). Generated 2027-01-02 10:30:46.595023+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 98 | -0.856 | [-1.256, -0.353] | -0.069 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 39 | -0.682 | [-1.245, -0.039] | -0.087 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 19 | -0.718 | [-1.652, 0.431] | -0.015 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 16 | -0.431 | [-1.138, 0.271] | 0.004 | INSUFFICIENT_SAMPLE |
| range_bounce | 58 | -1.06 | [-1.481, -0.641] | -0.07 | INSUFFICIENT_SAMPLE |
| btc_lead | 3 | -0.771 | [-1.789, 0.834] | -0.091 | INSUFFICIENT_SAMPLE |
| support_bounce | 28 | -1.062 | [-1.722, -0.072] | -0.092 | INSUFFICIENT_SAMPLE |
| swing_breakout | 41 | -0.62 | [-1.177, 0.01] | -0.061 | INSUFFICIENT_SAMPLE |
| steady_scalper | 108 | -0.575 | [-0.793, -0.299] | -0.09 | FAILED_OOS |
| zone_rejection | 1 | 1.463 | n/a | 0.894 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 38 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 38, 'mean_difference_R': -0.038, 'ci_low': -0.308, 'ci_high': 0.208, 'atr_exp_R': -0.853, 'chart_exp_R': -0.892}

Baseline (1h trend, one trade a day) OOS: {'trades': 33, 'win_rate': 0.242, 'avg_win_R': 0.873, 'avg_loss_R': -1.497, 'gross_expectancy_R': -0.066, 'net_expectancy_R': -0.923, 'cost_per_trade_R': 0.856, 'total_net_R': -30.44, 'profit_factor': 0.19, 'max_drawdown_R': 32.65, 'longest_losing_streak': 13, 't_stat': -4.34, 'ci_level': 0.9996, 'ci_low': -1.525, 'ci_high': -0.211}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.