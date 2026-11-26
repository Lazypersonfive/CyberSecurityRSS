# Offline Strategy Eval

- generated_for: 2026-11-26
- dates: 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12, 2026-11-09, 2026-11-05

## Top Issues

- [ai] 1/7 天未满额，累计缺口约 2 条。
- [ai] 中文目标 2/7 天达成。
- [security] 入选 unknown source 3 条，需登记或降权。
- [ai_security] 入选 unknown source 2 条，需登记或降权。
- [ai] 入选 unknown source 2 条，需登记或降权。

## Board Health

| Board | Name | Days | Avg Selected | Target | Full Days | Avg CN | CN Target | Obs Min CN | CN OK Days | Avg GN | Max GN | Unknown | Avg Final | Merged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | AI 前沿 | 7 | 14.7 | 15 | 6/7 | 4.0 | 5 | 3 | 2/7 | 1.9 | 3 | 2 | 7.9 | 40 |
| ai_security | AI 安全 | 7 | 10.0 | 10 | 7/7 | 3.9 | 2 | 2 | 7/7 | 0.0 | 2 | 2 | 8.3 | 7 |
| finance | 金融科技 | 7 | 10.0 | 10 | 7/7 | 2.6 | 2 | 2 | 7/7 | 0.9 | 3 | 0 | 7.7 | 3 |
| security | 安全 | 7 | 15.0 | 15 | 7/7 | 7.9 | 6 | 6 | 7/7 | 0.0 | 1 | 3 | 8.8 | 20 |

## Source Mix

| Board | T1 | T1.5 | T2 | Unknown | Official | X | Google News | CN Expert | Community |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 10 | 20 | 71 | 2 | 10 | 36 | 13 | 2 | 0 |
| ai_security | 17 | 0 | 51 | 2 | 13 | 4 | 0 | 26 | 2 |
| finance | 15 | 2 | 53 | 0 | 15 | 2 | 6 | 0 | 0 |
| security | 20 | 0 | 82 | 3 | 17 | 5 | 0 | 54 | 0 |

## Target Misses

- 2026-11-26 ai：selected 15/15，中文 4/5
- 2026-11-23 ai：selected 15/15，中文 4/5，unknown 1
- 2026-11-13 security：selected 15/15，中文 7/6，unknown 1
- 2026-11-13 ai：selected 15/15，中文 3/5，unknown 1
- 2026-11-12 ai：selected 15/15，中文 3/5
- 2026-11-09 security：selected 15/15，中文 9/6，unknown 1
- 2026-11-09 ai_security：selected 10/10，中文 2/2，unknown 1
- 2026-11-09 ai：selected 15/15，中文 4/5
- 2026-11-05 security：selected 15/15，中文 6/6，unknown 1
- 2026-11-05 ai_security：selected 10/10，中文 2/2，unknown 1
- 2026-11-05 ai：selected 13/15，中文 5/5

## Read This

- `Full Days` 低说明该板块供给或 caps 仍不足。
- `CN OK Days` 低说明中文源目标没有稳定满足，应优先检查源池而不是继续调 prompt。
- `Unknown > 0` 必须先登记或降权；否则 final_score 无法稳定接管。
