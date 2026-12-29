# 05. 课程专属 AI 助教、苏格拉底式答疑与 RAG 机器人

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-education-course-creation/#cat=ai-tutor-rag-assistants) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦面向数字课程与知识付费学员的 7×24 小时专属 AI 助教体系，涵盖开源课程知识库（RAG）引擎、LearnLM/Khanmigo/CS50 教学法护栏、苏格拉底启发式提示词框架、多端私域社群网关、低延迟语音伴学及作业量规自动批改 Bot。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **756,775** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 核心价值：从“卖内容”迈向“7×24 个性化交付”

在 AI 时代，纯录播视频与静态图文文档的溢价正快速衰减，知识付费与数字课程的核心壁垒已从**信息占有**转向**完课率、答疑密度与个性化陪练体验**。传统高客单训练营极度依赖人工助教，边际交付成本居高不下；而基于课程专属 RAG 知识库与苏格拉底式教学策略构建的 AI 助教体系，能以近乎零边际成本将讲师的方法论放大为全天候 1 对 1 导师。

### 四层实战技术栈选型逻辑

1. **知识检索与防幻觉底座（RAG 层）**：面对讲义、PPT、音视频逐字稿与案例文档，需优先解决复杂排版解析与引用溯源。追求可视化工作流与插件生态首选 **Dify**，重度中文问答对与私域多租户选 **FastGPT**，含复杂表格与公式的专业教材首选 **RAGFlow**，轻量独立交付与本地私有化则可选 **AnythingLLM**、**Open WebUI** 或 **MaxKB**。
2. **教学法与苏格拉底护栏（Pedagogy 层）**：通用大模型默认“直接给答案”，容易削弱学员深度思考。应系统吸收 **Google LearnLM** 的教学指令遵循理念、**Khanmigo** 的“教练不代写”机制以及哈佛 **CS50.ai** 的橡皮鸭调试护栏，结合 **Mr. Ranedeer** 等模块化提示词架构，强制执行分步拆解、脚手架提示与概念反问。
3. **多端私域与实时语音交付（Delivery 层）**：AI 助教必须嵌入学员高频停留的场域。文字私域社群可通过 **LangBot** 或 **AstrBot** 将知识库无缝接入微信、企微、飞书与 Discord；口语陪练、销售演练与模拟面试等高互动课程，则依托 **Pipecat** 或 **LiveKit Agents** 构建亚秒级可打断 WebRTC 语音助教。
4. **作业反馈与记忆进化闭环（Assessment 层）**：借助 **EasyGrader** 与 **Moodle/Canvas AI 批改工作流**，依据讲师评分量规（Rubric）实现作业初评与逐条改进建议，再参考 **DeepTutor** 与 **OpenMAIC** 引入长期错题记忆与多智能体课堂互动，把高频答疑日志沉淀为下一期课程迭代的精准数据资产。

## ⚡ 实操落地路线

