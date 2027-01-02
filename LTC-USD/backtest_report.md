# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for LTC-USD. Long-only. Paper only.**

Data: LTC-USD 2024-10-20 00:00:00+00:00 to 2027-01-02 10:00:00+00:00 (805 days). Generated 2027-01-02 10:32:25.874701+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 192 | -0.555 | [-0.846, -0.249] | -0.069 | FAILED_OOS |
| donchian_breakout | 63 | -0.449 | [-0.958, 0.277] | -0.079 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 30 | -0.68 | [-1.322, 0.101] | -0.055 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 14 | -0.485 | [-1.332, 0.456] | -0.065 | INSUFFICIENT_SAMPLE |
| range_bounce | 102 | -0.732 | [-1.04, -0.382] | -0.059 | FAILED_OOS |
| btc_lead | 17 | -0.573 | [-1.186, 0.182] | -0.044 | INSUFFICIENT_SAMPLE |
| support_bounce | 62 | -0.364 | [-0.932, 0.253] | 0.006 | INSUFFICIENT_SAMPLE |
| swing_breakout | 83 | -0.448 | [-0.802, 0.028] | -0.084 | INSUFFICIENT_SAMPLE |
| steady_scalper | 227 | -0.362 | [-0.521, -0.218] | -0.084 | FAILED_OOS |
| zone_rejection | 6 | -0.587 | [-1.637, 1.251] | -0.076 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 72 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 72, 'mean_difference_R': 0.09, 'ci_low': -0.171, 'ci_high': 0.358, 'atr_exp_R': -0.383, 'chart_exp_R': -0.293}

Baseline (1h trend, one trade a day) OOS: {'trades': 69, 'win_rate': 0.391, 'avg_win_R': 1.349, 'avg_loss_R': -1.506, 'gross_expectancy_R': 0.166, 'net_expectancy_R': -0.388, 'cost_per_trade_R': 0.554, 'total_net_R': -26.81, 'profit_factor': 0.58, 'max_drawdown_R': 28.87, 'longest_losing_streak': 9, 't_stat': -2.16, 'ci_level': 0.9996, 'ci_low': -0.943, 'ci_high': 0.162}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.