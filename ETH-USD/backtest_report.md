# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ETH-USD. Long-only. Paper only.**

Data: ETH-USD 2024-10-18 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (807 days). Generated 2027-01-02 10:30:02.651699+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.03% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 232 | -0.555 | [-0.858, -0.296] | -0.023 | FAILED_OOS |
| donchian_breakout | 74 | -0.337 | [-0.802, 0.26] | -0.002 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 55 | -0.42 | [-0.95, 0.171] | 0.026 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 48 | -0.461 | [-0.986, 0.026] | -0.031 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.562 | [-0.934, -0.215] | -0.012 | FAILED_OOS |
| btc_lead | 4 | -1.158 | [-2.213, 0.995] | -0.066 | INSUFFICIENT_SAMPLE |
| support_bounce | 65 | -0.635 | [-1.115, -0.163] | -0.033 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.35 | [-0.776, 0.16] | -0.002 | INSUFFICIENT_SAMPLE |
| steady_scalper | 265 | -0.301 | [-0.434, -0.175] | -0.013 | FAILED_OOS |
| zone_rejection | 7 | -0.277 | [-1.37, 1.437] | -0.009 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 70 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 70, 'mean_difference_R': 0.078, 'ci_low': -0.151, 'ci_high': 0.309, 'atr_exp_R': -0.365, 'chart_exp_R': -0.287}

Baseline (1h trend, one trade a day) OOS: {'trades': 75, 'win_rate': 0.333, 'avg_win_R': 1.147, 'avg_loss_R': -1.551, 'gross_expectancy_R': -0.037, 'net_expectancy_R': -0.652, 'cost_per_trade_R': 0.615, 'total_net_R': -48.9, 'profit_factor': 0.37, 'max_drawdown_R': 55.21, 'longest_losing_streak': 8, 't_stat': -4.12, 'ci_level': 0.9996, 'ci_low': -1.141, 'ci_high': -0.156}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.