1. 课程知识资产结构化：将录播视频转写为带时间戳的逐字稿，连同 PPT 讲义、高频 FAQ、作业范例与评分量规（Rubric）统一清洗为结构化 Markdown/PDF 语料。
2. 搭建防幻觉课程 RAG 底座：按课程章节在 Dify、FastGPT 或 RAGFlow 中分库建索引，开启混合检索、Rerank 重排与原文出处引用，并设定检索置信度阈值以防胡编课外结论。
3. 编排苏格拉底教学提示词与护栏：借鉴 LearnLM、Khanmigo 与 Mr. Ranedeer 框架设计系统指令与 Workflow，强制“先摸底诊断 -> 单步只问一题 -> 分级支架提示 -> 拒绝直接代写作业”，并用真实历史答疑记录做红队防越狱测试。
4. 多端私域与语音通道交付：通过 LangBot 或 AstrBot 将知识库接入企业微信、飞书、Discord 学员群实现 7×24 伴学；若涉及语言口语或模拟演练，接入 Pipecat / LiveKit Agents 提供实时 WebRTC 语音陪练。
5. 接入作业量规自动批改闭环：配置 EasyGrader 或 LMS（Moodle/Canvas）AI 批改工作流，对学员提交的文档、报告或代码作业按量规自动产出结构化改进建议，高客单班次保留人工助教抽检复核。
6. 基于答疑日志驱动课程迭代：定期统计知识库未命中问题、学员高频卡点与作业共性失分项，及时补充 FAQ 切片并反哺下一期课程脚本与练习设计，形成持续增值的飞轮。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["课程素材: 讲义 / PPT / 逐字稿 / 评分量规"] --> B["文档解析与向量索引: Dify / FastGPT / RAGFlow"]
    B --> C["课程专属 RAG 检索: 混合召回 + 重排 + 原文溯源"]
    C --> D{"教学策略路由"}
    D -->|"概念答疑"| E["苏格拉底启发助教: LearnLM理念 / Mr. Ranedeer"]
    D -->|"作业评估"| F["量规批改反馈 Bot: EasyGrader / Moodle插件"]
    D -->|"口语与面试"| G["实时语音助教: Pipecat / LiveKit Agents"]
    E --> H["多端私域与门户交付: LangBot / AstrBot / Open WebUI"]
    F --> H
    G --> H
    H --> I["学习记忆与盲区沉淀: 错题追踪与高频问题分析"]
    I -.->|"反哺课程迭代"| B
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Dify**](https://github.com/langgenius/dify) | 课程知识库与 RAG 助教底座 | `Platform` | 必看核心 | ⭐ 163.9k<br><sub>2026-12-29</sub> | 全球主流开源 LLM 应用开发与 LLMOps 平台，集成了生产级 RAG 知识库、可视化工作流编排与多模型路由，是构建复杂教学逻辑课程 AI 助教的首选底座。<br><sub>💡 可视化 Workflow 与 Agent 编排能力极强，可将“知识检索 -> 难度判定 -> 苏格拉底反问 -> 追问收口”拆分为可控节点；内置高质量分段清洗、混合检索与 Rerank，并…</sub> | `通过官方 Docker Compose 一键私有化部署，导入课程 PDF/Markdown/逐字稿创建知识库后，采用 Chatflow 模…` |
| 2 | [**AnythingLLM**](https://github.com/Mintplex-Labs/anything-llm) | 课程知识库与 RAG 助教底座 | `Tool` | 必看核心 | ⭐ 69.7k<br><sub>2026-12-24</sub> | 开箱即用的全栈私有化文档对话与 AI Agent 工具，以极低的部署运维门槛实现多课程工作区隔离、知识溯源与网页嵌入式助教交付。<br><sub>💡 提供桌面客户端与 Docker 服务端双形态，支持按期次或课程模块建立隔离的 Workspace；内置一键生成的网页嵌入聊天气泡（Embed Widget）、细粒度角色权限管理与原文引用展…</sub> | `独立讲师可直接安装桌面端本地调试课程资料，或部署 Docker 多用户版为不同课程创建独立 Workspace，开启文档引用并复制 Emb…` |
| 3 | [**FastGPT**](https://github.com/labring/FastGPT) | 课程知识库与 RAG 助教底座 | `Platform` | 必看核心 | ⭐ 30.2k<br><sub>2026-12-29</sub> | 专注中文场景的开源知识库问答与 AI 流程编排平台，凭借 QA 数据预处理、低门槛私有部署与多渠道分享能力，广泛应用于国内知识付费训练营答疑机器人。<br><sub>💡 原生针对中文知识问答优化，支持将课程长文与视频字幕自动拆分为高质量 QA 问答对以显著提升召回精度；内置可视化流程编排、变量记忆与免登录分享链接，与国内企业微信、公众号及私域交付生态契合度…</sub> | `使用官方 Docker Compose 快速部署，按课程章节建库并启用 QA 拆分与索引增强，配置带边界约束的助教提示词后，通过 API…` |
| 4 | [**Mr. Ranedeer AI Tutor**](https://github.com/JushBJJ/Mr.-Ranedeer-AI-Tutor) | 苏格拉底式 AI 导师与多智能体课堂 | `Template` | 必看核心 | ⭐ 29.5k<br><sub>2025-09-30</sub> | GitHub 最具影响力的开源个性化 AI 导师提示词框架，以模块化配置与指令化教学流著称，是设计自适应苏格拉底课程助教的必学范本。<br><sub>💡 采用高度结构化的学员配置矩阵，支持动态切换认知深度（小学至博士）、学习风格（视觉/语言/主动/反思）、沟通模式（含苏格拉底启发式）与语气框架，并内置 `/plan`、`/test`、`/c…</sub> | `从仓库获取结构化 Prompt 模板，结合课程大纲裁剪配置项与默认学习风格，注入 Dify、Open WebUI 或自定义 Agent 的…` |
| 5 | [**LangBot**](https://github.com/langbot-app/LangBot) | 私域社群与多端 IM 交付网关 | `Tool` | 必看核心 | ⭐ 27.7k<br><sub>2026-12-29</sub> | 开源多平台即时通讯 AI 机器人网关，作为 Dify/FastGPT 课程知识库与微信、飞书、Discord 等私域学员群之间的核心交付桥梁。<br><sub>💡 Apache-2.0 商用友好的多平台 IM 机器人生产级框架，一站式打通企业微信、微信公众号、飞书、钉钉、QQ、Discord、Telegram 与 Slack；原生支持无缝桥接 Dif…</sub> | `通过 Docker 或桌面端部署 LangBot，在 Web 控制台绑定学员社群 IM 通道，并将对话后端指向已建好的 Dify 或 Fa…` |
| 6 | [**Pipecat**](https://github.com/pipecat-ai/pipecat) | 开源实时语音助教与口语陪练引擎 | `Framework` | 必看核心 | ⭐ 18.3k<br><sub>2026-12-28</sub> | 开源实时语音与多模态 AI Agent 编排框架，凭借毫秒级流式处理、自然打断控制与结构化课程对话状态机，成为自建口语陪练与语音助教的核心引擎。<br><sub>💡 行业领先的 Python 实时语音与多模态对话流水线框架，具备帧级音频流调度、自然抢话打断（Barge-in）与 **Pipecat Flows** 结构化状态机，非常适合构建需严格按课程…</sub> | `通过 `pip install pipecat-ai` 安装并串联 STT（如 Deepgram/Whisper）、低延迟 LLM 与流式…` |
| 7 | [**Google LearnLM（教学对齐技术报告）**](https://arxiv.org/abs/2412.16429) | AI 教学设计理念与标杆范式 | `Guide` | 必看核心 | —<br><sub>2024.12 技术报告 / 能力已融…</sub> | Google 联合 DeepMind 发布的教育专属大模型技术报告《LearnLM: Improving Gemini for Learning》，奠定了现代 AI 助教“以学习科学为核心”的设计与评测标准。<br><sub>💡 系统提出“教学指令遵循（Pedagogical Instruction Following）”框架，将主动学习激励、认知负荷管理、适应性支架搭建与苏格拉底引导直接融入模型后训练与评估体系，…</sub> | `研读 arXiv:2412.16429（及早期报告 arXiv:2405.15928）中的教学评估维度与系统指令范式，直接将其转化为自建课…` |
| 8 | [**Khanmigo（可汗学院 AI 导师范式）**](https://www.khanmigo.ai/) | AI 教学设计理念与标杆范式 | `Platform` | 必看核心 | —<br><sub>商业标杆 / 持续演进</sub> | 可汗学院打造的全球标杆级苏格拉底式 AI 个人导师与教师助手，在启发式对话约束、低延迟交互及计算防幻觉方面为课程助教产品树立了行业样板。<br><sub>💡 确立了 AI 助教产品设计的黄金法则——“做教练而不直接给答案（Coach, Don't Give Answers）”；结合分步脚手架引导、Python 计算工具抑制数学幻觉，以及“下一题…</sub> | `深度体验并拆解 Khanmigo 的学生引导流程、卡点分级提示话术与安全防越狱护栏，将其交互状态机（诊断 -> 提示 -> 拆解 -> 鼓…` |
| 9 | [**Open WebUI**](https://github.com/open-webui/open-webui) | 课程知识库与 RAG 助教底座 | `Platform` | 强烈推荐 | ⭐ 162.4k<br><sub>2026-12-29</sub> | 高人气开源自托管 AI 交互门户，支持课程知识集合、自定义助教预设与学员权限分级，适合高客单课程直接打造品牌化专属 AI 学习工作台。<br><sub>💡 拥有接近 ChatGPT 的流畅交互体验，支持为每门课创建专属 Knowledge Collections 与预设角色模型（自定义 System Prompt 与关联知识库），内置 RBA…</sub> | `通过 Docker 或 pip 启动后，在 Workspace 中上传课程资料并绑定自定义“课程助教 Model”，按班级分配用户组权限，…` |
| 10 | [**RAGFlow**](https://github.com/infiniflow/ragflow) | 课程知识库与 RAG 助教底座 | `Framework` | 强烈推荐 | ⭐ 96.3k<br><sub>2026-12-29</sub> | 基于深度文档理解的企业级开源 RAG 引擎，擅长攻克复杂版式教材与专业课件的高精度解析难题，为严肃课程提供“有据可查”的零幻觉答疑底座。<br><sub>💡 核心优势在于自研 DeepDoc 深度文档理解引擎，能精准解析多栏 PDF 教材、复杂表格、PPT 讲义、数学公式与扫描件；提供可溯源的原文切片高亮定位，有效消除财税、法考、医学、理工科等…</sub> | `通过 Docker Compose 启动（需配置相应内存与算力资源），在建库时针对课件类型选择教材/PPT/QA 等专属解析模板，并开启引…` |
| 11 | [**AstrBot**](https://github.com/AstrBotDevs/AstrBot) | 私域社群与多端 IM 交付网关 | `Tool` | 强烈推荐 | ⭐ 49.0k<br><sub>2026-12-29</sub> | 主打高扩展插件生态的开源多端 IM AI 助教框架，帮助课程主理人低成本在多平台社群部署带群聊上下文记忆与知识库检索的伴学机器人。<br><sub>💡 社区生态极其活跃的开源多平台 LLM 聊天机器人与开发框架，支持企微、飞书、钉钉、QQ、Discord 与 Telegram 等主流学员聚集地；内置轻量知识库、MCP 协议支持、丰富插件市…</sub> | `采用 Docker 一键启动并进入 Web 管理面板，配置目标社群适配器与 Dify/FastGPT 或自有大模型后端，按需安装群管、日程…` |
| 12 | [**LiveKit Agents**](https://github.com/livekit/agents) | 开源实时语音助教与口语陪练引擎 | `Framework` | 强烈推荐 | ⭐ 16.1k<br><sub>2026-12-29</sub> | 面向生产环境的开源实时音视频 AI Agent 框架，兼具高并发 WebRTC 传输、精准语义停顿识别与多端接入能力，适合打造商业级实时语音课程导师。<br><sub>💡 构建在开源 WebRTC 实时通信引擎之上的生产级音视频 AI Agent 框架，提供语义轮次检测（减少误打断学员思考）、跨端 SDK（Web/iOS/Android/电话呼入）与实时视频…</sub> | `使用 Python 或 Node.js SDK 编写语音助教 Worker 并接入自建或云端 LiveKit Server，挂载课程 RA…` |
| 13 | [**Awesome-AI-Era-Edu**](https://github.com/THU-MAIC/Awesome-AI-Era-Edu) | 行业权威综述与研究雷达 | `Awesome List` | 强烈推荐 | ⭐ 97<br><sub>2025-06-09</sub> | 清华大学 MAIC 团队持续维护的大模型时代 AI 教育权威 Awesome List，汇聚智能辅导、自动评估与模拟课堂领域的顶级论文、基准与开源生态。<br><sub>💡 系统整理大模型与 Agent 时代的 AI 教育前沿文献、数据集与工程项目，完整覆盖智能辅导系统（ITS）、自动化出题（AQG）、自动作文与作业评分（AES）、课程 RAG 助教及模拟课堂…</sub> | `作为课程产品架构师与 EdTech 研发团队的常备研究雷达，按需查阅 ITS、AES 与多智能体课堂专题论文及对应开源代码。` |
| 14 | [**EasyGrader**](https://github.com/ChaoanLi/EasyGrader) | AI 作业自动批改与 LMS 反馈 Bot | `Tool` | 强烈推荐 | ⭐ 0<br><sub>2026-10-20</sub> | 面向讲师与助教的多模型开源 AI 作业批改工作台，支持多格式文档与代码作业的量规化自动评分与反馈生成，大幅压缩训练营作业点评耗时。<br><sub>💡 全栈开源（React + TypeScript + Express）作业批改工作台，原生解析 PDF、Jupyter Notebook (`.ipynb`)、Python 代码与 Mark…</sub> | `克隆后启动前后端服务并填入任意兼容模型 API Key，上传课程评分标准与批量学员作业文件，即可自动生成逐项得分与建设性评语供讲师复核导出。` |
| 15 | [**Harvard CS50.ai（橡皮鸭助教实证报告）**](https://doi.org/10.1145/3626252.3630938) | AI 教学设计理念与标杆范式 | `Guide` | 强烈推荐 | —<br><sub>2024 SIGCSE 经典论文 /…</sub> | 哈佛经典课程 CS50 落地大规模 AI 助教的权威论文《Teaching CS50 with AI》，详述了高口碑启发式编程助教的护栏机制、用户体验与教学实证效果。<br><sub>💡 哈佛大学 David J. Malan 团队发表于 ACM SIGCSE 2024 的实证论文，完整披露 CS50.ai“橡皮鸭调试器”如何通过严格的启发式护栏模拟 1:1 人类助教体验（…</sub> | `阅读该论文的架构设计与护栏提示策略，将其应用到编程、数据分析、AI 实战等技能类课程的在线答疑 Bot 中，避免学员用 AI 助教直接套取…` |
| 16 | [**OpenAI ChatGPT Study Mode & 教学指南**](https://openai.com/index/chatgpt-study-mode/) | AI 教学设计理念与标杆范式 | `Guide` | 强烈推荐 | —<br><sub>官方指南 / 持续更新</sub> | OpenAI 官方推出的引导式学习模式与 AI 教学最佳实践文档，系统示范了如何将通用大模型约束为循序渐进、注重主动回忆的交互式课程导师。<br><sub>💡 官方将苏格拉底式教学工程化沉淀为原生 Study Mode：通过动态摸底学员基础、分块拆解复杂知识点、穿插即时理解小测与克制给答案的引导风格，配合 Teaching with AI 指南为…</sub> | `参考 OpenAI Study Mode 官方说明与教学指南，拆解其“先诊断水平、单步只抛一问、阶段性复盘检测”的对话节奏，并写入 Dif…` |
| 17 | [**DeepTutor**](https://github.com/HKUDS/DeepTutor) | 苏格拉底式 AI 导师与多智能体课堂 | `Framework` | 前沿追踪 | ⭐ 69.7k<br><sub>2026-12-28</sub> | 香港大学 HKUDS 开源的多智能体个性化辅导框架，将静态答疑升级为具备长期学习记忆、混合 RAG 检索与主动难度调节的智能伴学引擎。<br><sub>💡 采用 Apache-2.0 协议的 Agent-Native 终身辅导平台，独创 Trace Forest 长期学习记忆以追踪学员薄弱环节并动态校准难度；支持教材/讲义/论文混合 RAG、…</sub> | `按仓库文档配置 Python 环境与 LLM API 后启动，上传课程教材或讲义即可构建具备持久记忆、错题溯源与分步讲解能力的专属 AI…` |
| 18 | [**MaxKB**](https://github.com/1Panel-dev/MaxKB) | 课程知识库与 RAG 助教底座 | `Platform` | 进阶扩展 | ⭐ 23.8k<br><sub>2026-12-29</sub> | 飞致云开源的强大易用型企业知识库问答系统，擅长以无侵入浮窗方式快速为现有网校与知识付费站赋能 7×24 智能助教，并支持运营侧持续标注调优。<br><sub>💡 专注企业级与网校级知识库问答落地，支持零代码生成浮窗脚本快速嵌入既有课程平台、Moodle 或独立站；内置问题命中日志分析、人工修正答案反哺知识库与国产大模型全兼容能力，运维极简。</sub> | `通过单条 Docker 命令快速启动，上传课程文档与高频 QA 后，在应用设置中开启命中优化与问题推荐，复制浮窗嵌入代码即可上线课程答疑入…` |
| 19 | [**live-voice-tutor**](https://github.com/oyekamal/live-voice-tutor) | 开源实时语音助教与口语陪练引擎 | `Workflow` | 进阶扩展 | ⭐ 6<br><sub>2026-07-19</sub> | 基于 Pipecat 的开源实时语音 AI 导师实战样板工程，重点攻克浏览器端语音对话回声串扰难题，适合作为语音助教 MVP 的快速起手模板。<br><sub>💡 基于 Pipecat 与浏览器 WebRTC 实现的开箱即用实时语音 AI 导师参考实现（Deepgram STT + Groq/Anthropic LLM + Cartesia TTS）…</sub> | `克隆项目并配置 STT/LLM/TTS 环境变量，启动轻量 Python 后端与 Web 客户端即可本地跑通低延迟实时语音辅导原型，并按需…` |
| 20 | [**AWS Sample AI Grade Assistant**](https://github.com/aws-samples/sample-ai-grade-assistant) | AI 作业自动批改与 LMS 反馈 Bot | `Workflow` | 进阶扩展 | ⭐ 4<br><sub>2026-06-17</sub> | AWS 官方发布的 Moodle 生成式 AI 作业批改与反馈参考实现，为中大型网校与机构将 AI 批改无缝嵌入现有 LMS 教学流程提供生产级架构蓝图。<br><sub>💡 AWS 官方开源的 LMS（Moodle）AI 作业批改参考架构，基于 AWS CDK、Python Lambda 与 React 构建，完整示范从 LMS 自动同步作业提交、按课程评估配…</sub> | `参考仓库中的 CDK 架构定义与 Moodle 接口集成逻辑部署至云端，或直接复用其“拉取提交 -> 量规评估 -> 人机审核 -> 写回…` |
| 21 | [**socratic-learning（苏格拉底学习 Skill）**](https://github.com/RyanKung/socratic-learning) | 苏格拉底式 AI 导师与多智能体课堂 | `Template` | 进阶扩展 | ⭐ 0<br><sub>2026-12-05</sub> | 面向现代 Agent 生态的开源苏格拉底自学技能包，把“逐页启发教学 + 拒绝直接剧透习题答案”打包为可复用、可随数字课程一起交付的轻量 Skill。<br><sub>💡 以现代 AI Agent Skill（`SKILL.md`）形态封装苏格拉底自学流程，喂入课程 PDF 或讲义即可逐页展开概念追问与例题引导，在学员明确放弃前严格隐藏习题答案，示范了轻量化…</sub> | `将仓库中的 `SKILL.md` 加载到支持 Agent Skills 的本地 AI 助手环境中，附带课程 PDF 讲义或章节笔记即可启动…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 教学指令遵循微调（Pedagogical Post-Training）常态化：类似 Google LearnLM 的学习科学对齐能力持续下沉至主流闭源与开源模型，显著降低“直接剧透答案”的提示词对抗成本。
- [ ] 持久化学习记忆与认知诊断图谱：从单轮问答演进为类似 DeepTutor Trace Forest 的长期记忆架构，持续追踪学员概念盲区并主动推送间隔重复复习与变式练习。
- [ ] “课程交付物即 Agent Skill”新范式：讲师除交付视频和讲义外，同步分发标准化的 `SKILL.md` 苏格拉底学习包与本地知识包，让学员直接在个人 AI 助手中完成交互式通关。
- [ ] 全双工音视频与白板协同伴学：结合 WebRTC、低延迟语音流与实时屏幕/画板视觉理解，实现能“看着学员解题步骤或代码界面”即时语音纠偏的 1v1 辅导体验。
- [ ] 多智能体沉浸式模拟课堂（MAIC）：类似清华大学 OpenMAIC 的“AI 讲师 + 多角色 AI 同学”班级生态走向普及，通过同伴辩论、角色扮演与案例演练拉升在线完课率。
- [ ] 过程性作业防作弊与透明量规批改：从单纯批改结果转向结合 Rubric 评分量规、动态个性化抽题及人机协同复核（Human-in-the-Loop），在提效同时守住教学评估公信力。
- [ ] 端侧小模型与隐私合规化私有部署：随着高性价比开源小模型与桌面 RAG 成熟，企业内训、职业考证与高校课程更倾向零数据出境的本地化专属助教部署。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
