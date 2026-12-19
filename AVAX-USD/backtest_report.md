# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AVAX-USD. Long-only. Paper only.**

Data: AVAX-USD 2024-10-20 00:00:00+00:00 to 2026-12-19 09:00:00+00:00 (791 days). Generated 2026-12-19 09:21:12.021451+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 38 | -0.133 | [-0.731, 0.658] | 0.052 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 17 | -0.223 | [-1.041, 1.029] | -0.026 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 11 | -0.191 | [-1.444, 1.403] | 0.04 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 15 | -0.494 | [-1.262, 0.536] | -0.107 | INSUFFICIENT_SAMPLE |
| range_bounce | 32 | -0.595 | [-1.254, 0.034] | -0.067 | INSUFFICIENT_SAMPLE |
| btc_lead | 1 | -0.701 | n/a | -0.203 | INSUFFICIENT_SAMPLE |
| support_bounce | 11 | -0.653 | [-1.441, 0.491] | -0.113 | INSUFFICIENT_SAMPLE |
| swing_breakout | 23 | -0.399 | [-1.111, 0.291] | -0.099 | INSUFFICIENT_SAMPLE |
| steady_scalper | 51 | -0.312 | [-0.583, 0.007] | -0.082 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 14 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 14, 'mean_difference_R': -0.596, 'ci_low': -0.992, 'ci_high': -0.218, 'atr_exp_R': -0.051, 'chart_exp_R': -0.647}

Baseline (1h trend, one trade a day) OOS: {'trades': 16, 'win_rate': 0.25, 'avg_win_R': 1.137, 'avg_loss_R': -1.43, 'gross_expectancy_R': -0.312, 'net_expectancy_R': -0.788, 'cost_per_trade_R': 0.477, 'total_net_R': -12.61, 'profit_factor': 0.27, 'max_drawdown_R': 11.71, 'longest_losing_streak': 6, 't_stat': -2.57, 'ci_level': 0.9996, 'ci_low': -1.462, 'ci_high': 0.532}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.