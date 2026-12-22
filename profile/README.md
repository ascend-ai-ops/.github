<div align="center">

<img src="https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/mark.svg" width="80" alt="">

# Ascend AI Ops

**让在线推理和模型训练用好同一批算力。**

面向异构集群的安全运营、模型部署与训推优化框架，优先适配昇腾。

[系统架构](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/global-ops.md)　·　[推理部署 · Ascend Serving](https://github.com/ascend-ai-ops/ascend-serving)　·　[项目总入口](https://github.com/ascend-ai-ops/ascend-ai-ops)　·　[验证记录](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/VALIDATION.md)　·　[项目路线](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/AI-Ops.md)

</div>

## 七层架构

从客户的隔离要求、响应时限和训练目标出发，统一调度算力。各层分别优化引擎、算子和运行环境，再按全局收益和风险决定是否采用改动。

[![七层目标架构与两级 RSI 反馈回路](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/overview.png)](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/overview.png)

## 视频讲解

| [![全域算力管理](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/films/01-Global-Ops.jpg)](https://ascend-ai-ops.github.io/ascend-ai-ops/#architecture) | [![天翼云的一天](https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/films/02-CTYun-Day.jpg)](https://ascend-ai-ops.github.io/ascend-ai-ops/#operator) |
| :--- | :--- |
| [▶ 架构与运行机制](https://ascend-ai-ops.github.io/ascend-ai-ops/#architecture) · 03:25 | [▶ 天翼云的一天](https://ascend-ai-ops.github.io/ascend-ai-ops/#operator) · 02:33 |
| 推理与训练争用算力时，如何分配资源、评估收益和切换人工审批？ | 内部装维、企业模型服务和算力租赁，如何分别调度与隔离？ |

两支视频展示目标设计。天翼云场景基于公开资料推演，尚未在客户现场验证。[查看验证进度](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/VALIDATION.md)

[项目仓库目录](https://github.com/ascend-ai-ops/ascend-ai-ops#全部仓库)　·　[执行路径与反馈机制](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/architecture.pdf)　·　[参与讨论](https://github.com/ascend-ai-ops/ascend-ai-ops/issues)
