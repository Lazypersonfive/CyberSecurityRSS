# Source Registry Audit

- generated_for: 2026-12-24
- dates: 2026-12-24, 2026-12-21, 2026-12-17, 2026-12-14, 2026-12-10, 2026-12-07, 2026-12-04

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 103 | 11 | 17 | 71 | 4 | 12 | 11 | 37 | 5 |
| ai_security | 70 | 13 | 1 | 53 | 3 | 0 | 7 | 3 | 36 |
| finance | 70 | 20 | 1 | 49 | 0 | 7 | 20 | 1 | 0 |
| security | 105 | 24 | 0 | 79 | 2 | 0 | 23 | 2 | 54 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `machinelearning.apple.com` | 4 | ai | [苹果机器学习研究提出利用强化学习协同演进生成式检索器](https://machinelearning.apple.com/research/co-evolving-generative-retriever) |
| `aws.amazon.com` | 1 | ai_security | [AWS 与 OpenAI 合作构建更安全的前沿模型训练环境，防范模型利用漏洞绕过安全控制](https://aws.amazon.com/blogs/security/how-aws-and-openai-created-a-more-secure-training-environment-for-frontier-models/) |
| `bughunters.google.com` | 1 | ai_security | [Google 解析 AI 代理困惑代理人漏洞：仅靠系统提示词护栏难以有效防御](https://bughunters.google.com/blog/defending-the-confused-deputy) |
| `doublepulsar.com` | 1 | ai_security | [研究人员利用 AI 辅助发现微软 IIS 远程代码执行漏洞 CVE-2026-142748（NemesIIS）](https://doublepulsar.com/nemesiis-the-first-real-and-impactful-ai-assisted-security-vulnerability-d9ba7ec8c380?source=rss-7db6d2df42a6------2) |
| `github.security.telekom.com` | 1 | security | [XWiki 存在未授权 HQL 注入漏洞（CVE-2026-61689）可致数据库提取](https://github.security.telekom.com/2026/12/hql-injection-in-xwiki-instances.html) |
| `govuln.com` | 1 | security | [TCP/IP协议栈中发现“Use-After-Rebirth”本地提权漏洞类别](https://govuln.com/news/url/6yvW) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
