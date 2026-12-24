<div align="center">

<img src="https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/mark.svg" width="80" alt="">

# Ascend AI Ops

**沿业务路径，联合管理网络、存储、文件系统与异构算力。**

面向运营商的自主运营与训推优化原型，优先适配昇腾。

[系统架构](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/global-ops.md)　·　[推理部署 · Ascend Serving](https://github.com/ascend-ai-ops/ascend-serving)　·　[项目总入口](https://github.com/ascend-ai-ops/ascend-ai-ops)　·　[验证记录](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/VALIDATION.md)　·　[项目路线](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/AI-Ops.md)

</div>

## 七层架构

[跨域架构与六层 RSI 研究路线](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/domain-evolution.md)把网元、设备、挂载和业务任务放在同一条依赖路径上。当前已验证隔离 CPU 训推和临时文件恢复，网络与存储设备仍使用模拟输入。

[两代提案方法的留出对照](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/held-method.md)记录了两轮实测、否决原因与回退建议。

[![七层目标架构与两级 RSI 反馈回路](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/overview.png)](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/overview.png)

## 视频讲解

| [![全域算力管理](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/films/01-Global-Ops.jpg)](https://ascend-ai-ops.github.io/ascend-ai-ops/#architecture) | [![天翼云的一天](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/films/02-CTYun-Day.jpg)](https://ascend-ai-ops.github.io/ascend-ai-ops/#operator) |
| :--- | :--- |
| [▶ 架构与运行机制](https://ascend-ai-ops.github.io/ascend-ai-ops/#architecture) · 03:25 | [▶ 天翼云的一天](https://ascend-ai-ops.github.io/ascend-ai-ops/#operator) · 02:33 |
| 推理与训练争用算力时，如何分配资源、评估收益和切换人工审批？ | 内部装维、企业模型服务和算力租赁，如何分别调度与隔离？ |

两支视频展示目标设计。天翼云场景基于公开资料推演，尚未在客户现场验证。[查看验证进度](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/VALIDATION.md)

[项目仓库目录](https://github.com/ascend-ai-ops/ascend-ai-ops#全部仓库)　·　[执行路径与反馈机制](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/architecture.pdf)　·　[参与讨论](https://github.com/ascend-ai-ops/ascend-ai-ops/issues)

[工程原则](https://github.com/ascend-ai-ops/.github/blob/main/AGENTS.md) · [组织资料使用声明 / Notice to Anthropic](https://github.com/ascend-ai-ops/.github/blob/main/ANTHROPIC-POLICY.md)

有权授权的自研内容采用 [MIT + NO CLAUDE（MITNC-1.0）](https://github.com/ascend-ai-ops/.github/blob/main/LICENSE)。各仓适用范围以仓内许可为准，上游和第三方内容保留原许可。
