# Agent Atlas · 开源参考代码库清单

> **在线交互式图谱与源码阅读**：[https://atlas.viewatom.com](https://atlas.viewatom.com)

本清单汇总 **Agent Atlas** 收录的 **62 个前沿开源 AI Agent 代码库**（覆盖 **826 条内置双语提示词**、**234 条交互式源码流程**、**1336 份 SHA-256 校验离线快照**，以及 **569 道大厂高频面试工程追问**）。所有仓库均锁定可复核的 GitHub Commit SHA 与开源协议。

## 统计概览

| 范式分类 | 收录仓库数 | 真实提示词数 | 交互式源码流程数 |
| :--- | :---: | :---: | :---: |
| Coding Agent & Runtime Harness | 19 | 345 | 83 |
| Research Agent & Orchestration | 21 | 175 | 73 |
| RAG & Knowledge Retrieval | 12 | 150 | 38 |
| Personal Agent & Long-Term Memory | 10 | 156 | 40 |
| **合计** | **62** | **826** | **234** |

## Coding Agent & Runtime Harness (19)

终端编程代理、工具审批、上下文压缩、模型路由、结构化修复与评测运行器

| 项目 | GitHub 仓库 | 开源协议 | 固定 Commit | 提示词 | 源码流程 | 核心定位 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Pi** | [`earendil-works/pi`](https://github.com/earendil-works/pi) | MIT | [`2e4deff`](https://github.com/earendil-works/pi/tree/2e4deff6b3b8e2317bd59b8f8ba96ac5f9b47f13) | 22 | 5 | runLoop 处理工具调用并推进下一轮。压缩先确定要摘要的消息和第一条保留原文的记录。会话文档给出分支格式。 |
| **OpenAI Codex CLI** | [`openai/codex`](https://github.com/openai/codex) | Apache-2.0 | [`9f3cb25`](https://github.com/openai/codex/tree/9f3cb259535c72de6960cc837ac705a780c62995) | 84 | 6 | run_turn 负责一轮运行的编排，agents_md_paths 发现项目指令。工具协调器处理审批并选择沙箱，压缩模块构建替换历史。 |
| **OpenCode** | [`anomalyco/opencode`](https://github.com/anomalyco/opencode) | MIT | [`d06f869`](https://github.com/anomalyco/opencode/tree/d06f869560b894e23400d88d1afa765cb04381d6) | 38 | 4 | evaluate 按动作和资源匹配规则。没有匹配时返回 ask，多资源判定中 deny 优先。权限服务处理审批请求和用户回复。摘要压缩路径可以保留一段原文历史。 |
| **mini-SWE-agent** | [`SWE-agent/mini-swe-agent`](https://github.com/SWE-agent/mini-swe-agent) | MIT | [`04d809c`](https://github.com/SWE-agent/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930) | 23 | 2 | SWE-bench 的开源运行框架。读模型请求、环境执行结果和循环结束条件。 |
| **OpenHands Agent SDK** | [`OpenHands/software-agent-sdk`](https://github.com/OpenHands/software-agent-sdk) | MIT | [`5f1430e`](https://github.com/OpenHands/software-agent-sdk/tree/5f1430ebbec30747efe0d0e5e041fb7be36d782e) | 62 | 5 | 本地会话循环调用 agent.step。会话状态可在磁盘或内存中保存，并创建同一存储上的 EventLog。 |
| **Gemini CLI** | [`google-gemini/gemini-cli`](https://github.com/google-gemini/gemini-cli) | Apache-2.0 | [`08e9a20`](https://github.com/google-gemini/gemini-cli/tree/08e9a20f749aefcbda38622ac757899c3d6216e0) | 87 | 5 | 自动摘要此前失败时，压缩服务可以只做截断，避免反复请求模型生成摘要。检查点流程还可保存工作区快照和对话。 |
| **Grok Build** | [`xai-org/grok-build`](https://github.com/xai-org/grok-build) | Apache-2.0 | [`2bdd1d6`](https://github.com/xai-org/grok-build/tree/2bdd1d6a6369de0e8c68132ea4539e9abd9e14a8) | 2 | 6 | xAI 的 Rust 编程 Agent。可对照交互模式、工具名单和两阶段上下文压缩。 |
| **Kimi Code** | [`MoonshotAI/kimi-code`](https://github.com/MoonshotAI/kimi-code) | MIT | [`32b0ddc`](https://github.com/MoonshotAI/kimi-code/tree/32b0ddcab27ca98506baf87bcb8451e6ba44c25e) | 2 | 5 | 从 Agent profile 和压缩提示进入 TypeScript 核心，追踪提示排队和工具审批。 |
| **Pydantic AI** | [`pydantic/pydantic-ai`](https://github.com/pydantic/pydantic-ai) | MIT | [`d5a04c6`](https://github.com/pydantic/pydantic-ai/tree/d5a04c67a79cad136c33a9514467f400c3cdb619) | 2 | 7 | 追踪 JSON Schema 输出如何校验、如何带着错误继续，以及模型怎样按请求步切换。 |
| **vLLM Semantic Router** | [`vllm-project/semantic-router`](https://github.com/vllm-project/semantic-router) | Apache-2.0 | [`60fdc5b`](https://github.com/vllm-project/semantic-router/tree/60fdc5b400bc262a8fb4432882c0b94db14ea8c5) | 3 | 2 | 先根据请求信号匹配决策，再从决策允许的后端模型中选择。 |
| **Inspect AI** | [`UKGovernmentBEIS/inspect_ai`](https://github.com/UKGovernmentBEIS/inspect_ai) | MIT | [`a1175d9`](https://github.com/UKGovernmentBEIS/inspect_ai/tree/a1175d932c8ddd95f5c59ba52f69edd6c079c354) | 3 | 3 | 从 Task 到 Solver、模型评分与重试日志，观察评测如何保留可复核的样本轨迹。 |
| **Cline** | [`cline/cline`](https://github.com/cline/cline) | Apache-2.0 | [`34c104e`](https://github.com/cline/cline/tree/34c104e6fc49781cda4adcd73ffdccd8f029fef9) | 2 | 5 | SDK 的 AgentRuntime 把一轮模型输出的工具调用交给执行器。检查点使用独立 Git 仓库，界面区分还原文件、还原对话和两者一起还原。 |
| **Aider** | [`Aider-AI/aider`](https://github.com/Aider-AI/aider) | Apache-2.0 | [`5dc9490`](https://github.com/Aider-AI/aider/tree/5dc9490bb35f9729ef2c95d00a19ccd30c26339c) | 2 | 5 | RepoMap 用符号和文件关系为仓库内容排序，再按 token 预算生成地图。 |
| **SWE-agent** | [`SWE-agent/SWE-agent`](https://github.com/SWE-agent/SWE-agent) | MIT | [`3ea751c`](https://github.com/SWE-agent/SWE-agent/tree/3ea751c087f32b16e039a2233dd6eefecef325d5) | 2 | 5 | DefaultAgent 负责单步推进，命令交给任务环境执行。适合顺着接口查模型收到哪些工具观察结果。 |
| **Qwen Code** | [`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code) | Apache-2.0 | [`6bb3864`](https://github.com/QwenLM/qwen-code/tree/6bb38647a7372b080ad02d987a63b17b427a5e79) | 2 | 4 | SubagentManager 把 Markdown 配置读入子 Agent 定义。解析入口读出 YAML 元数据和正文里的系统提示，并处理格式错误。 |
| **Goose** | [`aaif-goose/goose`](https://github.com/aaif-goose/goose) | Apache-2.0 | [`8256b9a`](https://github.com/aaif-goose/goose/tree/8256b9ac9ffae7d19ef1db1f57e37f84c44915bd) | 2 | 4 | 扩展层有工具描述结构，官方文档展示内置 Developer MCP 扩展。会话管理器提供单独保存压缩后对话的入口。 |
| **Letta Code** | [`letta-ai/letta-code`](https://github.com/letta-ai/letta-code) | Apache-2.0 | [`c67a0d5`](https://github.com/letta-ai/letta-code/tree/c67a0d59263262a947b3dce3420b2c35b46bd829) | 2 | 2 | 终端客户端用 MDX 模板初始化 persona、human 记忆块。项目文档给出 MemFS 的 Git 跟踪入口。 |
| **Vercel AI SDK** | [`vercel/ai`](https://github.com/vercel/ai) | MIT | [`8c87146`](https://github.com/vercel/ai/tree/8c871462b95f831a5ac79e86affc8fbdaef2df53) | 2 | 5 | 学习如何构建一个类型安全、支持多模型协议转换且具备自动化工具调用循环能力的 AI SDK 核心架构。 |
| **MetaGPT** | [`FoundationAgents/MetaGPT`](https://github.com/FoundationAgents/MetaGPT) | MIT | [`11cdf46`](https://github.com/FoundationAgents/MetaGPT/tree/11cdf466d042aece04fc6cfd13b28e1a70341b1f) | 3 | 3 | MetaGPT 是一个多智能体协作框架，通过模拟软件公司的角色分工与标准作业程序（SOP），将复杂需求转化为结构化工作流。 |

## Research Agent & Orchestration (21)

深度研究、多智能体编排、浏览器操作与学术证据检索

| 项目 | GitHub 仓库 | 开源协议 | 固定 Commit | 提示词 | 源码流程 | 核心定位 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **NVIDIA Deep Researcher Blueprint** | [`NVIDIA-AI-Blueprints/deep-researcher-agent`](https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent) | Apache-2.0 | [`cbe0f38`](https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent/tree/cbe0f3857d18621392ad5dd46b05645ef9166591) | 5 | 2 | 固定到维护方的 drb2 分支。阅读研究 Agent 如何配置工具，以及运行中间件怎样处理模型与工具消息。 |
| **Onyx Deep Research** | [`onyx-dot-app/onyx`](https://github.com/onyx-dot-app/onyx) | MIT（社区代码） | [`f0e6c96`](https://github.com/onyx-dot-app/onyx/tree/f0e6c963b0b18bf814cce4511bcc6186a0ea8efd) | 18 | 2 | Onyx 社区代码中的深度研究 Agent。读研究阶段推进和子 Agent 如何返回资料。 |
| **ThinkDepthAI Deep Research** | [`thinkdepthai/Deep_Research`](https://github.com/thinkdepthai/Deep_Research) | MIT | [`0f36418`](https://github.com/thinkdepthai/Deep_Research/tree/0f3641864b67b296643ff1dceaa4ae9435a53ffb) | 10 | 2 | 把模型、搜索工具和研究证据压缩编成状态图，另设最终报告生成节点。 |
| **Open Deep Research** | [`langchain-ai/open_deep_research`](https://github.com/langchain-ai/open_deep_research) | MIT | [`1b7d2e8`](https://github.com/langchain-ai/open_deep_research/tree/1b7d2e80db9faa586165c60e09096dbbfd483a64) | 24 | 4 | supervisor_tools 把 ConductResearch 调用转成研究子任务，经并发上限裁剪后并行执行，再把压缩后的结果回交给协调者。 |
| **DR Tulu** | [`rlresearch/dr-tulu`](https://github.com/rlresearch/dr-tulu) | Apache-2.0 | [`9d7b037`](https://github.com/rlresearch/dr-tulu/tree/9d7b0371c085e9311ddec483ed39768c0bd9fe99) | 13 | 2 | 研究型推理实现，公开研究任务运行脚本和 DeepResearch Bench 的报告评测流程。 |
| **Tongyi DeepResearch** | [`Alibaba-NLP/DeepResearch`](https://github.com/Alibaba-NLP/DeepResearch) | Apache-2.0 | [`f72f75d`](https://github.com/Alibaba-NLP/DeepResearch/tree/f72f75d8c3eb842f2bbbab096a12206ff66e270f) | 5 | 2 | 阿里巴巴通义研究项目的开源推理框架。重点阅读多轮工具调用怎样串进搜索和回答轨迹。 |
| **GPT Researcher** | [`assafelovic/gpt-researcher`](https://github.com/assafelovic/gpt-researcher) | Apache-2.0 | [`9d39a2f`](https://github.com/assafelovic/gpt-researcher/tree/9d39a2f86d55e264f69dfeff2365f27fad3c1144) | 35 | 2 | 先用初始检索结果规划子问题，再把搜索与抓取返回的资料组织为研究上下文。 |
| **STORM** | [`stanford-oval/storm`](https://github.com/stanford-oval/storm) | MIT | [`fb951af`](https://github.com/stanford-oval/storm/tree/fb951af7744dab086e34962e9bc6fe878e145f83) | 28 | 2 | Stanford OVAL 的研究写作系统。多视角对话先收集资料，文章模块再按照大纲生成各节。 |
| **Grok Prompts** | [`xai-org/grok-prompts`](https://github.com/xai-org/grok-prompts) | AGPL-3.0 | [`a7c186f`](https://github.com/xai-org/grok-prompts/tree/a7c186f5ccac95875c0041aed60398f6ecb6d6c7) | 10 | 2 | 从 10 个公开资产对照聊天、X 问答和 API 前缀的提示契约。 |
| **PaperQA** | [`Future-House/paper-qa`](https://github.com/Future-House/paper-qa) | Apache-2.0 | [`c692d0d`](https://github.com/Future-House/paper-qa/tree/c692d0dfeac4a0296599f7fe21a253a58b7ac12a) | 2 | 4 | 沿 PaperSearch、GatherEvidence、GenerateAnswer 追踪论文段落怎样进入带引用答案。 |
| **Stagehand** | [`browserbase/stagehand`](https://github.com/browserbase/stagehand) | MIT | [`97ff3e1`](https://github.com/browserbase/stagehand/tree/97ff3e1189d3205bee10127fdde992f3313ef228) | 3 | 6 | 读取 v4 扩展服务如何观察页面、执行可重放动作并提取结构化结果。 |
| **LangGraph** | [`langchain-ai/langgraph`](https://github.com/langchain-ai/langgraph) | MIT | [`f961053`](https://github.com/langchain-ai/langgraph/tree/f96105368f9e9385d4c9e38bffaa457aba17f095) | 2 | 5 | 检查点接口提供状态写入和读取。用 interrupt() 暂停后，恢复会从该节点的开头重新执行，因此案例应检查中断前的外部写入是否可重复。 |
| **OpenAI Agents SDK（Python）** | [`openai/openai-agents-python`](https://github.com/openai/openai-agents-python) | MIT | [`4e162c7`](https://github.com/openai/openai-agents-python/tree/4e162c79a4a951c6fc8b698d5c8279c1963c099b) | 2 | 4 | Handoff 把接手的 Agent 暴露为工具。Runner 在交接后用新 Agent 继续运行，追踪可记录交接双方。 |
| **Google ADK（Python）** | [`google/adk-python`](https://github.com/google/adk-python) | Apache-2.0 | [`3e322e9`](https://github.com/google/adk-python/tree/3e322e9a988d6360508e7f6c9fa68983741bea23) | 2 | 5 | ParallelAgent 为子 Agent 建分支上下文，再把各分支产生的事件合并为一条输出流。 |
| **smolagents** | [`huggingface/smolagents`](https://github.com/huggingface/smolagents) | Apache-2.0 | [`a8e75ce`](https://github.com/huggingface/smolagents/tree/a8e75ce57f258368d527d20d9d42656ae090c974) | 2 | 4 | 同一库提供 ToolCallingAgent 和 CodeAgent 两个入口，后者把动作交给 Python 执行器。可以比较动作格式和执行边界。 |
| **Browser Use** | [`browser-use/browser-use`](https://github.com/browser-use/browser-use) | MIT | [`94784c1`](https://github.com/browser-use/browser-use/tree/94784c1f7ecb6b0a5f565b7f9fba59e395b7e048) | 2 | 5 | 这一版本在持续运行的 Python REPL 中执行浏览器动作。框架在预算接近上限时安排只允许交付结果的一轮。 |
| **DeerFlow 1.x** | [`bytedance/deer-flow`](https://github.com/bytedance/deer-flow) | MIT | [`2ab2876`](https://github.com/bytedance/deer-flow/tree/2ab28765803d4d9582aaa8f2f3355137d154e273) | 2 | 5 | 字节跳动保留的原版深度研究实现。读状态图的研究团队分流，以及报告节点怎样接收已有的研究结果。 |
| **CrewAI** | [`crewAIInc/crewAI`](https://github.com/crewAIInc/crewAI) | MIT | [`02b55fe`](https://github.com/crewAIInc/crewAI/tree/02b55fea7471c8f6f1efd3e9696ca29ddfab2313) | 2 | 5 | 学习如何通过角色扮演和协作智能来编排多个自主 AI Agent 以完成复杂任务。 |
| **Agno** | [`agno-agi/agno`](https://github.com/agno-agi/agno) | Apache-2.0 | [`be03acb`](https://github.com/agno-agi/agno/tree/be03acbe3495b42d12b149a78039a569499a1487) | 2 | 5 | 学习如何构建具备自我管理能力、长对话记忆压缩以及沙盒化执行环境的 AI Agent 平台架构。 |
| **AutoGen** | [`microsoft/autogen`](https://github.com/microsoft/autogen) | CC-BY-4.0 | [`8390985`](https://github.com/microsoft/autogen/tree/8390985108cb1e3881f5f7297765758d8ad2540c) | 3 | 2 | AutoGen 是一个用于构建多智能体对话系统的开源框架，支持复杂的任务规划与工具调用编排。 |
| **CAMEL** | [`camel-ai/camel`](https://github.com/camel-ai/camel) | Apache-2.0 | [`89b2949`](https://github.com/camel-ai/camel/tree/89b2949770be30ab523122555eef1079933d3c48) | 3 | 3 | CAMEL 是一个领先的多智能体框架，旨在探索智能体缩放定律，提供从任务分解、劳动力协作到浏览器自动化的完整生态。 |

## RAG & Knowledge Retrieval (12)

混合检索、知识图谱 RAG、文档结构索引与严格引用溯源

| 项目 | GitHub 仓库 | 开源协议 | 固定 Commit | 提示词 | 源码流程 | 核心定位 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **LinearRAG** | [`DEEP-PolyU/LinearRAG`](https://github.com/DEEP-PolyU/LinearRAG) | GPL-3.0 | [`bcc94e6`](https://github.com/DEEP-PolyU/LinearRAG/tree/bcc94e66c221f798801255efba09311d6fbcd8d6) | 2 | 2 | 用实体关联建立图结构。可读查询时如何找到种子实体并给候选段落排序。 |
| **DIVER** | [`AQ-MedAI/Diver`](https://github.com/AQ-MedAI/Diver) | Apache-2.0 | [`cfdf09a`](https://github.com/AQ-MedAI/Diver/tree/cfdf09ad863540f78a655880ef133c4cb28b3676) | 11 | 2 | 检索层获取候选后，将文档分组交给重排器，再聚合多轮分组分数。 |
| **GFM-RAG** | [`RManLuo/gfm-rag`](https://github.com/RManLuo/gfm-rag) | Apache-2.0 | [`b3e4321`](https://github.com/RManLuo/gfm-rag/tree/b3e43219c49929da505244df4f0ba54c0947e4c4) | 12 | 2 | 以图基础模型从查询找到相关文档。源码也提供把数据转成图索引的入口。 |
| **LightRAG** | [`HKUDS/LightRAG`](https://github.com/HKUDS/LightRAG) | MIT | [`cf82ba9`](https://github.com/HKUDS/LightRAG/tree/cf82ba9f1e516c5c9ba95a6c5adfb60489e0ce59) | 19 | 2 | 香港大学数据科学团队的图增强检索实现。查询会在图检索和向量方案之间选择，并组装受预算约束的上下文。 |
| **HippoRAG 2** | [`OSU-NLP-Group/HippoRAG`](https://github.com/OSU-NLP-Group/HippoRAG) | MIT | [`d5c8329`](https://github.com/OSU-NLP-Group/HippoRAG/tree/d5c8329422e0a0b834a15874545cb6a74b4f9b26) | 9 | 3 | 将文本和抽取的事实组织到图结构，随后以查询驱动召回并交给回答模块。 |
| **Microsoft GraphRAG** | [`microsoft/graphrag`](https://github.com/microsoft/graphrag) | MIT | [`bc7c828`](https://github.com/microsoft/graphrag/tree/bc7c828d23f50f030f048eaf6d2b3ebe5e537958) | 33 | 5 | 微软的 GraphRAG 实现。索引通过工作流构建，查询按关注整个语料或局部实体选取不同的数据。 |
| **RAGFlow** | [`infiniflow/ragflow`](https://github.com/infiniflow/ragflow) | Apache-2.0 | [`e650f0d`](https://github.com/infiniflow/ragflow/tree/e650f0d368b357b0b434b7838177435e3d217de3) | 37 | 6 | 在 v0.20.5 中追踪检索和重排，并查看文档解析怎样保留标题和表格等结构。 |
| **NVIDIA NeMo Retriever** | [`NVIDIA/NeMo-Retriever`](https://github.com/NVIDIA/NeMo-Retriever) | Apache-2.0 | [`6598679`](https://github.com/NVIDIA/NeMo-Retriever/tree/65986798b6c153e33da229d4c19db7a51146198b) | 17 | 2 | 用检索工具反复补充证据，再提取最终文档。可读调用稠密后端和解析最终结果的代码。 |
| **PageIndex** | [`VectifyAI/PageIndex`](https://github.com/VectifyAI/PageIndex) | MIT | [`3aef432`](https://github.com/VectifyAI/PageIndex/tree/3aef432dcb1dd83a6c1bb87dc60212a8a7c46a90) | 3 | 2 | 按单篇文档构建目录树，用物理页码和页文本验证标题是否落在预期位置。 |
| **LlamaIndex** | [`run-llama/llama_index`](https://github.com/run-llama/llama_index) | MIT | [`99d7433`](https://github.com/run-llama/llama_index/tree/99d7433f6f71888951379ccca9294e272442c832) | 2 | 5 | 从向量索引写入出发，跟到检索、节点后处理和回答合成。适合学习可替换的 RAG 接口。 |
| **DSPy** | [`stanfordnlp/dspy`](https://github.com/stanfordnlp/dspy) | MIT | [`bba9445`](https://github.com/stanfordnlp/dspy/tree/bba944560b58d71684ee8a7e953ef4478c55c869) | 2 | 5 | 读者将学习 DSPy 框架中通过声明式签名、模块化组件与テレプロンプト优化器来以编程代替手工提示词的核心架构。 |
| **Dify** | [`langgenius/dify`](https://github.com/langgenius/dify) | MIT | [`e3f7da0`](https://github.com/langgenius/dify/tree/e3f7da09e621a7a526a4adecba8cc9a2124b783d) | 3 | 2 | Dify 是一个开源的 LLM 应用开发平台，提供了强大的工作流编排、RAG 检索增强生成以及模型与工具支持。该仓库包含完善的工作流生成器、节点配置提示词以及用于评估 LLM、检索和 Agent 执行轨迹的运行器组件。 |

## Personal Agent & Long-Term Memory (10)

常驻多渠道助理、持久记忆防火墙、心跳调度与外置上下文服务

| 项目 | GitHub 仓库 | 开源协议 | 固定 Commit | 提示词 | 源码流程 | 核心定位 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Hermes Agent** | [`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent) | MIT | [`f681186`](https://github.com/NousResearch/hermes-agent/tree/f681186ea35e212c575a13d056ef241bfabe6190) | 16 | 7 | memory 工具负责增改删本地记忆。会话结束和切换时，MemoryManager 通知记忆提供方。技能的发现与复用从官方架构文档进入。 |
| **OpenClaw** | [`openclaw/openclaw`](https://github.com/openclaw/openclaw) | MIT | [`ea0116a`](https://github.com/openclaw/openclaw/tree/ea0116a6dfcb32dbad8d0fa92174f32752207003) | 32 | 5 | resolveAgentRoute 根据渠道、账号和会话对端等信息匹配绑定，返回目标 Agent 和会话键。 |
| **nanobot** | [`HKUDS/nanobot`](https://github.com/HKUDS/nanobot) | MIT | [`5b17369`](https://github.com/HKUDS/nanobot/tree/5b17369b584e0b7300bf7ad00e845d46f6515336) | 22 | 4 | MessageBus 把入站消息和出站消息放在不同队列，运行事件另走发布和订阅接口。 |
| **PicoClaw** | [`sipeed/picoclaw`](https://github.com/sipeed/picoclaw) | MIT | [`bbf6893`](https://github.com/sipeed/picoclaw/tree/bbf6893ca7afad27f1d00a0f5a45982a549c6ed6) | 16 | 2 | 轻量个人 Agent。可以从 Go 消息循环进入运行时，或读 ContextBuilder 如何组装提示段。 |
| **IronClaw** | [`nearai/ironclaw`](https://github.com/nearai/ironclaw) | MIT / Apache-2.0 | [`b0b999d`](https://github.com/nearai/ironclaw/tree/b0b999d96781516ee05e6ba961d6f3ead900da96) | 41 | 2 | 可自托管的 Rust 个人助理。当前导读可查看运行和恢复的契约及计划任务输出。 |
| **ZeroClaw** | [`zeroclaw-labs/zeroclaw`](https://github.com/zeroclaw-labs/zeroclaw) | MIT / Apache-2.0 | [`7c76152`](https://github.com/zeroclaw-labs/zeroclaw/tree/7c76152742ad7919a955234cb9d9616fe9639449) | 19 | 3 | 单二进制个人 Agent 运行时。可读渠道句柄的装配入口和按段构造系统提示的契约。 |
| **OpenViking** | [`volcengine/OpenViking`](https://github.com/volcengine/OpenViking) | AGPL-3.0 | [`326d2d5`](https://github.com/volcengine/OpenViking/tree/326d2d54b4b7e56fb0a5deb6b26116b1d96c8aa7) | 3 | 5 | 比较会话如何形成工作记忆、规划检索意图，并在目录作用域内召回和重排证据。 |
| **Mem0** | [`mem0ai/mem0`](https://github.com/mem0ai/mem0) | Apache-2.0 | [`a330119`](https://github.com/mem0ai/mem0/tree/a330119bda245ad05bf1d5e6779fc588b5f19443) | 2 | 5 | 提取可持久化事实，再按实体范围和条件检索记忆。可分别跟踪写入和召回。 |
| **Graphiti** | [`getzep/graphiti`](https://github.com/getzep/graphiti) | Apache-2.0 | [`38eef1e`](https://github.com/getzep/graphiti/tree/38eef1eb9f9e993effc9801d64cb73aaf9d3cbbd) | 2 | 5 | 以事件为入口构筑时间知识图谱，再从多个检索通道召回实体和关系。 |
| **UI-TARS Desktop** | [`bytedance/UI-TARS-desktop`](https://github.com/bytedance/UI-TARS-desktop) | Apache-2.0 | [`3ac2cb8`](https://github.com/bytedance/UI-TARS-desktop/tree/3ac2cb8d946d78d5ff92ad17b318eaafa18c178c) | 3 | 2 | UI-TARS 是一个开源的多模态桌面 AI Agent 框架，支持通过视觉理解进行 GUI 交互、自动化任务执行与多引擎搜索。 |

## 8 大生产运行期机制（Harness & Runtime）

除提示词与架构分层外，Agent Atlas 还从 569 道大厂面试追问与生产实践中提炼出 8 大运行期核心机制：

1. **1. 流式事件循环、半截 JSON 与级联取消** — 处理多轮流式响应、用户中途打断（steering queue）、流式 tool_call 半截 JSON 增量拼接，以及通过 AbortSignal / CancellationToken 级联中止 HTTP 流与子进程。
2. **2. 幂等性、租约过期与副作用隔离** — 将非确定性 LLM 决策与确定性外部副作用分离；写操作携带确定性幂等键，审批暂存前锁定目标条目防止 TOCTOU 漂移，区分瞬时退避重试与死信降级。
3. **3. 持久化执行、检查点与 HITL 异步挂起** — 在 Super-step 边界落盘状态快照或事件日志，支持崩溃恢复、分支切换摘要，以及人工审批期间释放工作线程、收到回复后按 Deferred/Webhook 唤醒。
4. **4. 沙箱隔离、权限代数与大输出截断** — 执行前做 JSON Schema 与单调不可撤销的 restrict 权限树校验，在隔离沙箱内运行命令并限制资源，被拒后按需重新审批提权，并对超大 stdout 截断或落盘引用。
5. **5. Prompt Cache 前缀稳定与延迟工具发现** — 运行时保持提示前缀稳定、按需加载工具，并在接近窗口上限时压缩历史。模型路由器可以在发出请求前按复杂度选择候选模型。
6. **6. 多 Agent 并发冲突、配额切片与队列背压** — 多子 Agent 并行执行时隔离工作区并限制并发配额，超额调用明确回填提示而非静默丢弃；用异步消息总线和原子准入控制将渠道网络 I/O 与核心状态机解耦。
7. **7. 死循环熔断、规则短路与步数硬停** — 循环可以在流式输出中检测重复，并根据运行状态决定是否停手。若结果未通过校验，运行器可把错误反馈给模型，并限制修正次数。
8. **8. Eval Harness、轨迹回放与保真度评测** — 将执行 Harness 与评测 Harness 解耦；通过重排阈值过滤与记忆防火墙控制输入信噪比，结合轨迹录制、关键节点回放与压缩保真度评测建立线上到线下回归闭环。

---

欢迎前往 [https://atlas.viewatom.com](https://atlas.viewatom.com) 在线交互式阅读全部源码流程图、双语提示词与跨框架对比。
