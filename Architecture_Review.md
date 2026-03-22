# MiroFish Architecture & Technical Review Report

## 1. 概述 (Overview)

**MiroFish** 是一款基于多智能体 (Multi-Agent) 技术的 AI 预测引擎。它通过提取现实世界的种子信息（如新闻、报告），借助大语言模型 (LLM) 和知识图谱 (Knowledge Graph) 构建高保真的平行数字世界，并在其中运行成千上万个具备独立人格的智能体（Agent）进行自由交互与演化，最终生成预测报告。

本审查报告对 MiroFish 的整体技术栈、系统架构、数据流以及核心模块（后端服务、前端交互、群体智能模拟引擎、报告生成机制）进行了深度分析，并提出相应的改进建议。

---

## 2. 技术栈 (Technology Stack)

### 后端 (Backend)
- **核心框架:** Flask (Python 3.11+)
- **LLM 交互:** 统一采用 OpenAI SDK 格式，支持对接不同的大模型供应商（默认推荐 qwen-plus）。
- **知识图谱与记忆引擎:** Zep Cloud (`zep-cloud==3.13.0`)
- **多智能体模拟框架:** 基于 CAMEL-AI 团队开源的 OASIS (`camel-oasis`)，支持模拟 Twitter 和 Reddit 环境。
- **文件处理与文档解析:** PyMuPDF, charset-normalizer, chardet

### 前端 (Frontend)
- **核心框架:** Vue 3
- **构建工具:** Vite
- **状态管理 & 路由:** Vue Router
- **数据可视化:** D3.js (用于呈现知识图谱和交互关系)
- **网络请求:** Axios

---

## 3. 系统架构与数据流 (System Architecture & Data Flow)

系统采用经典的**前后端分离架构**。用户在前端上传种子材料并提供预测需求，后端经历一系列自动化阶段（Workflow）：

1. **图谱构建 (Graph Building):**
   - **`OntologyGenerator`:** 使用 LLM 分析上传的文档（TXT/PDF），提取出实体类型和关系类型，生成本体（Ontology）定义。
   - **`GraphBuilderService`:** 通过 Zep API，将长文本分块并存入知识图谱，构建实体及其关系的初始知识库。

2. **环境搭建与人设生成 (Environment Setup & Profiling):**
   - **`ZepEntityReader`:** 检索已构建图谱中的有效实体。
   - **`OasisProfileGenerator`:** 针对检索到的实体，结合上下文（利用 Zep 的混合检索能力），通过 LLM 生成高质量的模拟环境专用人设（支持 Reddit 的 JSON 和 Twitter 的 CSV 格式）。其中区分了“个人实体”和“机构群体实体”。
   - **`SimulationConfigGenerator`:** 使用 LLM 根据模拟需求动态生成仿真配置，如时间、活跃度、推文频率。

3. **双平台并行模拟 (Parallel Simulation):**
   - **`SimulationManager` / `run_parallel_simulation.py`:** 后台启动独立进程。双平台（Twitter 和 Reddit）同时运行，通过 OASIS 引擎驱动各个 Agent 基于 LLM 采取行动（如发布、点赞、转发、关注等）。
   - **`SimulationIPCServer` / `SimulationIPCClient`:** 提供了 Flask 主进程与独立模拟进程间基于文件系统的 IPC（进程间通信）机制，支持向模拟进程发送如 "Interview"（采访）等实时干预指令。

4. **报告生成 (Report Generation):**
   - **`ReportAgent`:** 基于 ReACT 模式的代理。首先规划大纲，然后逐章节调用工具（如 `insight_forge`, `panorama_search`, `interview_agents`）向 Zep 图谱和正在运行的模拟环境查询数据，最后输出 Markdown 格式的深度预测报告。

5. **前端交互与展示:**
   - 采用 D3.js 渲染图谱和智能体关系网络。
   - 实现了一个多步骤流程（Workflow）界面。支持实时流式日志获取和状态轮询，保证用户对后端繁重计算任务的可感知性。

---

## 4. 核心实现细节与亮点 (Core Implementation Details)

### 4.1. OASIS 驱动的仿真引擎
项目没有从零开始编写 Agent 行为树，而是巧妙利用了 OASIS 平台。通过 `run_parallel_simulation.py` 脚本：
- 支持 **多平台（Twitter / Reddit）并行**，这极大提升了舆情仿真的现实映射度。
- 实现了一种**数据库监控机制**：系统并不依赖 OASIS 的控制台日志，而是通过 SQLite 数据库直接获取并过滤核心动作（如 LIKE, REPOST, QUOTE 等），随后在前端或报告中重现上下文。

### 4.2. Zep Cloud 的深度集成
知识图谱不仅仅用于初始存储，系统深度依赖 Zep：
- **混合检索**: 在生成人设时，`OasisProfileGenerator` 使用线程池并行向 Zep 搜索 Node 和 Edge，丰富实体的上下文。
- **Insight Forge 工具**: 报告生成阶段，通过 Zep 进行深度的实体链分析，避免了由于文档分块导致的信息碎片化。

