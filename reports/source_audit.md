# Source Registry Audit

- generated_for: 2026-12-14
- dates: 2026-12-14, 2026-12-10, 2026-12-07, 2026-12-04, 2026-11-30, 2026-11-26, 2026-11-23

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 105 | 10 | 18 | 74 | 3 | 10 | 10 | 39 | 5 |
| ai_security | 70 | 13 | 2 | 51 | 4 | 1 | 7 | 5 | 30 |
| finance | 70 | 20 | 2 | 48 | 0 | 6 | 20 | 2 | 0 |
| security | 105 | 20 | 0 | 80 | 5 | 0 | 18 | 2 | 57 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `cxsecurity.com` | 3 | ai_security, security | [Ruflo MCP Bridge 3.16.2 版本存在未授权远程代码执行漏洞](https://cxsecurity.com/issue/WLB-2026110010) |
| `machinelearning.apple.com` | 3 | ai | [苹果提出CoRe模型：联合学习图像与文本的上下文表征](https://machinelearning.apple.com/research/core-contextual-representations) |
| `bughunters.google.com` | 1 | ai_security | [Google 解析 AI 代理困惑代理人漏洞：仅靠系统提示词护栏难以有效防御](https://bughunters.google.com/blog/defending-the-confused-deputy) |
| `cnxct.com` | 1 | ai_security | [OpenAI与思科推出Shirudo引发关于应用运行时热修复的探讨](https://www.cnxct.com/how-defense-can-keep-up-with-ai-attacks/) |
| `doublepulsar.com` | 1 | ai_security | [研究人员利用 AI 辅助发现微软 IIS 远程代码执行漏洞 CVE-2026-142748（NemesIIS）](https://doublepulsar.com/nemesiis-the-first-real-and-impactful-ai-assisted-security-vulnerability-d9ba7ec8c380?source=rss-7db6d2df42a6------2) |
| `github.security.telekom.com` | 1 | security | [XWiki 存在未授权 HQL 注入漏洞（CVE-2026-61689）可致数据库提取](https://github.security.telekom.com/2026/12/hql-injection-in-xwiki-instances.html) |
| `govuln.com` | 1 | security | [TCP/IP协议栈中发现“Use-After-Rebirth”本地提权漏洞类别](https://govuln.com/news/url/6yvW) |
| `paddo.dev` | 1 | security | [一周内多起供应链投毒与账号劫持事件波及 Optimizely、1Password 及微软 PyPI 包](https://paddo.dev/blog/nobody-broke-in/) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
