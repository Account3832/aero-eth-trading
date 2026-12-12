# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ETH-USD. Long-only. Paper only.**

Data: ETH-USD 2024-10-18 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (785 days). Generated 2026-12-11 19:43:15.586116+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.03% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 216 | -0.627 | [-0.904, -0.296] | -0.035 | FAILED_OOS |
| donchian_breakout | 70 | -0.405 | [-0.939, 0.106] | -0.019 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 53 | -0.626 | [-1.163, -0.09] | -0.006 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 41 | -0.617 | [-1.112, -0.001] | -0.066 | INSUFFICIENT_SAMPLE |
| range_bounce | 93 | -0.572 | [-0.922, -0.202] | -0.007 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.158 | [-2.213, 0.995] | -0.066 | INSUFFICIENT_SAMPLE |
| support_bounce | 58 | -0.691 | [-1.143, -0.166] | -0.038 | INSUFFICIENT_SAMPLE |
| swing_breakout | 89 | -0.391 | [-0.851, 0.098] | -0.012 | INSUFFICIENT_SAMPLE |
| steady_scalper | 240 | -0.336 | [-0.458, -0.2] | -0.022 | FAILED_OOS |
| zone_rejection | 6 | -0.57 | [-1.392, 1.305] | -0.113 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 68 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 68, 'mean_difference_R': 0.083, 'ci_low': -0.149, 'ci_high': 0.319, 'atr_exp_R': -0.403, 'chart_exp_R': -0.32}

Baseline (1h trend, one trade a day) OOS: {'trades': 68, 'win_rate': 0.294, 'avg_win_R': 1.2, 'avg_loss_R': -1.533, 'gross_expectancy_R': -0.089, 'net_expectancy_R': -0.729, 'cost_per_trade_R': 0.64, 'total_net_R': -49.58, 'profit_factor': 0.33, 'max_drawdown_R': 51.25, 'longest_losing_streak': 8, 't_stat': -4.48, 'ci_level': 0.9996, 'ci_low': -1.264, 'ci_high': -0.158}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.