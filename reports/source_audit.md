# Source Registry Audit

- generated_for: 2026-11-30
- dates: 2026-11-30, 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12, 2026-11-09

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 105 | 7 | 19 | 77 | 2 | 12 | 7 | 37 | 2 |
| ai_security | 70 | 16 | 1 | 50 | 3 | 1 | 13 | 6 | 28 |
| finance | 70 | 18 | 1 | 51 | 0 | 5 | 18 | 1 | 0 |
| security | 105 | 19 | 0 | 81 | 5 | 0 | 16 | 3 | 59 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `cxsecurity.com` | 3 | ai_security, security | [Ruflo MCP Bridge 3.16.2 版本存在未授权远程代码执行漏洞](https://cxsecurity.com/issue/WLB-2026110010) |
| `machinelearning.apple.com` | 2 | ai | [苹果推出Depth Pro 2：兼顾清晰度与时间一致性的全分辨率单目深度估计](https://machinelearning.apple.com/research/depth-pro-2-monocular) |
| `paddo.dev` | 2 | ai_security, security | [一周内多起供应链投毒与账号劫持事件波及 Optimizely、1Password 及微软 PyPI 包](https://paddo.dev/blog/nobody-broke-in/) |
| `cnxct.com` | 1 | ai_security | [OpenAI与思科推出Shirudo引发关于应用运行时热修复的探讨](https://www.cnxct.com/how-defense-can-keep-up-with-ai-attacks/) |
| `shubs.io` | 1 | security | [研究人员发现某知名汽车品牌遥控解锁机制漏洞，可导致全球多款车型被远程任意解锁](https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/) |
| `threatninja.net` | 1 | security | [SSHole漏洞分析：Alpine Linux系统OpenSSH密码认证绕过](https://threatninja.net/sshole-alpine-ssh-password-authentication-bypass/) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
