# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for HYPE-USD. Long-only. Paper only.**

Data: HYPE-USD 2026-02-05 19:30:00+00:00 to 2026-12-19 09:00:00+00:00 (318 days). Generated 2026-12-19 09:20:32.344135+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.08% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 66 | -0.479 | [-0.925, 0.025] | -0.096 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 30 | -0.359 | [-1.064, 0.469] | -0.073 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 14 | -0.929 | [-1.573, -0.006] | -0.206 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 12 | -0.997 | [-1.332, -0.262] | -0.374 | INSUFFICIENT_SAMPLE |
| range_bounce | 49 | -0.613 | [-0.996, -0.115] | -0.117 | INSUFFICIENT_SAMPLE |
| btc_lead | 3 | -0.962 | [-1.214, -0.473] | -0.471 | INSUFFICIENT_SAMPLE |
| support_bounce | 21 | -0.995 | [-1.488, -0.113] | -0.219 | INSUFFICIENT_SAMPLE |
| swing_breakout | 30 | -0.453 | [-1.166, 0.483] | -0.112 | INSUFFICIENT_SAMPLE |
| steady_scalper | 79 | -0.338 | [-0.583, -0.109] | -0.121 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 17 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 17, 'mean_difference_R': 0.051, 'ci_low': -0.197, 'ci_high': 0.281, 'atr_exp_R': -0.224, 'chart_exp_R': -0.173}

Baseline (1h trend, one trade a day) OOS: {'trades': 26, 'win_rate': 0.231, 'avg_win_R': 1.173, 'avg_loss_R': -1.393, 'gross_expectancy_R': -0.338, 'net_expectancy_R': -0.801, 'cost_per_trade_R': 0.462, 'total_net_R': -20.82, 'profit_factor': 0.25, 'max_drawdown_R': 19.93, 'longest_losing_streak': 9, 't_stat': -3.52, 'ci_level': 0.9996, 'ci_low': -1.394, 'ci_high': -0.02}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.