# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AVAX-USD. Long-only. Paper only.**

Data: AVAX-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:32:14.203035+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 50 | -0.181 | [-0.777, 0.471] | 0.038 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 23 | -0.286 | [-1.065, 0.571] | -0.046 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 14 | -0.337 | [-1.46, 1.15] | -0.002 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 19 | -0.71 | [-1.338, 0.14] | -0.157 | INSUFFICIENT_SAMPLE |
| range_bounce | 34 | -0.647 | [-1.209, -0.079] | -0.081 | INSUFFICIENT_SAMPLE |
| btc_lead | 1 | -0.701 | n/a | -0.203 | INSUFFICIENT_SAMPLE |
| support_bounce | 15 | -0.407 | [-1.358, 0.702] | -0.028 | INSUFFICIENT_SAMPLE |
| swing_breakout | 30 | -0.444 | [-1.049, 0.393] | -0.108 | INSUFFICIENT_SAMPLE |
| steady_scalper | 63 | -0.337 | [-0.604, -0.067] | -0.089 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 15 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 15, 'mean_difference_R': -0.575, 'ci_low': -0.938, 'ci_high': -0.225, 'atr_exp_R': -0.179, 'chart_exp_R': -0.753}

Baseline (1h trend, one trade a day) OOS: {'trades': 21, 'win_rate': 0.286, 'avg_win_R': 1.371, 'avg_loss_R': -1.436, 'gross_expectancy_R': -0.143, 'net_expectancy_R': -0.634, 'cost_per_trade_R': 0.49, 'total_net_R': -13.31, 'profit_factor': 0.38, 'max_drawdown_R': 14.18, 'longest_losing_streak': 6, 't_stat': -2.13, 'ci_level': 0.9996, 'ci_low': -1.387, 'ci_high': 0.44}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.