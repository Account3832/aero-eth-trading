# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for SOL-USD. Long-only. Paper only.**

Data: SOL-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:11:19.444759+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 202 | -0.459 | [-0.735, -0.172] | -0.037 | FAILED_OOS |
| donchian_breakout | 81 | -0.242 | [-0.654, 0.235] | 0.002 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 59 | -0.584 | [-1.154, -0.025] | -0.041 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 42 | -0.693 | [-1.073, -0.204] | -0.138 | INSUFFICIENT_SAMPLE |
| range_bounce | 97 | -0.669 | [-0.988, -0.311] | -0.046 | INSUFFICIENT_SAMPLE |
| btc_lead | 7 | -0.899 | [-2.043, 0.176] | -0.103 | INSUFFICIENT_SAMPLE |
| support_bounce | 54 | -0.612 | [-1.168, 0.002] | -0.062 | INSUFFICIENT_SAMPLE |
| swing_breakout | 89 | -0.31 | [-0.773, 0.122] | -0.024 | INSUFFICIENT_SAMPLE |
| steady_scalper | 238 | -0.376 | [-0.518, -0.25] | -0.086 | FAILED_OOS |
| zone_rejection | 3 | -0.437 | [-1.253, 0.894] | -0.089 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 74 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 74, 'mean_difference_R': 0.022, 'ci_low': -0.219, 'ci_high': 0.254, 'atr_exp_R': -0.661, 'chart_exp_R': -0.639}

Baseline (1h trend, one trade a day) OOS: {'trades': 76, 'win_rate': 0.382, 'avg_win_R': 1.002, 'avg_loss_R': -1.491, 'gross_expectancy_R': 0.019, 'net_expectancy_R': -0.54, 'cost_per_trade_R': 0.559, 'total_net_R': -41.02, 'profit_factor': 0.41, 'max_drawdown_R': 43.99, 'longest_losing_streak': 7, 't_stat': -3.58, 'ci_level': 0.9996, 'ci_low': -1.036, 'ci_high': -0.024}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.