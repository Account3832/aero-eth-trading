# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BNB-USD. Long-only. Paper only.**

Data: BNB-USD 2025-10-22 18:45:00+00:00 to 2026-12-19 09:00:00+00:00 (424 days). Generated 2026-12-19 09:20:03.434508+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 84 | -0.895 | [-1.344, -0.452] | -0.073 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 35 | -0.816 | [-1.36, -0.13] | -0.121 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 14 | -0.64 | [-1.818, 0.662] | 0.005 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 14 | -0.532 | [-1.395, 0.289] | -0.023 | INSUFFICIENT_SAMPLE |
| range_bounce | 59 | -1.097 | [-1.526, -0.6] | -0.071 | INSUFFICIENT_SAMPLE |
| btc_lead | 3 | -0.771 | [-1.789, 0.834] | -0.091 | INSUFFICIENT_SAMPLE |
| support_bounce | 26 | -1.123 | [-1.761, -0.329] | -0.101 | INSUFFICIENT_SAMPLE |
| swing_breakout | 36 | -0.706 | [-1.323, -0.12] | -0.083 | INSUFFICIENT_SAMPLE |
| steady_scalper | 92 | -0.607 | [-0.871, -0.392] | -0.096 | INSUFFICIENT_SAMPLE |
| zone_rejection | 1 | 1.463 | n/a | 0.894 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 34 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 34, 'mean_difference_R': -0.13, 'ci_low': -0.376, 'ci_high': 0.084, 'atr_exp_R': -0.922, 'chart_exp_R': -1.052}

Baseline (1h trend, one trade a day) OOS: {'trades': 28, 'win_rate': 0.286, 'avg_win_R': 0.898, 'avg_loss_R': -1.607, 'gross_expectancy_R': -0.02, 'net_expectancy_R': -0.891, 'cost_per_trade_R': 0.871, 'total_net_R': -24.96, 'profit_factor': 0.22, 'max_drawdown_R': 28.85, 'longest_losing_streak': 13, 't_stat': -3.58, 'ci_level': 0.9996, 'ci_low': -1.711, 'ci_high': -0.038}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.