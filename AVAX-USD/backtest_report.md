# Crypto backtest report
**CRYPTO SPOT PRICE-SIGNAL RESEARCH for AVAX-USD. Long-only. Paper only.**

Data: AVAX-USD 2024-10-20 00:00:00+00:00 to 2026-12-26 09:45:00+00:00 (798 days). Generated 2026-12-26 10:12:35.197757+00:00.
Entry candles: 15 minutes. Costs assumed: fee 0.1% + slippage 0.05% per side.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Break-even fee (%/side) | Verdict |
|---|---|---|---|---|---|
| trend_pullback | 47 | -0.145 | [-0.714, 0.402] | 0.05 | INSUFFICIENT_SAMPLE |
| donchian_breakout | 19 | -0.165 | [-1.056, 0.853] | 0.011 | INSUFFICIENT_SAMPLE |
| squeeze_breakout | 14 | -0.337 | [-1.46, 1.15] | -0.002 | INSUFFICIENT_SAMPLE |
| oversold_bounce | 19 | -0.71 | [-1.338, 0.14] | -0.157 | INSUFFICIENT_SAMPLE |
| range_bounce | 33 | -0.622 | [-1.168, -0.017] | -0.074 | INSUFFICIENT_SAMPLE |
| btc_lead | 1 | -0.701 | n/a | -0.203 | INSUFFICIENT_SAMPLE |
| support_bounce | 13 | -0.399 | [-1.251, 0.771] | -0.024 | INSUFFICIENT_SAMPLE |
| swing_breakout | 27 | -0.415 | [-1.08, 0.532] | -0.097 | INSUFFICIENT_SAMPLE |
| steady_scalper | 60 | -0.327 | [-0.661, -0.012] | -0.082 | INSUFFICIENT_SAMPLE |
| zone_rejection | 0 | n/a | n/a | n/a | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **INSUFFICIENT_SAMPLE** - only 15 paired out-of-sample trades; at least 100 are needed
Pooled out-of-sample: {'paired_trades': 15, 'mean_difference_R': -0.575, 'ci_low': -0.938, 'ci_high': -0.225, 'atr_exp_R': -0.179, 'chart_exp_R': -0.753}

Baseline (1h trend, one trade a day) OOS: {'trades': 19, 'win_rate': 0.263, 'avg_win_R': 1.291, 'avg_loss_R': -1.44, 'gross_expectancy_R': -0.234, 'net_expectancy_R': -0.721, 'cost_per_trade_R': 0.487, 'total_net_R': -13.7, 'profit_factor': 0.32, 'max_drawdown_R': 13.26, 'longest_losing_streak': 6, 't_stat': -2.4, 'ci_level': 0.9996, 'ci_low': -1.462, 'ci_high': 0.22}

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- AERO trades mainly on the Aerodrome DEX on Base; this uses the Coinbase AERO-USD price as a stand-in, so real DEX costs and slippage can differ.
- Slippage per coin is an assumption (smaller or thinner coins get a larger number). Real fills can be worse, especially in fast markets.
- Only one market regime may be covered; crypto cycles are long.
- Past results do not predict future results.