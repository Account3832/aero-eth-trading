# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ADA-USD. Long-only. Paper only.**

Data: ADA-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:31:48.626764+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 173 | -0.315 | [-0.602, 0.018] | -0.042 | NOT_DEMONSTRATED |
| donchian_breakout | 72 | -0.255 | [-0.73, 0.213] | -0.062 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 30 | -0.828 | [-1.304, -0.222] | -0.201 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 18 | -0.633 | [-1.246, 0.202] | -0.161 | INSUFFICIENT_SAMPLE |
| range_bounce | 96 | -0.47 | [-0.828, -0.107] | -0.036 | INSUFFICIENT_SAMPLE |
| btc_lead | 9 | -0.168 | [-1.153, 0.762] | 0.054 | INSUFFICIENT_SAMPLE |
| support_bounce | 46 | -0.539 | [-1.083, 0.137] | -0.095 | INSUFFICIENT_SAMPLE |
| swing_breakout | 95 | -0.492 | [-0.863, -0.03] | -0.18 | INSUFFICIENT_SAMPLE |
| steady_scalper | 195 | -0.212 | [-0.347, -0.075] | -0.06 | FAILED_OOS |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 71 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 71, 'mean_difference_R': 0.237, 'ci_low': 0.028, 'ci_high': 0.496, 'atr_exp_R': -0.179, 'chart_exp_R': 0.059}

Baseline (1h trend, one trade a day) OOS: {'trades': 59, 'win_rate': 0.407, 'avg_win_R': 1.197, 'avg_loss_R': -1.349, 'gross_expectancy_R': 0.07, 'net_expectancy_R': -0.314, 'cost_per_trade_R': 0.383, 'total_net_R': -18.5, 'profit_factor': 0.61, 'max_drawdown_R': 27.47, 'longest_losing_streak': 12, 't_stat': -1.8, 'ci_level': 0.9996, 'ci_low': -0.83, 'ci_high': 0.286}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.