# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for HYPE-USD. Long-only. Paper only.**

Data: HYPE-USD 2026-02-05 19:30:00+00:00 to 2026-12-05 11:45:00+00:00 (304 days). Generated 2026-12-05 12:06:28.663808+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.08% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 55 | -0.515 | [-1.062, -0.001] | -0.088 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 31 | -0.464 | [-1.089, 0.28] | -0.116 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 14 | -0.802 | [-1.556, 0.197] | -0.149 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 11 | -0.971 | [-1.348, -0.066] | -0.36 | INSUFFICIENT_SAMPLE |
| range_bounce | 48 | -0.655 | [-1.068, -0.244] | -0.125 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 19 | -0.799 | [-1.557, 0.16] | -0.155 | INSUFFICIENT_SAMPLE |
| swing_breakout | 32 | -0.499 | [-1.196, 0.162] | -0.119 | INSUFFICIENT_SAMPLE |
| steady_scalper | 67 | -0.391 | [-0.675, -0.142] | -0.133 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 14 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 14, 'mean_difference_R': 0.229, 'ci_low': -0.011, 'ci_high': 0.52, 'atr_exp_R': -0.504, 'chart_exp_R': -0.275}

Baseline (1h trend, one trade a day) OOS: {'trades': 23, 'win_rate': 0.087, 'avg_win_R': 1.312, 'avg_loss_R': -1.415, 'gross_expectancy_R': -0.67, 'net_expectancy_R': -1.178, 'cost_per_trade_R': 0.508, 'total_net_R': -27.09, 'profit_factor': 0.09, 'max_drawdown_R': 25.73, 'longest_losing_streak': 13, 't_stat': -6.8, 'ci_level': 0.9996, 'ci_low': -1.486, 'ci_high': -0.51}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.