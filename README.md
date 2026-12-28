# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-28T20:59:57+00:00 · 301 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 10 | 25 | +1.26% | 60% | 0 | – | – |
| cn | 均衡多因子 | 13 | 40 | +0.31% | 50% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 10 | 25 | +0.54% | 48% | 0 | – | – |
| cn | 蓝筹收益质量 | 13 | 40 | +1.17% | 60% | 0 | – | – |
| cn | 资金热度 [AI] | 10 | 25 | +0.80% | 48% | 0 | – | – |
| cn | 资金热度 | 13 | 40 | -1.67% | 42% | 0 | – | – |
| cn | 双低选股 [AI] | 10 | 25 | +1.97% | 72% | 0 | – | – |
| cn | 双低选股 | 13 | 40 | +2.05% | 72% | 0 | – | – |
| cn | 低波质量 [AI] | 10 | 25 | +0.07% | 60% | 0 | – | – |
| cn | 低波质量 | 13 | 40 | +0.17% | 57% | 0 | – | – |
| cn | 趋势质量 [AI] | 10 | 25 | +0.32% | 36% | 0 | – | – |
| cn | 趋势质量 | 13 | 40 | -0.21% | 35% | 0 | – | – |
| cn | 超跌反转 [AI] | 10 | 25 | +0.87% | 56% | 0 | – | – |
| cn | 超跌反转 | 13 | 40 | +0.56% | 48% | 0 | – | – |
| cn | 稳健价值 [AI] | 10 | 25 | +2.60% | 68% | 0 | – | – |
| cn | 稳健价值 | 13 | 40 | +2.23% | 62% | 0 | – | – |
| cn | 缩量回踩 [AI] | 10 | 25 | +0.23% | 56% | 0 | – | – |
| cn | 缩量回踩 | 13 | 40 | -0.53% | 38% | 0 | – | – |
| cn | 放量突破 [AI] | 10 | 25 | -0.98% | 28% | 0 | – | – |
| cn | 放量突破 | 13 | 33 | -0.11% | 30% | 0 | – | – |
| hk | 全球低估值 | 10 | 20 | +2.20% | 80% | 0 | – | – |
| in | 全球低估值 | 10 | 20 | -0.05% | 50% | 0 | – | – |
| jp | 全球低估值 | 11 | 25 | +1.35% | 60% | 0 | – | – |
| kr | 全球低估值 | 10 | 20 | -0.53% | 30% | 0 | – | – |
| tw | 全球低估值 | 10 | 20 | +0.66% | 60% | 0 | – | – |
| us | 全球低估值 | 10 | 25 | +0.78% | 64% | 0 | – | – |
| us | US Momentum Quality | 10 | 25 | -1.29% | 32% | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 4 | – | – | – | – | – |
| blue_chip_income | 0 / 4 | – | – | – | – | – |
| capital_heat | 0 / 4 | – | – | – | – | – |
| dual_low | 0 / 4 | – | – | – | – | – |
| low_volatility_quality | 0 / 4 | – | – | – | – | – |
| momentum_quality | 0 / 4 | – | – | – | – | – |
| oversold_reversal | 0 / 4 | – | – | – | – | – |
| quality_value | 0 / 4 | – | – | – | – | – |
| shrink_pullback | 0 / 4 | – | – | – | – | – |
| volume_breakout | 0 / 4 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-28T20:58:33+00:00: 0/0 strategies ok (15 skipped)
- **us** finished 2026-12-26T02:28:47+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
