<div align="center">

<img src="https://raw.githubusercontent.com/ascend-ai-ops/ascend-ai-ops/codex/platform/docs/mark.svg" width="80" alt="">

# Ascend AI Ops

**让在线推理和模型训练用好同一批算力。**

面向异构集群的运维与训推优化框架，优先适配昇腾。

[系统架构](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/global-ops.md)　·　[项目总入口](https://github.com/ascend-ai-ops/ascend-ai-ops)　·　[验证记录](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/VALIDATION.md)　·　[项目路线](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/AI-Ops.md)

</div>

---

## 一批算力，两种负载

白天，在线问答要及时响应。夜里，训练任务要按时交付。如果两者同时进入高峰，怎样分配资源？

我们先把客户的租户隔离、响应时限和最低训练进度写成约束，再比较调度、推理引擎和算子方案。每次改动都要说明同样的预算能完成多少合格任务，以及效果变差时怎样安全退回。

| 从这里开始 | 可以查看 |
| --- | --- |
| [集群运管](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/observability/README.md) | Ray 如何核对资源租约，监控断开时如何暂停新任务 |
| [引擎与算子](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/upstreams.md) | SGLang、vLLM 和昇腾算子的改动会影响哪些工作负载 |
| [策略演进](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/rsi-loop.pdf) | 如何分别评估局部优化、全局收益和提出方案的方法 |
| [运营商场景](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/operator-scope.md) | 从企业模型接口到算力租赁，客户授权如何限定调度范围 |

## 项目仓库

[总控仓](https://github.com/ascend-ai-ops/ascend-ai-ops) 记录跨仓依赖、验证基线与版本选择。

| 方向 | 代码与实验 |
| --- | --- |
| 集群调度与沙箱 | [ray-ascend](https://github.com/ascend-ai-ops/ray-ascend) · [RSI-Infra](https://github.com/ascend-ai-ops/RSI-Infra) |
| 推理引擎与图下发 | [vllm-ascend](https://github.com/ascend-ai-ops/vllm-ascend) · [vllm-ascend-dispatch-ab](https://github.com/ascend-ai-ops/vllm-ascend-dispatch-ab) |
| 策略训练与评测 | [RSI-Harness](https://github.com/ascend-ai-ops/RSI-Harness) · [inference-rsi](https://github.com/ascend-ai-ops/inference-rsi)（实验暂停） |

## 一个已验证的例子

在单机双容器的 CPU 实验中，头节点跨容器读取了 13 次指标。11 次与工作节点记录一致，2 次因主动关闭端口而被拒绝。采集恢复后，连续两次核对通过才允许开启下一个任务窗口。

[查看实验摘要](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/examples/peer-candidate.json) · [查看总控回归](https://github.com/ascend-ai-ops/ascend-ai-ops/actions/workflows/contract.yml)

当前验证使用合成任务。昇腾实机性能与客户现场运行效果仍待验证。

---

[团队仓库](https://github.com/ascend-ai-ops/ascend-ai-ops#团队仓) · [公共上游](https://github.com/ascend-ai-ops/ascend-ai-ops/blob/codex/platform/docs/upstreams.md) · [参与讨论](https://github.com/ascend-ai-ops/ascend-ai-ops/issues)
