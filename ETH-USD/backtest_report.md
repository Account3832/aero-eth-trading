# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ETH-USD. Long-only. Paper only.**

Data: ETH-USD 2024-10-18 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (793 days). Generated 2026-12-19 09:19:30.228192+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.03% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 224 | -0.592 | [-0.872, -0.311] | -0.029 | FAILED_OOS |
| donchian_breakout | 72 | -0.346 | [-0.821, 0.292] | -0.003 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 55 | -0.551 | [-1.123, 0.11] | 0.005 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 42 | -0.631 | [-1.123, -0.124] | -0.072 | INSUFFICIENT_SAMPLE |
| range_bounce | 94 | -0.527 | [-0.893, -0.183] | -0.003 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.158 | [-2.213, 0.995] | -0.066 | INSUFFICIENT_SAMPLE |
| support_bounce | 60 | -0.646 | [-1.096, -0.098] | -0.032 | INSUFFICIENT_SAMPLE |
| swing_breakout | 90 | -0.331 | [-0.732, 0.163] | 0.004 | INSUFFICIENT_SAMPLE |
| steady_scalper | 253 | -0.311 | [-0.459, -0.198] | -0.015 | FAILED_OOS |
| zone_rejection | 6 | -0.57 | [-1.392, 1.305] | -0.113 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 70 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 70, 'mean_difference_R': 0.091, 'ci_low': -0.118, 'ci_high': 0.33, 'atr_exp_R': -0.396, 'chart_exp_R': -0.304}

Baseline (1h trend, one trade a day) OOS: {'trades': 71, 'win_rate': 0.31, 'avg_win_R': 1.187, 'avg_loss_R': -1.531, 'gross_expectancy_R': -0.055, 'net_expectancy_R': -0.689, 'cost_per_trade_R': 0.634, 'total_net_R': -48.91, 'profit_factor': 0.35, 'max_drawdown_R': 52.57, 'longest_losing_streak': 8, 't_stat': -4.27, 'ci_level': 0.9996, 'ci_low': -1.173, 'ci_high': -0.07}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.