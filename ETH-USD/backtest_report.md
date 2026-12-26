# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for ETH-USD. Long-only. Paper only.**

Data: ETH-USD 2024-10-18 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (800 days). Generated 2026-12-26 10:09:52.580506+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.03% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 233 | -0.576 | [-0.862, -0.322] | -0.027 | FAILED_OOS |
| donchian_breakout | 73 | -0.356 | [-0.84, 0.153] | -0.007 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 55 | -0.461 | [-1.05, 0.141] | 0.021 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 46 | -0.486 | [-0.95, 0.025] | -0.034 | INSUFFICIENT_SAMPLE |
| range_bounce | 99 | -0.529 | [-0.9, -0.208] | -0.005 | INSUFFICIENT_SAMPLE |
| btc_lead | 4 | -1.158 | [-2.213, 0.995] | -0.066 | INSUFFICIENT_SAMPLE |
| support_bounce | 61 | -0.655 | [-1.203, -0.051] | -0.034 | INSUFFICIENT_SAMPLE |
| swing_breakout | 90 | -0.363 | [-0.784, 0.024] | -0.005 | INSUFFICIENT_SAMPLE |
| steady_scalper | 263 | -0.3 | [-0.433, -0.195] | -0.012 | FAILED_OOS |
| zone_rejection | 7 | -0.277 | [-1.37, 1.437] | -0.009 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 71 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 71, 'mean_difference_R': 0.078, 'ci_low': -0.154, 'ci_high': 0.309, 'atr_exp_R': -0.364, 'chart_exp_R': -0.287}

Baseline (1h trend, one trade a day) OOS: {'trades': 74, 'win_rate': 0.311, 'avg_win_R': 1.22, 'avg_loss_R': -1.526, 'gross_expectancy_R': -0.047, 'net_expectancy_R': -0.673, 'cost_per_trade_R': 0.626, 'total_net_R': -49.8, 'profit_factor': 0.36, 'max_drawdown_R': 53.35, 'longest_losing_streak': 8, 't_stat': -4.22, 'ci_level': 0.9996, 'ci_low': -1.195, 'ci_high': -0.124}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.