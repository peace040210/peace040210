## AI 应用开发 · 多智能体系统

我用 Python 和 FastAPI 构建多智能体应用，关注意图识别、检索增强生成（RAG）和工具调用的可靠性。

### [栖步 · Personal Health Agent](https://github.com/peace040210/personal-health-agent)

> 昨晚睡了多久？ → 那深睡呢？ → 改查前晚的。

在我开发的睡眠与运动助手「栖步」里，第二问沿用昨晚的日期，改查深睡时长。第三问只改日期，仍然查深睡。

我将数据分析、证据检索和健康教练分别交给三个 Agent，由[编排器](https://github.com/peace040210/personal-health-agent/blob/main/health_agent/orchestrator.py)按问题选择执行顺序。系统独立复算统计结果，逐字核对引文，并在用户确认后将行动计划写入 SQLite。

| 我想验证的问题 | 实验与结果 |
| --- | --- |
| [哪些请求需要模型判断？](https://github.com/peace040210/personal-health-agent/blob/main/experiments/intent_experiment/README.md#十类中文路由评测) | 固定 LoRA 权重，重构十类意图路由与参数提取。1,031 条中文开发题同题回归，意图准确率从 **63.72% 提升至 95.05%**，触发本地分类器的请求从 **168 条降至 10 条**。 |
| [微调能改善意图识别吗？](https://github.com/peace040210/personal-health-agent/blob/main/experiments/intent_experiment/README.md#云端-4b-实验) | 在 140 条新场景合成样本上，Qwen3-4B 经 LoRA 微调后，五类意图准确率从 **89.3% 提升到 96.4%**。 |
| [重排能解决哪些检索错误？](https://github.com/peace040210/personal-health-agent/blob/main/experiments/retrieval_benchmark/README.md) | 在 MedicalRetrieval 的 1,000 道中文开发题上，BM25 加 BGE 重排后，前三命中率从 **32.1% 提升至 38.0%**。剩余 620 道未命中题中，615 道的标注文档未进入候选。 |
| [栖步怎样从答错的问题中学习？](https://github.com/peace040210/personal-health-agent/blob/main/docs/guide.md#对话中的-skill-自进化) | DeepSeek V4.1 Flash 根据失败案例生成或修订 Skill，本地复算和回归检查通过后自动启用，支持回滚。在 [544 道 LifeAgentBench 中文改编题](https://github.com/peace040210/personal-health-agent/blob/main/experiments/live_chat_benchmark/README.md)上，聊天接口回归测试正确率从 **93.20% 提升至 95.77%**。修复的 14 道题均为睡眠极值查询。 |
| [离线 Skill 搜索怎样改进检索？](https://github.com/peace040210/personal-health-agent/blob/main/docs/guide.md#de-skill-离线自进化) | 从失败轨迹学习补查规则和证据排序，评估 **5 代、40 个候选**。在 295 篇公开论文的 1,046 道证据定位题上，前三条摘录命中率从 **43.69% 提升至 51.91%**，修复 103 题、退步 17 题。[评测与消融](https://github.com/peace040210/personal-health-agent/blob/main/experiments/skill_benchmark/README.md) · [工作台截图](https://github.com/peace040210/personal-health-agent/blob/main/docs/demo-evolution.png) |
| [为什么还要独立复算？](https://github.com/peace040210/personal-health-agent/blob/main/experiments/validation_benchmark/README.md) | 在 338 个重叠窗口中模拟睡眠次日入账和缺测。错用日期后，有 **66 个窗口**的样本数完全正确，组间均值差却正负颠倒。独立复算拦截了这些结果。 |
| [重试会重复写入吗？](https://github.com/peace040210/personal-health-agent/blob/main/scripts/qibu_acceptance.mjs) | 用 Playwright 模拟服务端保存成功后响应丢失，验证再次确认后仍只有 **1 条行动记录**。 |

[本地运行](https://github.com/peace040210/personal-health-agent#快速开始) · [架构图](https://github.com/peace040210/personal-health-agent#架构) · [评测与复现](https://github.com/peace040210/personal-health-agent#评测)

栖步内置 365 天合成记录，无需 API 密钥即可体验多轮查询。