### 4.3. ReACT 模式的 Report Agent
报告生成是一项极耗 Token 的任务，MiroFish 的 `ReportAgent` 设计非常成熟：
- **章节级分治**: 先让大模型生成大纲，然后对每个章节独立调用 ReACT 逻辑（思考 -> 工具检索 -> 总结）。
- **文件系统持久化**: 每生成一节，立刻持久化到文件，防止整体运行崩溃导致数据全部丢失，且可以边生成边通过前端向用户展示。
- **强制收敛机制**: 当 LLM 的工具调用超过设定阈值或发生工具格式冲突时，代码中有明确的“降级处理”和“强制截断”逻辑，有效防止了 Agent 陷入死循环。

### 4.4. IPC 进程间通信
为了隔离 Flask Web 服务器和长期运行的仿真脚本，项目采用了基于本地文件系统的 IPC 机制（`SimulationIPCClient` 和 `SimulationIPCServer`）。这是一种轻量、简单且容错性高的解耦方式。

---

## 5. 改进建议与最佳实践 (Improvement Suggestions)

尽管 MiroFish 展现了很高的完成度，但在架构、扩展性和性能方面仍有一些可以优化的地方。

### 5.1. 后端与系统架构优化
1. **任务队列引入:**
   - 当前大量长时间任务（如图谱构建、报告生成）使用 Python `threading` 在 Flask 进程内后台运行。这在生产环境中会导致进程管理困难，且 Flask 工作进程如果被杀，任务会直接丢失。
   - **建议**: 引入 **Celery** 或 **RQ (Redis Queue)**。这不仅能稳定处理耗时任务，还能提供原生任务状态追踪。
2. **IPC 机制的演进:**
   - 当前使用基于文件系统的轮询（读写 JSON 文件）作为进程间通信。高并发下可能会有锁竞争问题或丢失文件的风险。
   - **建议**: 使用 **Redis Pub/Sub** 或者标准的轻量级消息队列（如 RabbitMQ / ZeroMQ）来替代文件目录形式的 IPC。
3. **数据库优化:**
   - SQLite 适用于单机开发，但在模拟高并发 Agent 读写（尤其是长期的多轮对话历史记录）时容易出现并发锁。
   - **建议**: 在生产环境下允许配置为 PostgreSQL 或 MySQL，并利用 SQLAlchemy 或类似 ORM 工具统一管理。

### 5.2. 大模型 (LLM) 调度与成本控制
1. **Token 使用追踪:**
   - 模拟过程极度消耗 Token。当前缺少完善的 Token 消耗和费用追踪机制。
   - **建议**: 封装对 OpenAI SDK 的调用，统计并持久化每次交互的 prompt / completion token，供前端向用户展示消耗额度。
2. **并发控制优化:**
   - `run_parallel_simulation.py` 中使用了 `semaphore=30` 限制并发，但这属于硬编码。
   - **建议**: 将 API 限流（Rate Limiting）、重试策略（Backoff）抽象出通用服务，或直接集成诸如 `LiteLLM` 的网关库，实现按不同 API key 或供应商的负载均衡。

### 5.3. 前端与代码质量
1. **前端状态管理:**
   - 目前 Vue 3 的组件中包含了大量的状态逻辑（如 `MainView.vue` 内部混合了轮询逻辑、布局切换和数据存储）。
   - **建议**: 引入 **Pinia** 进行全局状态管理。将繁重的定时器轮询、API 调用从视图层剥离，放入 Store 中的 actions 里面。
2. **TypeScript 迁移:**
   - 目前项目使用纯 JavaScript，而多智能体项目中数据结构（如 Graph Data, Ontology, Agent Profile）非常复杂。
   - **建议**: 前端逐步引入 TypeScript，通过定义 Interface 明确图谱数据和 API 的返回格式，减少潜在的运行时错误。

### 5.4. 部署与环境
1. **Docker 镜像优化:**
   - 当前的部署指导中，如果在 Docker 中运行，前后端可能在同一个容器。
   - **建议**: 将前端利用 Nginx 进行单独构建部署，后端单独起一个 Python 容器，使用 `docker-compose` 进行网络桥接，以此符合微服务规范。

---

## 6. 总结 (Conclusion)

MiroFish 的架构设计精妙地将 Zep Cloud（长记忆与知识图谱）、OASIS 引擎（多智能体社交环境）和 ReACT Agent（智能报告分析）有机结合。它成功搭建了一套可以从非结构化文本转化为结构化“平行世界”并提取智能预测报告的 Pipeline。

通过逐步引入更专业的异步任务队列（Celery）、更好的 IPC 机制以及前端 TypeScript / Pinia 的重构，MiroFish 将能更好地应对大规模生产环境下的并发、容错以及复杂数据状态管理的挑战。
