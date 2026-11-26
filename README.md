# Hi, I'm lqxok 👋

软件工程硕士在读（华南农业大学，2025.09–），本科毕业于郑州轻工业大学计算机科学与技术专业。

研究方向：**时间序列预测 / 非侵入式负荷监测（NILM）** 与 **LLM Agent 开发**。

---

## 📌 项目

### [CabbageCode](https://github.com/lqxok/CabbageCode)
终端 Coding Agent。从零实现工具循环、上下文管理与五层权限拦截，在本地代码库中读写文件、执行命令完成编程任务，支持 AGENTS.md 规则、计划模式与子 Agent。
- 评测驱动迭代：Aider Polyglot 基准 + 评测污染审计 + 三轮稳定性评测（pass@2 / pass3）
- 影子 Git 检查点：/rewind 可连同 Bash 命令改动一并回退，不污染项目 Git 历史

### [Adaptive-rag](https://github.com/lqxok/Adaptive-rag)
电商客服 Agent。基于 LangGraph 状态机编排检索与问答流程。
- BM25 + 向量检索 RRF 融合，Cross-Encoder 精排
- 人机协同（HITL）确认机制与长上下文分级压缩

### [power-load-agent](https://github.com/lqxok/power-load-agent)
电力负荷数据分析与预测 Agent demo（Streamlit）。确定性数据分析工具 + LangGraph 工作流式 Agent：LLM Planner 生成结构化计划，Validator 剪枝不可行步骤，Reporter 输出可溯源的 Markdown 报告。

---

## 🛠 技术栈

- **LLM / Agent**：LangChain · LangGraph · Function Calling · MCP · Prompt Engineering
- **RAG**：Embedding · 混合检索 · 重排序
- **算法 / 工程**：PyTorch · Python · FastAPI · SQL · Git

---

## 📄 论文

**PCR-Patch: Prompt-Calibrate-Refine Architecture for Short-Term Electricity Load Forecasting**（一作，ICIC 已发表）——基于 Patch Transformer 的三级门控校准框架，处理工业负荷的基线漂移、耦合噪声与瞬态尖峰。
