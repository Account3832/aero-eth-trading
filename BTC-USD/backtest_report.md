# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BTC-USD. Long-only. Paper only.**

Data: BTC-USD 2024-10-18 00:00:00+00:00 to 2026-12-11 19:15:00+00:00 (785 days). Generated 2026-12-11 19:43:44.616621+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.02% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 200 | -0.766 | [-1.036, -0.429] | -0.026 | FAILED_OOS |
| donchian_breakout | 91 | -0.535 | [-0.974, -0.065] | -0.016 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 58 | -0.745 | [-1.472, -0.18] | 0.006 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 33 | -0.741 | [-1.209, -0.229] | -0.05 | INSUFFICIENT_SAMPLE |
| range_bounce | 79 | -0.906 | [-1.448, -0.431] | -0.009 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 70 | -0.963 | [-1.527, -0.437] | -0.017 | INSUFFICIENT_SAMPLE |
| swing_breakout | 97 | -0.57 | [-0.919, -0.209] | -0.027 | INSUFFICIENT_SAMPLE |
| steady_scalper | 237 | -0.502 | [-0.647, -0.353] | -0.037 | FAILED_OOS |
| zone_rejection | 6 | -1.414 | [-2.212, 0.171] | -0.107 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 71 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 71, 'mean_difference_R': -0.036, 'ci_low': -0.21, 'ci_high': 0.137, 'atr_exp_R': -0.797, 'chart_exp_R': -0.833}

Baseline (1h trend, one trade a day) OOS: {'trades': 71, 'win_rate': 0.268, 'avg_win_R': 1.096, 'avg_loss_R': -1.652, 'gross_expectancy_R': -0.102, 'net_expectancy_R': -0.917, 'cost_per_trade_R': 0.815, 'total_net_R': -65.09, 'profit_factor': 0.24, 'max_drawdown_R': 65.67, 'longest_losing_streak': 10, 't_stat': -5.7, 'ci_level': 0.9996, 'ci_low': -1.377, 'ci_high': -0.343}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.