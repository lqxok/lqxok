# Hi, I'm lqxok 👋

软件工程硕士在读（华南农业大学，2025.09–），本科毕业于郑州轻工业大学计算机科学与技术专业。

研究方向：**LLM Agent 开发**，关注工具循环、上下文管理与评测驱动迭代。

---

## 📌 项目

### [CabbageCode](https://github.com/lqxok/CabbageCode)
终端 Coding Agent。从零实现工具循环、上下文管理与五层权限拦截，在本地代码库中读写文件、执行命令完成编程任务，支持 AGENTS.md 规则、计划模式与子 Agent。
- 评测驱动迭代：Aider Polyglot 基准 + 评测污染审计 + 三轮稳定性评测（pass@2 / pass3）
- 影子 Git 检查点：/rewind 可连同 Bash 命令改动一并回退，不污染项目 Git 历史

### 合同条款审查系统
面向商业合同及补充协议法务审核慢、流程长的痛点，实现条款抽取、原文溯源与冲突复核，输出供法务审核的结构化条款清单。
- 解析与抽取解耦：文档解析层输出带页码、坐标、原文区间的文档对象；表格展开合并单元格、按表头相似度衔接跨页表格
- 抽取约束与分级复核：LangGraph 编排全流程，Pydantic 约束输出格式，写入前回查原文区间，低置信与跨文件冲突转人工复核（PostgreSQL 检查点断点续跑）
- 基于 CUAD（510 份英文合同、41 类条款）逐类统计 precision / recall 并按业务价值加权

---

## 🛠 技术栈

- **LLM / Agent**：LangChain · LangGraph · Function Calling · MCP · Prompt Engineering
- **RAG**：Embedding · 混合检索 · 重排序
- **算法 / 工程**：PyTorch · Python · FastAPI · SQL · Git

---

## 📄 论文

**PCR-Patch: Prompt-Calibrate-Refine Architecture for Short-Term Electricity Load Forecasting**（一作，ICIC 已发表）——基于 Patch Transformer 的三级门控校准框架，处理工业负荷的基线漂移、耦合噪声与瞬态尖峰。
