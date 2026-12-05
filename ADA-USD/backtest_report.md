# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ADA-USD. Long-only. Paper only.**

Data: ADA-USD 2024-10-20 00:00:00+00:00 to 2026-12-05 11:45:00+00:00 (777 days). Generated 2026-12-05 12:06:53.088731+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 167 | -0.392 | [-0.696, -0.078] | -0.074 | FAILED_OOS |
| donchian_breakout | 69 | -0.37 | [-0.859, 0.157] | -0.139 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 31 | -0.896 | [-1.307, -0.252] | -0.224 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 19 | -0.712 | [-1.302, 0.056] | -0.194 | INSUFFICIENT_SAMPLE |
| range_bounce | 97 | -0.556 | [-0.844, -0.256] | -0.062 | INSUFFICIENT_SAMPLE |
| btc_lead | 9 | -0.168 | [-1.153, 0.762] | 0.054 | INSUFFICIENT_SAMPLE |
| support_bounce | 44 | -0.537 | [-1.075, 0.099] | -0.086 | INSUFFICIENT_SAMPLE |
| swing_breakout | 96 | -0.556 | [-0.953, -0.062] | -0.221 | INSUFFICIENT_SAMPLE |
| steady_scalper | 190 | -0.224 | [-0.364, -0.059] | -0.067 | FAILED_OOS |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 79 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 79, 'mean_difference_R': 0.193, 'ci_low': -0.002, 'ci_high': 0.423, 'atr_exp_R': -0.258, 'chart_exp_R': -0.065}

Baseline (1h trend, one trade a day) OOS: {'trades': 57, 'win_rate': 0.404, 'avg_win_R': 1.177, 'avg_loss_R': -1.35, 'gross_expectancy_R': 0.063, 'net_expectancy_R': -0.331, 'cost_per_trade_R': 0.393, 'total_net_R': -18.84, 'profit_factor': 0.59, 'max_drawdown_R': 21.12, 'longest_losing_streak': 10, 't_stat': -1.88, 'ci_level': 0.9996, 'ci_low': -0.893, 'ci_high': 0.286}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.