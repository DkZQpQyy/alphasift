# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://dkzqpqyy.github.io/alphasift/ · Code: [DkZQpQyy/alphasift](https://github.com/DkZQpQyy/alphasift) · Updated 2026-12-22T03:24:55+00:00 · 174 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 5 | 15 | +1.68% | 67% | 0 | – | – |
| cn | 均衡多因子 | 8 | 15 | +2.97% | 67% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 5 | 15 | -0.89% | 27% | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 15 | -0.87% | 27% | 0 | – | – |
| cn | 资金热度 [AI] | 5 | 15 | +0.08% | 40% | 0 | – | – |
| cn | 资金热度 | 8 | 15 | +0.28% | 40% | 0 | – | – |
| cn | 双低选股 [AI] | 5 | 15 | +1.04% | 67% | 0 | – | – |
| cn | 双低选股 | 8 | 15 | +1.35% | 73% | 0 | – | – |
| cn | 低波质量 [AI] | 5 | 15 | -1.41% | 33% | 0 | – | – |
| cn | 低波质量 | 8 | 15 | -2.57% | 20% | 0 | – | – |
| cn | 趋势质量 [AI] | 5 | 15 | +1.13% | 40% | 0 | – | – |
| cn | 趋势质量 | 8 | 15 | +0.36% | 40% | 0 | – | – |
| cn | 超跌反转 [AI] | 5 | 15 | +1.73% | 60% | 0 | – | – |
| cn | 超跌反转 | 8 | 15 | +1.31% | 40% | 0 | – | – |
| cn | 稳健价值 [AI] | 5 | 15 | +0.37% | 53% | 0 | – | – |
| cn | 稳健价值 | 8 | 15 | +0.35% | 47% | 0 | – | – |
| cn | 缩量回踩 [AI] | 5 | 15 | -1.05% | 47% | 0 | – | – |
| cn | 缩量回踩 | 8 | 15 | -1.85% | 27% | 0 | – | – |
| cn | 放量突破 [AI] | 5 | 15 | -2.56% | 13% | 0 | – | – |
| cn | 放量突破 | 8 | 15 | -2.59% | 7% | 0 | – | – |
| hk | 全球低估值 | 6 | 5 | +3.40% | 100% | 0 | – | – |
| in | 全球低估值 | 6 | 5 | -0.45% | 40% | 0 | – | – |
| jp | 全球低估值 | 6 | 5 | -2.48% | 20% | 0 | – | – |
| kr | 全球低估值 | 6 | 5 | -4.85% | 0% | 0 | – | – |
| tw | 全球低估值 | 6 | 5 | -3.18% | 0% | 0 | – | – |
| us | 全球低估值 | 7 | 10 | +0.17% | 50% | 0 | – | – |
| us | US Momentum Quality | 7 | 10 | -4.51% | 10% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-21T19:54:07+00:00: 5/5 strategies ok (10 skipped)
- **us** finished 2026-12-22T03:24:33+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
