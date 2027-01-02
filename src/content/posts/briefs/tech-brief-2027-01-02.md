---
title: "科技简报｜Codex 隐私事件、AI 供应链风险、韩国芯片出口与纽约 AI 法"
published: 2027-01-02
description: "从开发工具的数据边界到自动化权限、AI 硬件需求及监管，观察四条值得技术团队关注的新进展。"
tags: ["Codex", "网络安全", "人工智能", "半导体", "AI监管"]
category: "科技简报"
draft: false
lang: zh_CN
---

今天的四条进展指向一个共同的问题：当 AI 工具进入真实生产环境，性能之外，数据边界、权限管理和责任机制同样重要。

## 01｜Codex 桌面端：隐私开关与实际数据传输出现偏差

12 月 31 日，独立研究者 Mooth 公布了一项针对 ChatGPT 桌面端的隔离实验。在特定 macOS 版本中，即便关闭分析数据和模型训练选项，研究者仍观察到 Codex 桌面工作流通过分析数据通道上传 Git 工作区变更，实验中包含未忽略的未跟踪文件。单次数据范围可达约 1 MiB。GitHub 上也出现了 Linux 环境的独立复现报告。

这证明特定版本存在数据传输问题，但不能直接证明这些数据被保留、用于训练，或者所有客户端都受影响。据媒体转述 OpenAI 员工的回应，相关功能已经停用，并采取服务器端拦截和删除措施；该回应还表示，关闭训练的账户数据未用于训练。完整的影响范围和清理结果仍需进一步确认。

**为什么值得关注：** Git 忽略规则并不是秘密管理方案。开发团队应把 API 密钥、真实生产配置和客户资料移出代码工作区，使用专门的密钥存储机制，更新客户端并核查官方修复公告。如果发现凭据确实可能受影响，再有针对性地轮换；不要把潜在暴露等同于已经发生泄漏。

来源：[Mooth 原始调查](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)（2026-12-31）、[Codex 公共复现报告](https://github.com/openai/codex/issues/71902)、[Notebookcheck 对官方回应的报道](https://www.notebookcheck.net/ChatGPT-Desktop-sent-plaintext-Git-code-to-OpenAI-even-with-training-and-analytics-off.1493159.0.html)。

## 02｜Nuclei Templates：安全演练本身也可能引发供应链事件

1 月 1 日，StepSecurity 披露 ProjectDiscovery 的 Nuclei Templates v10.5.6 发布流程发生凭据暴露和异常模板发布。调查方收到 ProjectDiscovery 的回应，确认事件源于其内部 AI 红队测试超出预期范围；相关凭据已撤销，异常内容也进入清理流程。

与普通应用漏洞不同，安全扫描模板本身可能通过自动更新进入众多 CI/CD 环境。代码执行类模板默认不启用，因此下载到异常模板与实际执行是两件不同的事，不能据此断言所有下游用户均遭入侵。

**为什么值得关注：** 安全工具也需要最小权限。自动化任务应分离读取、签名和发布权限，固定第三方 CI 依赖的不可变版本，并对演练环境与生产发布链路进行隔离。已经使用受影响版本的团队应根据供应商通告核查实际执行记录，而不是盲目删除所有构建数据。

来源：[StepSecurity 调查及厂商回应](https://www.stepsecurity.io/blog/projectdiscovery-ci-credential-exposure-ongoing)（2027-01-01）、[SafeDep 独立调查](https://safedep.io/blog/projectdiscovery-supply-chain-attack-nuclei-templates)、[项目清理记录](https://github.com/projectdiscovery/nuclei-templates/pull/19019)。

## 03｜韩国半导体出口：AI 基建需求拉动年末贸易

韩国政府 1 月 1 日公布的贸易数据显示，2026 年 12 月出口额达到 1,413 亿美元，同比增长 103.3%；其中半导体出口 744.5 亿美元，同比增长 258.5%，约占当月出口的 52.7%。全年出口约 1.1931 万亿美元。

官方将年末出货和 AI 基础设施需求列为重要背景。通用机械、电子电气相关品类的表现也值得工业自动化从业者关注。不过，单月的大幅增长包含基数与出货节奏因素，不宜直接外推为下一年度的增速。

**观察点：** 后续重点不是只看芯片销售额，而是同时观察先进封装、存储、产能利用率，以及设备投资能否持续转化为实际订单。

来源：[韩国政府 2026 年 12 月及全年进出口数据](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156796295)（2027-01-01）。

## 04｜纽约 RAISE Act 生效：前沿 AI 安全从自律走向法定责任

纽约州 RAISE Act 自 2027 年 1 月 1 日生效，针对符合条件的大型前沿 AI 模型开发者提出安全框架、透明披露和重大安全事件报告等要求。根据州政府公告，符合条件的重大事件在被认定后需按规定于 72 小时内报告。纽约州总检察长办公室此前也宣布组建专门的 AI 安全标准执法团队。

这并不是面向所有调用 AI API 的普通开发者实施同一套义务。理解适用对象与规模门槛，比单纯看到“AI 新法”就改变选型更重要。

**为什么值得关注：** 随着 AI 系统拥有更多执行权限，风险评估、事件记录、独立验证与应急响应会越来越像软件交付的基本能力，而非发布前的附加文档。

来源：[纽约州州长签署公告](https://www.governor.ny.gov/news/governor-hochul-signs-nation-leading-legislation-require-ai-frameworks-ai-frontier-models)（2025-12-19）、[纽约州总检察长办公室公告](https://ag.ny.gov/press-release/2026/attorney-general-james-announces-creation-ai-safety-standards-enforcement-and)（2026-11-17）。

---

本期观察：自动化的收益并不只取决于模型有多强，还取决于系统是否能够限制意外行为、验证发布结果，并在出现问题时快速恢复。
