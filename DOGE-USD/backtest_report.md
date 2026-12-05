# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for DOGE-USD. Long-only. Paper only.**

Data: DOGE-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:06:38.210112+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 161 | -0.515 | [-0.822, -0.175] | -0.059 | FAILED_OOS |
| donchian_breakout | 64 | -0.321 | [-0.828, 0.277] | -0.026 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 35 | -0.568 | [-1.284, 0.256] | -0.032 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 30 | -0.392 | [-1.042, 0.16] | -0.026 | INSUFFICIENT_SAMPLE |
| range_bounce | 90 | -0.803 | [-1.157, -0.337] | -0.071 | INSUFFICIENT_SAMPLE |
| btc_lead | 6 | -0.59 | [-1.775, 0.767] | -0.019 | INSUFFICIENT_SAMPLE |
| support_bounce | 65 | -0.735 | [-1.164, -0.186] | -0.083 | INSUFFICIENT_SAMPLE |
| swing_breakout | 79 | -0.507 | [-0.947, -0.04] | -0.078 | INSUFFICIENT_SAMPLE |
| steady_scalper | 181 | -0.34 | [-0.507, -0.173] | -0.072 | FAILED_OOS |
| zone_rejection | 2 | 2.608 | [2.154, 3.063] | 1.161 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 47 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 47, 'mean_difference_R': 0.054, 'ci_low': -0.24, 'ci_high': 0.378, 'atr_exp_R': -0.487, 'chart_exp_R': -0.433}

Baseline (1h trend, one trade a day) OOS: {'trades': 55, 'win_rate': 0.509, 'avg_win_R': 0.958, 'avg_loss_R': -1.497, 'gross_expectancy_R': 0.346, 'net_expectancy_R': -0.247, 'cost_per_trade_R': 0.593, 'total_net_R': -13.6, 'profit_factor': 0.66, 'max_drawdown_R': 18.75, 'longest_losing_streak': 6, 't_stat': -1.37, 'ci_level': 0.9996, 'ci_low': -0.824, 'ci_high': 0.305}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.