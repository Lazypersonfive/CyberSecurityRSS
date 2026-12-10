# Offline Strategy Eval

- generated_for: 2026-12-10
- dates: 2026-12-10, 2026-12-07, 2026-12-04, 2026-11-30, 2026-11-26, 2026-11-23, 2026-11-16

## Top Issues

- [ai] 中文目标 4/7 天达成。
- [security] 入选 unknown source 5 条，需登记或降权。
- [ai_security] 入选 unknown source 4 条，需登记或降权。
- [ai] 入选 unknown source 3 条，需登记或降权。

## Board Health

| Board | Name | Days | Avg Selected | Target | Full Days | Avg CN | CN Target | Obs Min CN | CN OK Days | Avg GN | Max GN | Unknown | Avg Final | Merged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | AI 前沿 | 7 | 15.0 | 15 | 7/7 | 4.4 | 5 | 3 | 4/7 | 1.6 | 3 | 3 | 7.7 | 37 |
| ai_security | AI 安全 | 7 | 10.0 | 10 | 7/7 | 4.7 | 2 | 3 | 7/7 | 0.1 | 2 | 4 | 8.6 | 2 |
| finance | 金融科技 | 7 | 10.0 | 10 | 7/7 | 2.6 | 2 | 2 | 7/7 | 0.9 | 3 | 0 | 8.1 | 4 |
| security | 安全 | 7 | 15.0 | 15 | 7/7 | 8.4 | 6 | 6 | 7/7 | 0.0 | 1 | 5 | 8.6 | 14 |

## Source Mix

| Board | T1 | T1.5 | T2 | Unknown | Official | X | Google News | CN Expert | Community |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 8 | 17 | 77 | 3 | 8 | 38 | 11 | 3 | 0 |
| ai_security | 12 | 2 | 52 | 4 | 7 | 5 | 1 | 32 | 1 |
| finance | 18 | 2 | 50 | 0 | 18 | 2 | 6 | 0 | 0 |
| security | 15 | 0 | 85 | 5 | 13 | 2 | 0 | 58 | 0 |

## Target Misses

- 2026-12-10 security：selected 15/15，中文 8/6，unknown 2
- 2026-12-10 ai_security：selected 10/10，中文 6/2，unknown 1
- 2026-12-07 ai：selected 15/15，中文 5/5，unknown 1
- 2026-12-04 ai_security：selected 10/10，中文 3/2，unknown 1
- 2026-12-04 ai：selected 15/15，中文 3/5，unknown 1
- 2026-11-30 security：selected 15/15，中文 10/6，unknown 3
- 2026-11-30 ai_security：selected 10/10，中文 4/2，unknown 2
- 2026-11-26 ai：selected 15/15，中文 4/5
- 2026-11-23 ai：selected 15/15，中文 4/5，unknown 1

## Read This

- `Full Days` 低说明该板块供给或 caps 仍不足。
- `CN OK Days` 低说明中文源目标没有稳定满足，应优先检查源池而不是继续调 prompt。
- `Unknown > 0` 必须先登记或降权；否则 final_score 无法稳定接管。
