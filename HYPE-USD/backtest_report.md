# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for HYPE-USD. Long-only. Paper only.**

Data: HYPE-USD 2026-02-05 19:30:00+00:00 to 2026-12-26 09:45:00+00:00 (325 days). Generated 2026-12-26 10:11:32.339743+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.08% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 67 | -0.6 | [-1.015, -0.09] | -0.154 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 26 | -0.27 | [-0.941, 0.669] | -0.053 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 15 | -0.778 | [-1.413, 0.138] | -0.181 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 13 | -0.882 | [-1.323, -0.152] | -0.303 | INSUFFICIENT_SAMPLE |
| range_bounce | 54 | -0.621 | [-1.062, -0.201] | -0.118 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.053 | [-1.327, -0.473] | -0.47 | INSUFFICIENT_SAMPLE |
| support_bounce | 20 | -0.886 | [-1.455, 0.154] | -0.196 | INSUFFICIENT_SAMPLE |
| swing_breakout | 29 | -0.423 | [-1.064, 0.466] | -0.128 | INSUFFICIENT_SAMPLE |
| steady_scalper | 75 | -0.319 | [-0.562, -0.066] | -0.123 | INSUFFICIENT_SAMPLE |
| zone_rejection | 1 | -1.296 | n/a | -0.512 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 16 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 16, 'mean_difference_R': 0.084, 'ci_low': -0.171, 'ci_high': 0.322, 'atr_exp_R': -0.468, 'chart_exp_R': -0.384}

Baseline (1h trend, one trade a day) OOS: {'trades': 26, 'win_rate': 0.269, 'avg_win_R': 1.065, 'avg_loss_R': -1.384, 'gross_expectancy_R': -0.273, 'net_expectancy_R': -0.725, 'cost_per_trade_R': 0.452, 'total_net_R': -18.85, 'profit_factor': 0.28, 'max_drawdown_R': 17.36, 'longest_losing_streak': 6, 't_stat': -3.16, 'ci_level': 0.9996, 'ci_low': -1.312, 'ci_high': 0.062}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.