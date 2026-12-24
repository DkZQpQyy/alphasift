# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-24T02:50:58+00:00 · 228 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 7 | 15 | +1.68% | 67% | 0 | – | – |
| cn | 均衡多因子 | 10 | 25 | +1.23% | 52% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 7 | 15 | -0.89% | 27% | 0 | – | – |
| cn | 蓝筹收益质量 | 10 | 25 | +0.36% | 48% | 0 | – | – |
| cn | 资金热度 [AI] | 7 | 15 | +0.08% | 40% | 0 | – | – |
| cn | 资金热度 | 10 | 25 | +0.11% | 48% | 0 | – | – |
| cn | 双低选股 [AI] | 7 | 15 | +1.04% | 67% | 0 | – | – |
| cn | 双低选股 | 10 | 25 | +1.28% | 64% | 0 | – | – |
| cn | 低波质量 [AI] | 7 | 15 | -1.41% | 33% | 0 | – | – |
| cn | 低波质量 | 10 | 25 | -1.52% | 36% | 0 | – | – |
| cn | 趋势质量 [AI] | 7 | 15 | +1.13% | 40% | 0 | – | – |
| cn | 趋势质量 | 10 | 25 | +0.36% | 40% | 0 | – | – |
| cn | 超跌反转 [AI] | 7 | 15 | +1.73% | 60% | 0 | – | – |
| cn | 超跌反转 | 10 | 25 | +0.64% | 40% | 0 | – | – |
| cn | 稳健价值 [AI] | 7 | 15 | +0.37% | 53% | 0 | – | – |
| cn | 稳健价值 | 10 | 25 | +0.46% | 52% | 0 | – | – |
| cn | 缩量回踩 [AI] | 7 | 15 | -1.05% | 47% | 0 | – | – |
| cn | 缩量回踩 | 10 | 25 | -1.78% | 28% | 0 | – | – |
| cn | 放量突破 [AI] | 7 | 15 | -2.56% | 13% | 0 | – | – |
| cn | 放量突破 | 10 | 18 | -2.49% | 11% | 0 | – | – |
| hk | 全球低估值 | 8 | 5 | +3.40% | 100% | 0 | – | – |
| in | 全球低估值 | 8 | 5 | -0.45% | 40% | 0 | – | – |
| jp | 全球低估值 | 8 | 5 | -2.48% | 20% | 0 | – | – |
| kr | 全球低估值 | 8 | 5 | -4.85% | 0% | 0 | – | – |
| tw | 全球低估值 | 8 | 5 | -3.18% | 0% | 0 | – | – |
| us | 全球低估值 | 9 | 19 | +0.89% | 63% | 0 | – | – |
| us | US Momentum Quality | 9 | 20 | -1.15% | 35% | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 1 | – | – | – | – | – |
| blue_chip_income | 0 / 1 | – | – | – | – | – |
| capital_heat | 0 / 1 | – | – | – | – | – |
| dual_low | 0 / 1 | – | – | – | – | – |
| low_volatility_quality | 0 / 1 | – | – | – | – | – |
| momentum_quality | 0 / 1 | – | – | – | – | – |
| oversold_reversal | 0 / 1 | – | – | – | – | – |
| quality_value | 0 / 1 | – | – | – | – | – |
| shrink_pullback | 0 / 1 | – | – | – | – | – |
| volume_breakout | 0 / 1 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-23T17:29:31+00:00: 0/0 strategies ok (15 skipped)
- **us** finished 2026-12-24T02:50:36+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
