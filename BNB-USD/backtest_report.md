# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for BNB-USD. Long-only. Paper only.**

Data: BNB-USD 2025-10-22 18:45:00+00:00 to 2026-12-11 19:15:00+00:00 (416 days). Generated 2026-12-11 19:43:55.173184+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 82 | -0.917 | [-1.395, -0.396] | -0.072 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 35 | -0.77 | [-1.335, -0.135] | -0.099 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 12 | -0.45 | [-1.732, 0.958] | 0.034 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 13 | -0.466 | [-1.397, 0.321] | -0.005 | INSUFFICIENT_SAMPLE |
| range_bounce | 58 | -1.092 | [-1.498, -0.664] | -0.069 | INSUFFICIENT_SAMPLE |
| btc_lead | 5 | -0.32 | [-1.753, 0.77] | 0.035 | INSUFFICIENT_SAMPLE |
| support_bounce | 28 | -0.866 | [-1.574, -0.044] | -0.053 | INSUFFICIENT_SAMPLE |
| swing_breakout | 35 | -0.617 | [-1.195, 0.102] | -0.054 | INSUFFICIENT_SAMPLE |
| steady_scalper | 87 | -0.622 | [-0.846, -0.316] | -0.093 | INSUFFICIENT_SAMPLE |
| zone_rejection | 1 | 1.463 | n/a | 0.894 | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 36 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 36, 'mean_difference_R': 0.011, 'ci_low': -0.26, 'ci_high': 0.248, 'atr_exp_R': -0.835, 'chart_exp_R': -0.823}

Baseline (1h trend, one trade a day) OOS: {'trades': 28, 'win_rate': 0.25, 'avg_win_R': 1.017, 'avg_loss_R': -1.607, 'gross_expectancy_R': -0.084, 'net_expectancy_R': -0.951, 'cost_per_trade_R': 0.867, 'total_net_R': -26.63, 'profit_factor': 0.21, 'max_drawdown_R': 28.85, 'longest_losing_streak': 13, 't_stat': -3.84, 'ci_level': 0.9996, 'ci_low': -1.692, 'ci_high': -0.115}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.