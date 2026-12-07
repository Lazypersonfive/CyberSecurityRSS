# Source Registry Audit

- generated_for: 2026-12-07
- dates: 2026-12-07, 2026-12-04, 2026-11-30, 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 105 | 6 | 17 | 78 | 4 | 12 | 6 | 37 | 2 |
| ai_security | 70 | 14 | 2 | 51 | 3 | 1 | 10 | 5 | 31 |
| finance | 70 | 19 | 2 | 49 | 0 | 6 | 19 | 2 | 0 |
| security | 105 | 16 | 0 | 85 | 4 | 0 | 14 | 2 | 58 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `machinelearning.apple.com` | 4 | ai | [苹果提出CoRe模型：联合学习图像与文本的上下文表征](https://machinelearning.apple.com/research/core-contextual-representations) |
| `cxsecurity.com` | 3 | ai_security, security | [Ruflo MCP Bridge 3.16.2 版本存在未授权远程代码执行漏洞](https://cxsecurity.com/issue/WLB-2026110010) |
| `bughunters.google.com` | 1 | ai_security | [Google 解析 AI 代理困惑代理人漏洞：仅靠系统提示词护栏难以有效防御](https://bughunters.google.com/blog/defending-the-confused-deputy) |
| `cnxct.com` | 1 | ai_security | [OpenAI与思科推出Shirudo引发关于应用运行时热修复的探讨](https://www.cnxct.com/how-defense-can-keep-up-with-ai-attacks/) |
| `paddo.dev` | 1 | security | [一周内多起供应链投毒与账号劫持事件波及 Optimizely、1Password 及微软 PyPI 包](https://paddo.dev/blog/nobody-broke-in/) |
| `threatninja.net` | 1 | security | [SSHole漏洞分析：Alpine Linux系统OpenSSH密码认证绕过](https://threatninja.net/sshole-alpine-ssh-password-authentication-bypass/) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
