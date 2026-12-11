# EasyDataAI

> Easy Data x AI 课程学习笔记与知识沉淀。

这个仓库用于记录课程中的核心概念、实践方法和学习复盘，逐步沉淀一套可检索、可复用的 AI 与数据知识体系。

## 学习主线

模型决定 AI “能想多好”，数据决定 AI “能做多好”。

遇到 AI 效果问题时，先判断缺少的是事实数据、实时数据、用户数据还是业务数据，再决定是否需要更换模型或补充检索、记忆与工具能力。

## 笔记目录

### Task 1：课前导读与公共基础

- [F0 / F1 / F2 学习笔记](notes/task1-learning-notes.md)

对应内容：

- **F0**：OpenClaw 为什么会随着使用逐步变强；
- **F1**：大模型的幻觉、知识截止和个性化盲区；
- **F2**：AI Agent 的能力地图、ReAct 循环以及 RAG / MCP / Skill / Memory 的数据本质。

### Task 2：场景判断、工程实现与数据底座

- [P1 / D1 / I1 学习笔记](notes/task2-p1-d1-i1-learning-notes.md)

对应内容：

- **P1**：如何判断一个需求是否值得用 Agent，以及 Agent 与 Workflow 的选择；
- **D1**：如何用 API、流式输出和 Tool Use 让模型真正调用工具；
- **I1**：如何用统一数据层、混合检索、事务和隔离沙箱支撑可靠的 Agent。

### Task 3：RAG 产品设计与检索工程

- [P2 / I2 学习笔记](notes/task3-p2-i2-learning-notes.md)

对应内容：

- **P2**：RAG 六段链路、Agentic RAG、三层归因框架和问题诊断决策树；
- **I2**：Embedding、向量索引、混合检索、重排、权限过滤和评测方法。

### Task 4：AI 数据层与 SQL × AI

- [D2 / I3 学习笔记](notes/task4-d2-i3-learning-notes.md)

对应内容：

- **D2**：Chunking、Embedding 选型、混合搜索和 AI 应用数据层实践；
- **I3**：SQL AI Functions、远程模型调用、超时重试、事务边界和可观测性。

### Task 5：Agent 记忆与 File SQL

- [P3 / I4 学习笔记](notes/task5-p3-i4-learning-notes.md)

对应内容：

- **P3**：短期、语义、情景和程序记忆，遗忘曲线、冲突解决与多 Agent 隔离；
- **I4**：本地文件的临时关系化、动态 Schema、文件一致性、路径安全和工具协议。

### Task 6：Agentic RAG 与 AI 列

- [D3 / I5 学习笔记](notes/task6-d3-i5-learning-notes.md)

对应内容：

- **D3**：Agentic RAG 完整链路、混合检索对比、查询改写、自适应检索、引用校验和评测；
- **I5**：AI 列的生命周期、异步生成、事务一致性、索引维护、行级重试和成本治理。

### Task 7：Skill 与上下文工程

- [P4 / I6 学习笔记](notes/task7-p4-i6-learning-notes.md)

对应内容：

- **P4**：从程序记忆到 Skill、Skill 设计规范、碎片化治理和按需检索；
- **I6**：上下文窗口管理、五类数据职责、请求装配以及 MCP / Skill / Plugin 的分工。

### Task 8：Agent 记忆与 PowerContext

- [D4 / I7 学习笔记](notes/task8-d4-i7-learning-notes.md)

对应内容：

- **D4**：Agent 推理循环、PowerMem、多用户记忆隔离、压缩、冷热分层与生命周期清理；
- **I7**：来源与产物、精确引用、PreparedContext、交接、经验审核和宿主接入。

### Task 9：综合案例、工程总结与测评构建

- [P5 / D5 / I8 学习笔记](notes/task9-p5-d5-i8-learning-notes.md)

对应内容：

- **P5**：三层质量度量、运行层监控、知识库与记忆案例、ROI 分析；
- **D5**：Tool Use、统一数据层、Agentic RAG 与 Memory 的工程主线；
- **I8**：多 Agent 群聊、长期陪伴、车载与交接场景，对照实验、Harbor E2E 和可复查报告。

## 后续计划

- 按课程顺序持续补充学习笔记；
- 记录每次实践中的输入、数据来源、结果和人工修正；
- 把可复用流程整理为模板或 Skill；
- 对重要的 AI 效果变化进行对比验证。

## 参考课程

- [Easy Data x AI 在线课程](https://datawhalechina.github.io/easy-data-x-ai/)
- [Easy Data x AI 项目仓库](https://github.com/datawhalechina/easy-data-x-ai)
