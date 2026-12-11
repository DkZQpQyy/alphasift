# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://dkzqpqyy.github.io/alphasift/ · Code: [DkZQpQyy/alphasift](https://github.com/DkZQpQyy/alphasift) · Updated 2026-12-11T11:39:53+00:00 · 22 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 均衡多因子 | 1 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 资金热度 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 资金热度 | 1 | 0 | – | – | 0 | – | – |
| cn | 双低选股 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 双低选股 | 1 | 0 | – | – | 0 | – | – |
| cn | 低波质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 低波质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 | 1 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 | 1 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 | 1 | 0 | – | – | 0 | – | – |
| cn | 放量突破 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 放量突破 | 1 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 1 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 1 | 0 | – | – | 0 | – | – |

## Latest session

- **asia** finished 2026-12-10T14:13:15+00:00: 10/10 strategies ok
- **us** finished 2026-12-11T11:39:45+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
