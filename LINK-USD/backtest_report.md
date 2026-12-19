# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LINK-USD. Long-only. Paper only.**

Data: LINK-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:21:03.477082+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 205 | -0.493 | [-0.769, -0.172] | -0.056 | FAILED_OOS |
| donchian_breakout | 78 | -0.132 | [-0.645, 0.401] | 0.04 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 48 | -0.885 | [-1.353, -0.294] | -0.114 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 28 | -0.559 | [-1.113, 0.101] | -0.101 | INSUFFICIENT_SAMPLE |
| range_bounce | 101 | -0.607 | [-0.89, -0.303] | -0.053 | FAILED_OOS |
| btc_lead | 3 | 0.001 | [-1.332, 1.075] | 0.1 | INSUFFICIENT_SAMPLE |
| support_bounce | 58 | -0.387 | [-0.979, 0.265] | -0.012 | INSUFFICIENT_SAMPLE |
| swing_breakout | 94 | -0.333 | [-0.738, 0.163] | -0.036 | INSUFFICIENT_SAMPLE |
| steady_scalper | 239 | -0.385 | [-0.532, -0.242] | -0.103 | FAILED_OOS |
| zone_rejection | 6 | -0.192 | [-1.405, 1.805] | 0.018 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 62 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 62, 'mean_difference_R': 0.025, 'ci_low': -0.201, 'ci_high': 0.266, 'atr_exp_R': -0.294, 'chart_exp_R': -0.268}

Baseline (1h trend, one trade a day) OOS: {'trades': 69, 'win_rate': 0.304, 'avg_win_R': 1.046, 'avg_loss_R': -1.414, 'gross_expectancy_R': -0.143, 'net_expectancy_R': -0.665, 'cost_per_trade_R': 0.522, 'total_net_R': -45.88, 'profit_factor': 0.32, 'max_drawdown_R': 45.18, 'longest_losing_streak': 8, 't_stat': -4.46, 'ci_level': 0.9996, 'ci_low': -1.095, 'ci_high': -0.206}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.