# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-25T02:41:00+00:00 · 255 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 8 | 15 | +1.68% | 67% | 0 | – | – |
| cn | 均衡多因子 | 11 | 30 | +0.43% | 50% | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 8 | 15 | -0.89% | 27% | 0 | – | – |
| cn | 蓝筹收益质量 | 11 | 30 | +0.67% | 53% | 0 | – | – |
| cn | 资金热度 [AI] | 8 | 15 | +0.08% | 40% | 0 | – | – |
| cn | 资金热度 | 11 | 30 | -1.47% | 43% | 0 | – | – |
| cn | 双低选股 [AI] | 8 | 15 | +1.04% | 67% | 0 | – | – |
| cn | 双低选股 | 11 | 30 | +1.65% | 70% | 0 | – | – |
| cn | 低波质量 [AI] | 8 | 15 | -1.41% | 33% | 0 | – | – |
| cn | 低波质量 | 11 | 30 | -1.02% | 43% | 0 | – | – |
| cn | 趋势质量 [AI] | 8 | 15 | +1.13% | 40% | 0 | – | – |
| cn | 趋势质量 | 11 | 30 | +0.58% | 40% | 0 | – | – |
| cn | 超跌反转 [AI] | 8 | 15 | +1.73% | 60% | 0 | – | – |
| cn | 超跌反转 | 11 | 30 | +0.78% | 43% | 0 | – | – |
| cn | 稳健价值 [AI] | 8 | 15 | +0.37% | 53% | 0 | – | – |
| cn | 稳健价值 | 11 | 30 | +0.99% | 53% | 0 | – | – |
| cn | 缩量回踩 [AI] | 8 | 15 | -1.05% | 47% | 0 | – | – |
| cn | 缩量回踩 | 11 | 30 | -1.11% | 33% | 0 | – | – |
| cn | 放量突破 [AI] | 8 | 15 | -2.56% | 13% | 0 | – | – |
| cn | 放量突破 | 11 | 23 | -1.67% | 17% | 0 | – | – |
| hk | 全球低估值 | 9 | 15 | +2.80% | 87% | 0 | – | – |
| in | 全球低估值 | 9 | 20 | -0.05% | 50% | 0 | – | – |
| jp | 全球低估值 | 9 | 15 | -0.96% | 40% | 0 | – | – |
| kr | 全球低估值 | 9 | 15 | -1.89% | 20% | 0 | – | – |
| tw | 全球低估值 | 9 | 15 | -0.88% | 47% | 0 | – | – |
| us | 全球低估值 | 10 | 19 | +0.89% | 63% | 0 | – | – |
| us | US Momentum Quality | 10 | 20 | -1.15% | 35% | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 2 | – | – | – | – | – |
| blue_chip_income | 0 / 2 | – | – | – | – | – |
| capital_heat | 0 / 2 | – | – | – | – | – |
| dual_low | 0 / 2 | – | – | – | – | – |
| low_volatility_quality | 0 / 2 | – | – | – | – | – |
| momentum_quality | 0 / 2 | – | – | – | – | – |
| oversold_reversal | 0 / 2 | – | – | – | – | – |
| quality_value | 0 / 2 | – | – | – | – | – |
| shrink_pullback | 0 / 2 | – | – | – | – | – |
| volume_breakout | 0 / 2 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-24T17:24:25+00:00: 0/0 strategies ok (15 skipped)
- **us** finished 2026-12-25T02:40:54+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
