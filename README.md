# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://dkzqpqyy.github.io/alphasift/ · Code: [DkZQpQyy/alphasift](https://github.com/DkZQpQyy/alphasift) · Updated 2026-12-19T01:28:37+00:00 · 147 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 4 | 10 | +1.35% | 70% | 0 | – | – |
| cn | 均衡多因子 | 7 | 10 | +2.33% | 60% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 4 | 10 | -0.63% | 30% | 0 | – | – |
| cn | 蓝筹收益质量 | 7 | 10 | -0.62% | 30% | 0 | – | – |
| cn | 资金热度 [AI] | 4 | 10 | +1.17% | 50% | 0 | – | – |
| cn | 资金热度 | 7 | 10 | +2.19% | 60% | 0 | – | – |
| cn | 双低选股 [AI] | 4 | 10 | +1.92% | 80% | 0 | – | – |
| cn | 双低选股 | 7 | 10 | +2.18% | 90% | 0 | – | – |
| cn | 低波质量 [AI] | 4 | 10 | -0.44% | 50% | 0 | – | – |
| cn | 低波质量 | 7 | 10 | -1.81% | 30% | 0 | – | – |
| cn | 趋势质量 [AI] | 4 | 10 | +1.52% | 50% | 0 | – | – |
| cn | 趋势质量 | 7 | 10 | +0.41% | 50% | 0 | – | – |
| cn | 超跌反转 [AI] | 4 | 10 | +1.45% | 60% | 0 | – | – |
| cn | 超跌反转 | 7 | 10 | +1.51% | 40% | 0 | – | – |
| cn | 稳健价值 [AI] | 4 | 10 | +0.98% | 70% | 0 | – | – |
| cn | 稳健价值 | 7 | 10 | +0.34% | 50% | 0 | – | – |
| cn | 缩量回踩 [AI] | 4 | 10 | -0.46% | 60% | 0 | – | – |
| cn | 缩量回踩 | 7 | 10 | -0.60% | 40% | 0 | – | – |
| cn | 放量突破 [AI] | 4 | 10 | -2.60% | 10% | 0 | – | – |
| cn | 放量突破 | 7 | 10 | -3.12% | 0% | 0 | – | – |
| hk | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 5 | 5 | -0.45% | 40% | 0 | – | – |
| jp | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 6 | 5 | -1.39% | 20% | 0 | – | – |
| us | US Momentum Quality | 6 | 5 | -4.70% | 0% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-18T16:26:35+00:00: 5/5 strategies ok (10 skipped)
- **us** finished 2026-12-19T01:28:18+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
