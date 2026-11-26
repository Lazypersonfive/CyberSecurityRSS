# Source Registry Audit

- generated_for: 2026-11-26
- dates: 2026-11-26, 2026-11-23, 2026-11-16, 2026-11-13, 2026-11-12, 2026-11-09, 2026-11-05

## Board Coverage

| Board | Items | T1 | T1.5 | T2 | Unknown | Google News | Official | X | CN Expert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ai | 103 | 10 | 20 | 71 | 2 | 13 | 10 | 36 | 2 |
| ai_security | 70 | 17 | 0 | 51 | 2 | 0 | 13 | 4 | 26 |
| finance | 70 | 15 | 2 | 53 | 0 | 6 | 15 | 2 | 0 |
| security | 105 | 20 | 0 | 82 | 3 | 0 | 17 | 5 | 54 |

## Unknown Selected Sources

| Source | Count | Boards | Latest Example |
|---|---:|---|---|
| `machinelearning.apple.com` | 2 | ai | [苹果推出Depth Pro 2：兼顾清晰度与时间一致性的全分辨率单目深度估计](https://machinelearning.apple.com/research/depth-pro-2-monocular) |
| `bestwing.me` | 1 | ai_security | [ZeroMDASH：基于领域自适应的Agent-Native通用漏洞挖掘工程实践](https://bestwing.me/zeromdash-agent-native-vulnerability-mining.html) |
| `blog.nsfocus.net` | 1 | security | [Linux内核IPv4 TCP模块存在释放后重用高危漏洞CVE-2026-98432](https://blog.nsfocus.net/linux%e5%86%85%e6%a0%b8ipv4-tcp%e9%87%8a%e6%94%be%e5%90%8e%e9%87%8d%e7%94%a8%e6%bc%8f%e6%b4%9e%ef%bc%88cve-2026-98432%ef%bc%89%e9%80%9a%e5%91%8a/) |
| `paddo.dev` | 1 | ai_security | [AI推动漏洞挖掘成本降低：CVE数量由1月的4302个飙升至10月的17052个](https://paddo.dev/blog/the-haystack-tripled/) |
| `shubs.io` | 1 | security | [研究人员发现某知名汽车品牌遥控解锁机制漏洞，可导致全球多款车型被远程任意解锁](https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/) |
| `threatninja.net` | 1 | security | [SSHole漏洞分析：Alpine Linux系统OpenSSH密码认证绕过](https://threatninja.net/sshole-alpine-ssh-password-authentication-bypass/) |

## Review Rule

- 入选条目出现 `Unknown` 时，优先判断是否应加入 `source_registry.yaml`。
- 如果是低质源，不要登记为高权重；应在后续 source policy / OPML 中降权或移除。
- AIHOT 原则：信源分层由代码和人工维护，不交给 LLM 临场判断。
