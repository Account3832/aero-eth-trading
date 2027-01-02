# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AERO-USD. Long-only. Paper only.**

Data: AERO-USD 2024-10-18 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (807 days). Generated 2027-01-02 10:30:18.113804+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.1% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 208 | -0.116 | [-0.41, 0.249] | 0.039 | NOT_DEMONSTRATED |
| donchian_breakout | 88 | -0.174 | [-0.611, 0.322] | -0.03 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 37 | -0.405 | [-1.065, 0.292] | -0.06 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 15 | -0.238 | [-1.095, 0.636] | -0.025 | INSUFFICIENT_SAMPLE |
| range_bounce | 98 | -0.621 | [-0.941, -0.266] | -0.101 | INSUFFICIENT_SAMPLE |
| btc_lead | 8 | -0.285 | [-1.323, 1.063] | -0.062 | INSUFFICIENT_SAMPLE |
| support_bounce | 51 | -0.006 | [-0.61, 0.692] | 0.097 | INSUFFICIENT_SAMPLE |
| swing_breakout | 99 | -0.104 | [-0.559, 0.401] | 0.029 | INSUFFICIENT_SAMPLE |
| steady_scalper | 239 | -0.159 | [-0.277, -0.03] | -0.042 | FAILED_OOS |
| zone_rejection | 10 | -0.657 | [-1.301, 0.877] | -0.383 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 66 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 66, 'mean_difference_R': 0.068, 'ci_low': -0.164, 'ci_high': 0.308, 'atr_exp_R': -0.288, 'chart_exp_R': -0.22}

Baseline (1h trend, one trade a day) OOS: {'trades': 67, 'win_rate': 0.403, 'avg_win_R': 1.311, 'avg_loss_R': -1.287, 'gross_expectancy_R': 0.144, 'net_expectancy_R': -0.24, 'cost_per_trade_R': 0.384, 'total_net_R': -16.08, 'profit_factor': 0.69, 'max_drawdown_R': 26.29, 'longest_losing_streak': 7, 't_stat': -1.43, 'ci_level': 0.9996, 'ci_low': -0.773, 'ci_high': 0.281}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.