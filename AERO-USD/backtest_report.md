# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AERO-USD. Long-only. Paper only.**

Data: AERO-USD 2024-10-18 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (800 days). Generated 2026-12-26 10:10:11.047486+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.1% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 216 | -0.2 | [-0.522, 0.104] | -0.003 | NOT_DEMONSTRATED |
| donchian_breakout | 90 | -0.203 | [-0.653, 0.222] | -0.047 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 42 | -0.501 | [-1.05, 0.204] | -0.095 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 17 | -0.138 | [-1.05, 0.658] | 0.036 | INSUFFICIENT_SAMPLE |
| range_bounce | 98 | -0.638 | [-0.996, -0.272] | -0.104 | INSUFFICIENT_SAMPLE |
| btc_lead | 8 | -0.285 | [-1.323, 1.063] | -0.062 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.071 | [-0.662, 0.533] | 0.066 | INSUFFICIENT_SAMPLE |
| swing_breakout | 102 | -0.102 | [-0.55, 0.413] | 0.032 | NOT_DEMONSTRATED |
| steady_scalper | 242 | -0.187 | [-0.342, -0.065] | -0.064 | FAILED_OOS |
| zone_rejection | 8 | -0.746 | [-1.329, 1.154] | -0.439 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 73 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 73, 'mean_difference_R': 0.029, 'ci_low': -0.203, 'ci_high': 0.246, 'atr_exp_R': -0.385, 'chart_exp_R': -0.356}

Baseline (1h trend, one trade a day) OOS: {'trades': 66, 'win_rate': 0.394, 'avg_win_R': 1.333, 'avg_loss_R': -1.294, 'gross_expectancy_R': 0.136, 'net_expectancy_R': -0.259, 'cost_per_trade_R': 0.395, 'total_net_R': -17.08, 'profit_factor': 0.67, 'max_drawdown_R': 24.66, 'longest_losing_streak': 7, 't_stat': -1.52, 'ci_level': 0.9996, 'ci_low': -0.849, 'ci_high': 0.368}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.