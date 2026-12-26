# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-26T02:28:59+00:00 · 276 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 9 | 20 | +2.12% | 70% | 0 | – | – |
| cn | 均衡多因子 | 12 | 35 | +0.86% | 54% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 9 | 20 | -0.09% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 12 | 35 | +0.90% | 57% | 0 | – | – |
| cn | 资金热度 [AI] | 9 | 20 | +2.22% | 55% | 0 | – | – |
| cn | 资金热度 | 12 | 35 | -0.99% | 46% | 0 | – | – |
| cn | 双低选股 [AI] | 9 | 20 | +1.46% | 70% | 0 | – | – |
| cn | 双低选股 | 12 | 35 | +1.77% | 71% | 0 | – | – |
| cn | 低波质量 [AI] | 9 | 20 | -0.69% | 50% | 0 | – | – |
| cn | 低波质量 | 12 | 35 | -0.49% | 51% | 0 | – | – |
| cn | 趋势质量 [AI] | 9 | 20 | +0.56% | 40% | 0 | – | – |
| cn | 趋势质量 | 12 | 35 | +0.04% | 37% | 0 | – | – |
| cn | 超跌反转 [AI] | 9 | 20 | +0.26% | 50% | 0 | – | – |
| cn | 超跌反转 | 12 | 35 | +0.46% | 43% | 0 | – | – |
| cn | 稳健价值 [AI] | 9 | 20 | +2.03% | 65% | 0 | – | – |
| cn | 稳健价值 | 12 | 35 | +1.85% | 60% | 0 | – | – |
| cn | 缩量回踩 [AI] | 9 | 20 | -0.32% | 55% | 0 | – | – |
| cn | 缩量回踩 | 12 | 35 | -0.82% | 37% | 0 | – | – |
| cn | 放量突破 [AI] | 9 | 20 | -1.28% | 25% | 0 | – | – |
| cn | 放量突破 | 12 | 28 | +0.00% | 29% | 0 | – | – |
| hk | 全球低估值 | 9 | 15 | +2.80% | 87% | 0 | – | – |
| in | 全球低估值 | 9 | 20 | -0.05% | 50% | 0 | – | – |
| jp | 全球低估值 | 10 | 15 | -0.96% | 40% | 0 | – | – |
| kr | 全球低估值 | 9 | 15 | -1.89% | 20% | 0 | – | – |
| tw | 全球低估值 | 9 | 15 | -0.88% | 47% | 0 | – | – |
| us | 全球低估值 | 10 | 25 | +0.78% | 64% | 0 | – | – |
| us | US Momentum Quality | 10 | 25 | -1.29% | 32% | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 3 | – | – | – | – | – |
| blue_chip_income | 0 / 3 | – | – | – | – | – |
| capital_heat | 0 / 3 | – | – | – | – | – |
| dual_low | 0 / 3 | – | – | – | – | – |
| low_volatility_quality | 0 / 3 | – | – | – | – | – |
| momentum_quality | 0 / 3 | – | – | – | – | – |
| oversold_reversal | 0 / 3 | – | – | – | – | – |
| quality_value | 0 / 3 | – | – | – | – | – |
| shrink_pullback | 0 / 3 | – | – | – | – | – |
| volume_breakout | 0 / 3 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-25T17:18:49+00:00: 0/0 strategies ok (15 skipped)
- **us** finished 2026-12-26T02:28:47+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
