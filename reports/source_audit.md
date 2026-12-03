# Source Registry Audit

- generated_for: 2026-12-04
- dates: 2026-12-04, 2026-11-30, 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 105 | 6 | 19 | 77 | 3 | 10 | 6 | 39 | 2 |
| ai_security | 70 | 15 | 1 | 51 | 3 | 1 | 12 | 6 | 29 |
| finance | 70 | 18 | 2 | 50 | 0 | 5 | 18 | 2 | 0 |
| security | 105 | 21 | 0 | 80 | 4 | 0 | 18 | 2 | 56 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `cxsecurity.com` | 3 | ai_security, security | [Ruflo MCP Bridge 3.16.2 版本存在未授权远程代码执行漏洞](https://cxsecurity.com/issue/WLB-2026110010) |
| `machinelearning.apple.com` | 3 | ai | [苹果研究团队推出FastFrames自回归视频扩散模型，实现交互级低延迟生成](https://machinelearning.apple.com/research/fastframes-video-generation) |
| `bughunters.google.com` | 1 | ai_security | [Google 解析 AI 代理困惑代理人漏洞：仅靠系统提示词护栏难以有效防御](https://bughunters.google.com/blog/defending-the-confused-deputy) |
| `cnxct.com` | 1 | ai_security | [OpenAI与思科推出Shirudo引发关于应用运行时热修复的探讨](https://www.cnxct.com/how-defense-can-keep-up-with-ai-attacks/) |
| `paddo.dev` | 1 | security | [一周内多起供应链投毒与账号劫持事件波及 Optimizely、1Password 及微软 PyPI 包](https://paddo.dev/blog/nobody-broke-in/) |
| `threatninja.net` | 1 | security | [SSHole漏洞分析：Alpine Linux系统OpenSSH密码认证绕过](https://threatninja.net/sshole-alpine-ssh-password-authentication-bypass/) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
