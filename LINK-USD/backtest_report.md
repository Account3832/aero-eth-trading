# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LINK-USD. Long-only. Paper only.**

Data: LINK-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:07:07.927593+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 202 | -0.509 | [-0.783, -0.235] | -0.058 | FAILED_OOS |
| donchian_breakout | 76 | -0.19 | [-0.7, 0.377] | 0.016 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 50 | -0.878 | [-1.312, -0.315] | -0.11 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 28 | -0.562 | [-1.106, 0.177] | -0.1 | INSUFFICIENT_SAMPLE |
| range_bounce | 96 | -0.588 | [-0.958, -0.27] | -0.044 | INSUFFICIENT_SAMPLE |
| btc_lead | 3 | 0.001 | [-1.332, 1.075] | 0.1 | INSUFFICIENT_SAMPLE |
| support_bounce | 59 | -0.436 | [-0.984, 0.107] | -0.024 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.302 | [-0.714, 0.136] | -0.021 | INSUFFICIENT_SAMPLE |
| steady_scalper | 236 | -0.391 | [-0.532, -0.239] | -0.103 | FAILED_OOS |
| zone_rejection | 6 | -0.192 | [-1.405, 1.805] | 0.018 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 63 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 63, 'mean_difference_R': 0.001, 'ci_low': -0.235, 'ci_high': 0.227, 'atr_exp_R': -0.286, 'chart_exp_R': -0.285}

Baseline (1h trend, one trade a day) OOS: {'trades': 70, 'win_rate': 0.329, 'avg_win_R': 1.0, 'avg_loss_R': -1.415, 'gross_expectancy_R': -0.094, 'net_expectancy_R': -0.621, 'cost_per_trade_R': 0.528, 'total_net_R': -43.49, 'profit_factor': 0.35, 'max_drawdown_R': 46.5, 'longest_losing_streak': 8, 't_stat': -4.2, 'ci_level': 0.9996, 'ci_low': -1.084, 'ci_high': -0.119}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.