# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://dkzqpqyy.github.io/alphasift/ · Code: [DkZQpQyy/alphasift](https://github.com/DkZQpQyy/alphasift) · Updated 2026-12-18T01:36:48+00:00 · 120 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 3 | 5 | +2.59% | 100% | 0 | – | – |
| cn | 均衡多因子 | 6 | 5 | +3.22% | 80% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 3 | 5 | -1.47% | 0% | 0 | – | – |
| cn | 蓝筹收益质量 | 6 | 5 | -1.44% | 0% | 0 | – | – |
| cn | 资金热度 [AI] | 3 | 5 | +2.04% | 40% | 0 | – | – |
| cn | 资金热度 | 6 | 5 | +4.17% | 60% | 0 | – | – |
| cn | 双低选股 [AI] | 3 | 5 | +2.90% | 80% | 0 | – | – |
| cn | 双低选股 | 6 | 5 | +3.02% | 80% | 0 | – | – |
| cn | 低波质量 [AI] | 3 | 5 | -1.43% | 40% | 0 | – | – |
| cn | 低波质量 | 6 | 5 | -2.63% | 20% | 0 | – | – |
| cn | 趋势质量 [AI] | 3 | 5 | +1.90% | 40% | 0 | – | – |
| cn | 趋势质量 | 6 | 5 | -0.33% | 40% | 0 | – | – |
| cn | 超跌反转 [AI] | 3 | 5 | +1.80% | 60% | 0 | – | – |
| cn | 超跌反转 | 6 | 5 | +2.29% | 40% | 0 | – | – |
| cn | 稳健价值 [AI] | 3 | 5 | +0.32% | 80% | 0 | – | – |
| cn | 稳健价值 | 6 | 5 | -1.80% | 40% | 0 | – | – |
| cn | 缩量回踩 [AI] | 3 | 5 | -0.98% | 40% | 0 | – | – |
| cn | 缩量回踩 | 6 | 5 | -1.63% | 20% | 0 | – | – |
| cn | 放量突破 [AI] | 3 | 5 | -3.40% | 0% | 0 | – | – |
| cn | 放量突破 | 6 | 5 | -3.40% | 0% | 0 | – | – |
| hk | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 5 | 0 | – | – | 0 | – | – |

## Latest session

- **asia** finished 2026-12-17T16:47:55+00:00: 5/5 strategies ok (10 skipped)
- **us** finished 2026-12-18T01:36:41+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
