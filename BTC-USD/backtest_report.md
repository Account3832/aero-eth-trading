# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BTC-USD. Long-only. Paper only.**

Data: BTC-USD 2024-10-18 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (800 days). Generated 2026-12-26 10:10:31.669293+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.02% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 215 | -0.691 | [-1.022, -0.387] | -0.017 | FAILED_OOS |
| donchian_breakout | 92 | -0.521 | [-0.994, -0.035] | -0.014 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 64 | -0.681 | [-1.221, -0.128] | 0.01 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 39 | -0.689 | [-1.103, -0.173] | -0.047 | INSUFFICIENT_SAMPLE |
| range_bounce | 81 | -0.852 | [-1.373, -0.377] | -0.007 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 73 | -0.884 | [-1.512, -0.318] | -0.011 | INSUFFICIENT_SAMPLE |
| swing_breakout | 96 | -0.534 | [-0.934, -0.077] | -0.018 | INSUFFICIENT_SAMPLE |
| steady_scalper | 260 | -0.472 | [-0.615, -0.339] | -0.034 | FAILED_OOS |
| zone_rejection | 6 | -1.414 | [-2.212, 0.171] | -0.107 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 75 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 75, 'mean_difference_R': -0.07, 'ci_low': -0.25, 'ci_high': 0.109, 'atr_exp_R': -0.691, 'chart_exp_R': -0.762}

Baseline (1h trend, one trade a day) OOS: {'trades': 75, 'win_rate': 0.28, 'avg_win_R': 1.091, 'avg_loss_R': -1.626, 'gross_expectancy_R': -0.07, 'net_expectancy_R': -0.865, 'cost_per_trade_R': 0.795, 'total_net_R': -64.9, 'profit_factor': 0.26, 'max_drawdown_R': 63.35, 'longest_losing_streak': 10, 't_stat': -5.5, 'ci_level': 0.9996, 'ci_low': -1.358, 'ci_high': -0.312}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.