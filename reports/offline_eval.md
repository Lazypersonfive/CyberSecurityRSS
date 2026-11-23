# Offline Strategy Eval

- generated_for: 2026-11-23
- dates: 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12, 2026-11-09, 2026-11-05, 2026-11-02

## Top Issues

- [ai] 2/7 天未满额，累计缺口约 3 条。
- [ai] 中文目标 3/7 天达成。
- [security] 入选 unknown source 4 条，需登记或降权。
- [ai_security] 入选 unknown source 2 条，需登记或降权。
- [ai] 入选 unknown source 2 条，需登记或降权。

## Board Health

| Board | Name | Days | Avg Selected | Target | Full Days | Avg CN | CN Target | Obs Min CN | CN OK Days | Avg GN | Max GN | Unknown | Avg Final | Merged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | AI 前沿 | 7 | 14.6 | 15 | 5/7 | 4.1 | 5 | 3 | 3/7 | 1.9 | 3 | 2 | 7.8 | 40 |
| ai_security | AI 安全 | 7 | 10.0 | 10 | 7/7 | 3.7 | 2 | 2 | 7/7 | 0.1 | 2 | 2 | 8.2 | 8 |
| finance | 金融科技 | 7 | 10.0 | 10 | 7/7 | 2.6 | 2 | 2 | 7/7 | 0.9 | 3 | 0 | 7.8 | 1 |
| security | 安全 | 7 | 15.0 | 15 | 7/7 | 7.9 | 6 | 6 | 7/7 | 0.0 | 1 | 4 | 8.8 | 19 |

## Source Mix

| Board | T1 | T1.5 | T2 | Unknown | Official | X | Google News | CN Expert | Community |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 9 | 19 | 72 | 2 | 9 | 36 | 13 | 1 | 0 |
| ai_security | 16 | 0 | 52 | 2 | 13 | 5 | 1 | 25 | 2 |
| finance | 14 | 3 | 53 | 0 | 14 | 3 | 6 | 0 | 0 |
| security | 19 | 0 | 82 | 4 | 18 | 5 | 0 | 54 | 0 |

## Target Misses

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
- 2026-11-02 security：selected 15/15，中文 6/6，unknown 1
- 2026-11-02 ai：selected 14/15，中文 5/5

## Read This

- `Full Days` 低说明该板块供给或 caps 仍不足。
- `CN OK Days` 低说明中文源目标没有稳定满足，应优先检查源池而不是继续调 prompt。
- `Unknown > 0` 必须先登记或降权；否则 final_score 无法稳定接管。
