# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ETH-USD. Long-only. Paper only.**

Data: ETH-USD 2024-10-18 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (779 days). Generated 2026-12-05 12:05:09.960472+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.03% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 217 | -0.626 | [-0.906, -0.351] | -0.033 | FAILED_OOS |
| donchian_breakout | 68 | -0.462 | [-0.933, 0.091] | -0.031 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 54 | -0.613 | [-1.237, 0.024] | -0.004 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 40 | -0.663 | [-1.082, -0.19] | -0.078 | INSUFFICIENT_SAMPLE |
| range_bounce | 90 | -0.618 | [-1.06, -0.244] | -0.012 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.158 | [-2.213, 0.995] | -0.066 | INSUFFICIENT_SAMPLE |
| support_bounce | 57 | -0.653 | [-1.117, -0.089] | -0.029 | INSUFFICIENT_SAMPLE |
| swing_breakout | 89 | -0.407 | [-0.834, 0.02] | -0.015 | INSUFFICIENT_SAMPLE |
| steady_scalper | 241 | -0.338 | [-0.446, -0.217] | -0.021 | FAILED_OOS |
| zone_rejection | 6 | -0.57 | [-1.392, 1.305] | -0.113 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 67 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 67, 'mean_difference_R': 0.085, 'ci_low': -0.138, 'ci_high': 0.325, 'atr_exp_R': -0.391, 'chart_exp_R': -0.306}

Baseline (1h trend, one trade a day) OOS: {'trades': 68, 'win_rate': 0.309, 'avg_win_R': 1.221, 'avg_loss_R': -1.543, 'gross_expectancy_R': -0.04, 'net_expectancy_R': -0.689, 'cost_per_trade_R': 0.649, 'total_net_R': -46.87, 'profit_factor': 0.35, 'max_drawdown_R': 49.1, 'longest_losing_streak': 8, 't_stat': -4.14, 'ci_level': 0.9996, 'ci_low': -1.279, 'ci_high': -0.096}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.