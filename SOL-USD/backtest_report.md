# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for SOL-USD. Long-only. Paper only.**

Data: SOL-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:31:13.493239+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 204 | -0.474 | [-0.764, -0.157] | -0.041 | FAILED_OOS |
| donchian_breakout | 78 | -0.219 | [-0.679, 0.283] | 0.012 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 53 | -0.592 | [-1.143, 0.035] | -0.039 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 42 | -0.719 | [-1.084, -0.324] | -0.15 | INSUFFICIENT_SAMPLE |
| range_bounce | 100 | -0.675 | [-1.042, -0.354] | -0.048 | FAILED_OOS |
| btc_lead | 7 | -0.899 | [-2.043, 0.176] | -0.103 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.68 | [-1.283, -0.019] | -0.077 | INSUFFICIENT_SAMPLE |
| swing_breakout | 87 | -0.335 | [-0.784, 0.078] | -0.032 | INSUFFICIENT_SAMPLE |
| steady_scalper | 240 | -0.372 | [-0.511, -0.239] | -0.084 | FAILED_OOS |
| zone_rejection | 3 | -0.437 | [-1.253, 0.894] | -0.089 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 68 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 68, 'mean_difference_R': 0.03, 'ci_low': -0.232, 'ci_high': 0.281, 'atr_exp_R': -0.667, 'chart_exp_R': -0.637}

Baseline (1h trend, one trade a day) OOS: {'trades': 77, 'win_rate': 0.39, 'avg_win_R': 1.033, 'avg_loss_R': -1.493, 'gross_expectancy_R': 0.05, 'net_expectancy_R': -0.508, 'cost_per_trade_R': 0.558, 'total_net_R': -39.15, 'profit_factor': 0.44, 'max_drawdown_R': 46.92, 'longest_losing_streak': 7, 't_stat': -3.34, 'ci_level': 0.9996, 'ci_low': -1.03, 'ci_high': -0.001}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.