# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BTC-USD. Long-only. Paper only.**

Data: BTC-USD 2024-10-18 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (807 days). Generated 2027-01-02 10:30:35.070159+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.02% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 212 | -0.696 | [-0.961, -0.356] | -0.018 | FAILED_OOS |
| donchian_breakout | 90 | -0.51 | [-0.931, -0.017] | -0.012 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 66 | -0.709 | [-1.248, -0.175] | 0.004 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 39 | -0.643 | [-1.128, -0.219] | -0.039 | INSUFFICIENT_SAMPLE |
| range_bounce | 87 | -0.867 | [-1.379, -0.402] | -0.011 | INSUFFICIENT_SAMPLE |
| btc_lead | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |
| support_bounce | 72 | -0.871 | [-1.46, -0.169] | -0.009 | INSUFFICIENT_SAMPLE |
| swing_breakout | 93 | -0.5 | [-0.923, -0.068] | -0.011 | INSUFFICIENT_SAMPLE |
| steady_scalper | 257 | -0.464 | [-0.6, -0.328] | -0.033 | FAILED_OOS |
| zone_rejection | 6 | -1.414 | [-2.212, 0.171] | -0.107 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 73 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 73, 'mean_difference_R': -0.069, 'ci_low': -0.249, 'ci_high': 0.128, 'atr_exp_R': -0.665, 'chart_exp_R': -0.734}

Baseline (1h trend, one trade a day) OOS: {'trades': 74, 'win_rate': 0.297, 'avg_win_R': 1.058, 'avg_loss_R': -1.641, 'gross_expectancy_R': -0.06, 'net_expectancy_R': -0.839, 'cost_per_trade_R': 0.779, 'total_net_R': -62.09, 'profit_factor': 0.27, 'max_drawdown_R': 63.82, 'longest_losing_streak': 10, 't_stat': -5.27, 'ci_level': 0.9996, 'ci_low': -1.417, 'ci_high': -0.292}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.