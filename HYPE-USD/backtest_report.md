# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for HYPE-USD. Long-only. Paper only.**

Data: HYPE-USD 2026-02-05 19:30:00+00:00 to 2026-12-11 19:15:00+00:00 (310 days). Generated 2026-12-11 19:44:29.056305+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.08% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 57 | -0.47 | [-1.007, 0.024] | -0.08 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 30 | -0.407 | [-1.079, 0.398] | -0.093 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 12 | -0.703 | [-1.58, 0.469] | -0.113 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 9 | -0.901 | [-1.34, -0.03] | -0.324 | INSUFFICIENT_SAMPLE |
| range_bounce | 49 | -0.583 | [-0.987, -0.075] | -0.105 | INSUFFICIENT_SAMPLE |
| btc_lead | 2 | -1.207 | [-1.214, -1.2] | -0.716 | INSUFFICIENT_SAMPLE |
| support_bounce | 21 | -0.839 | [-1.49, 0.15] | -0.181 | INSUFFICIENT_SAMPLE |
| swing_breakout | 32 | -0.457 | [-1.023, 0.323] | -0.106 | INSUFFICIENT_SAMPLE |
| steady_scalper | 70 | -0.356 | [-0.658, -0.063] | -0.12 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 11 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 11, 'mean_difference_R': 0.174, 'ci_low': -0.025, 'ci_high': 0.392, 'atr_exp_R': -0.128, 'chart_exp_R': 0.046}

Baseline (1h trend, one trade a day) OOS: {'trades': 24, 'win_rate': 0.208, 'avg_win_R': 1.142, 'avg_loss_R': -1.421, 'gross_expectancy_R': -0.401, 'net_expectancy_R': -0.887, 'cost_per_trade_R': 0.486, 'total_net_R': -21.28, 'profit_factor': 0.21, 'max_drawdown_R': 22.98, 'longest_losing_streak': 11, 't_stat': -3.85, 'ci_level': 0.9996, 'ci_low': -1.467, 'ci_high': 0.102}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.