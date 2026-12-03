# Offline Strategy Eval

- generated_for: 2026-12-04
- dates: 2026-12-04, 2026-11-30, 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12

## Top Issues

- [ai] 中文目标 2/7 天达成。
- [security] 入选 unknown source 4 条，需登记或降权。
- [ai_security] 入选 unknown source 3 条，需登记或降权。
- [ai] 入选 unknown source 3 条，需登记或降权。

## Board Health

| Board | Name | Days | Avg Selected | Target | Full Days | Avg CN | CN Target | Obs Min CN | CN OK Days | Avg GN | Max GN | Unknown | Avg Final | Merged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | AI 前沿 | 7 | 15.0 | 15 | 7/7 | 3.9 | 5 | 3 | 2/7 | 1.4 | 3 | 3 | 7.8 | 42 |
| ai_security | AI 安全 | 7 | 10.0 | 10 | 7/7 | 4.3 | 2 | 3 | 7/7 | 0.1 | 2 | 3 | 8.7 | 1 |
| finance | 金融科技 | 7 | 10.0 | 10 | 7/7 | 2.6 | 2 | 2 | 7/7 | 0.7 | 3 | 0 | 7.9 | 4 |
| security | 安全 | 7 | 15.0 | 15 | 7/7 | 8.0 | 6 | 6 | 7/7 | 0.0 | 1 | 4 | 8.7 | 15 |

## Source Mix

| Board | T1 | T1.5 | T2 | Unknown | Official | X | Google News | CN Expert | Community |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 6 | 19 | 77 | 3 | 6 | 39 | 10 | 2 | 0 |
| ai_security | 15 | 1 | 51 | 3 | 12 | 6 | 1 | 29 | 2 |
| finance | 18 | 2 | 50 | 0 | 18 | 2 | 5 | 0 | 0 |
| security | 21 | 0 | 80 | 4 | 18 | 2 | 0 | 56 | 0 |

## Target Misses

- 2026-12-04 ai_security：selected 10/10，中文 3/2，unknown 1
- 2026-12-04 ai：selected 15/15，中文 3/5，unknown 1
- 2026-11-30 security：selected 15/15，中文 10/6，unknown 3
- 2026-11-30 ai_security：selected 10/10，中文 4/2，unknown 2
- 2026-11-26 ai：selected 15/15，中文 4/5
- 2026-11-23 ai：selected 15/15，中文 4/5，unknown 1
- 2026-11-13 security：selected 15/15，中文 7/6，unknown 1
- 2026-11-13 ai：selected 15/15，中文 3/5，unknown 1
- 2026-11-12 ai：selected 15/15，中文 3/5

## Read This

- `Full Days` 低说明该板块供给或 caps 仍不足。
- `CN OK Days` 低说明中文源目标没有稳定满足，应优先检查源池而不是继续调 prompt。
- `Unknown > 0` 必须先登记或降权；否则 final_score 无法稳定接管。
