# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for DOGE-USD. Long-only. Paper only.**

Data: DOGE-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:31:33.613817+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 163 | -0.386 | [-0.685, -0.029] | -0.021 | FAILED_OOS |
| donchian_breakout | 73 | -0.302 | [-0.811, 0.246] | -0.022 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 29 | -0.592 | [-1.357, 0.234] | -0.039 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 33 | -0.397 | [-0.908, 0.147] | -0.032 | INSUFFICIENT_SAMPLE |
| range_bounce | 88 | -0.769 | [-1.107, -0.428] | -0.069 | INSUFFICIENT_SAMPLE |
| btc_lead | 6 | -0.59 | [-1.775, 0.767] | -0.019 | INSUFFICIENT_SAMPLE |
| support_bounce | 65 | -0.771 | [-1.243, -0.187] | -0.097 | INSUFFICIENT_SAMPLE |
| swing_breakout | 85 | -0.478 | [-0.922, -0.015] | -0.073 | INSUFFICIENT_SAMPLE |
| steady_scalper | 188 | -0.31 | [-0.47, -0.136] | -0.06 | FAILED_OOS |
| zone_rejection | 2 | 2.608 | [2.154, 3.063] | 1.161 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 46 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 46, 'mean_difference_R': 0.116, 'ci_low': -0.162, 'ci_high': 0.405, 'atr_exp_R': -0.514, 'chart_exp_R': -0.398}

Baseline (1h trend, one trade a day) OOS: {'trades': 57, 'win_rate': 0.456, 'avg_win_R': 1.052, 'avg_loss_R': -1.474, 'gross_expectancy_R': 0.246, 'net_expectancy_R': -0.322, 'cost_per_trade_R': 0.568, 'total_net_R': -18.36, 'profit_factor': 0.6, 'max_drawdown_R': 23.09, 'longest_losing_streak': 6, 't_stat': -1.78, 'ci_level': 0.9996, 'ci_low': -0.889, 'ci_high': 0.32}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.