# 01. 爆款课程设计、教学法与知识产品结构模板

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-education-course-creation/#cat=curriculum-product-design) · [📥 待补充留空区](../BACKLOG.md)

> 系统整合高完课率数字课程与知识产品的底层教学法、训练营交互架构、微课原子化引擎、AI 辅助教研工具链及“免费试读—微课转化—旗舰交付”商业梯度体系，覆盖 22 个经核实的权威开源项目、工具平台与实战指南，助力知识产品架构师实现从大纲设计到高复购变现的端到端工程化落地。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **184,334** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

传统录播课与静态电子书的完课率常年徘徊在 3%~10%，核心症结在于“供给导向的知识点堆砌”而非“结果导向的能力迁移”。在免费信息极度过剩的 AI 时代，知识付费产品的核心壁垒已从“信息差”转向“高完课率交付体验与可验证的结果转化”。本专题围绕爆款课程设计与变现全链路，构建了五大结构化支柱：

### 一、以终为始：逆向教学设计与去水分架构
高完课率始于立项阶段的克制。以范德堡大学、MIT 推崇的 **Understanding by Design (UbD)** 与 Cathy Moore 的 **Action Mapping** 为基石，课程架构必须严格遵循“确定终局能力与交付物（Outcome）→ 设计可检验评估与实操演练（Evidence）→ 倒推最小必要讲义（Activity）”的三阶逆向逻辑，配合 **The Carpentries** 认知负荷控制原则，彻底砍掉不服务于结果产出的理论冗余。

### 二、双轨交付引擎：微课原子化与训练营机制
针对不同客单价与学习场景，课程结构呈现清晰的“双轨演进”：在自学与低价引流侧，遵循“1 单元 = 1 目标 = 3~5 分钟”原则，采用“痛点钩子→核心法则→案例拆解→低门槛互动检验→行动清单”五步微课结构，借助 **H5P**、**LiaScript**、**7taps** 与 **Mini Course Generator** 将被动观看转为高频主动回忆；在高客单价实战交付侧，引入 **Maven** 与 **Disco** 代表的 **Cohort-Based Course (CBC)** 训练营机制，依托同步截止日期、同伴互评与 Wes Kao 的**状态切换法（State Change Method）**，将完课率系统性拉升至 70%~90%+。

### 三、AI 教研流水线与工程化模板复用
AI 正在将课程生产周期从数月压缩至数周：创作者可用 **NotebookLM** 对自有文章、访谈与行业报告进行零幻觉溯源，一键提炼大纲与双人播客导学；通过 **Educhain** 或 **Coursebox AI** 批量生成分级测验、评分量规与正反案例；前沿团队更可探索清华大学开源的 **OpenMAIC** 多智能体互动课堂。在目录组织上，直接复用 **Microsoft Learn+Build 双轨蓝本**、**curriculum-template** 与 **Quarto** 单源多发体系，即可确保课程结构专业且易于迭代。

### 四、从免费试读到正价转化的价值阶梯
单靠硬推高价课已难以为继。成熟的知识产品矩阵应依托 **Kit** 邮件微课引擎、**Podia** 阶梯定价模型或开源自托管的 **CourseLit**，设计“公开试读/5 天教育型邮件微课（交付快速赢、放大系统痛点）→ 低价工具包/卡片微课（筛选付费意愿）→ 正价旗舰课/训练营（完成核心能力跃迁）→ 私域社群与高阶复购”的平滑转化漏斗，让高完课率与学员作品集成为最低成本的口碑增长飞轮。

## ⚡ 实操落地路线

1. 逆向定义终局产出与核心交付物：基于 UbD 与 Action Mapping 明确学员结课后可交付的具体成果（如上线项目、决策清单或业务模板），删减所有与该成果无关的背景科普。
2. 套用模块化课程骨架并拆解原子微课：复用 `curriculum-template` 或微软 `Learn + Build` 双轨结构，将学习路径拆解为 3~5 分钟独立微课，每节严格落地“钩子→实操→案例→自测→行动项”。
3. 运行 AI 教研管线批量生成大纲与案例：将自有经验文档与行业案例导入 NotebookLM 提炼课程大纲与音频导学，借助 Educhain 或 Coursebox 自动生成分级题库、评分量规与正反对比案例。
4. 植入高完课率交互与社交督学机制：自学模块使用 H5P/LiaScript 嵌入分支情景练习与即时反馈；高客单训练营基于 Maven/Disco 架构设置硬截止日期、状态切换法直播与小组作业互评。
5. 搭建“免费试读→邮件微课→正价课”梯度漏斗：用 Quarto/CourseLit 发布公开试读样章，并配合 Kit 或 Mini Course Generator 上线 5 天自动化教育型邮件微课，先交付微成果再自然引出正价旗舰课。
6. 依据完课数据与学员作品持续迭代闭环：复盘各模块完课漏斗、测验错题率与作业卡点，针对高频阻塞环节增补“超具体实操（Super Specific How）”模板，并将优秀学员作品转化为下一期招生背书。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["1. 逆向目标定义 (UbD / Action Mapping)"] --> B["2. 评估证据与交付物设计 (作品/测验/案例)"]
    B --> C["3. AI 教研与模块化拆解 (NotebookLM / Educhain / 模板)"]
    C --> D["4. 多形态课程封装与产品梯度"]
    D --> D1["免费试读层 (5天邮件微课 / 卡片微课 / Quarto 样章)"]
    D --> D2["正价旗舰课 (交互微课 H5P / LiaScript / 录播实战)"]
    D --> D3["高客单训练营 (CBC 同步节奏 / 状态切换法 / 同伴互评)"]
    D1 -->|"快速赢与痛点放大"| D2
    D2 -->|"实战跃迁与深度督学"| D3
    D3 -->|"高完课率口碑与作品集"| E["私域复购与持续迭代闭环"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Generative AI for Beginners (Microsoft Curriculum Blueprint)**](https://github.com/microsoft/generative-ai-for-beginners) | 开源课程结构模板与行业导航 | `GitHub Repo` | 必看核心 | ⭐ 126.2k<br><sub>2026-12-24</sub> | 微软云布道团队打造的顶级开源课程结构标杆仓库，展现了面向全球开发者与大众学习者的高完课率模块化课程工程组织范式。<br><sub>💡 21 节模块化目录首创 `Learn`（原理拆解）与 `Build`（代码实战）双轨课型标签，单课集成视频导读、核心图文、多语言代码沙箱、课后挑战与延伸阅读。</sub> | `直接参考其 `00`~`21` 编号目录组织方式与每课 README 结构蓝本，复用其“导读→核心概念→动手演练→挑战任务”节奏搭建自有技…` |
| 2 | [**H5P Interactive Content Engine**](https://github.com/h5p/h5p-php-library) | 微课拆解结构与交互式课程引擎 | `GitHub Repo` | 必看核心 | ⭐ 157<br><sub>2026-12-22</sub> | 全球应用最广泛的开源 HTML5 交互式微课内容标准与核心后端引擎，帮助课程创作者将单向图文视频升级为高参与度的互动微课体验。<br><sub>💡 覆盖互动视频、分支情景模拟（Branching Scenario）、拖拽排序、闪卡与热点标注等数十种微交互题型，支持无缝嵌入主流 LMS 与自建站点。</sub> | `可通过 Moodle/WordPress/Drupal 官方插件或直接集成 `h5p/h5p-php-library` 部署，在每 3~5…` |
| 3 | [**Action Mapping**](https://blog.cathy-moore.com/action-mapping/) | 逆向教学设计与绩效导向教学法 | `Framework` | 必看核心 | —<br><sub>经典方法论 / 活跃维护</sub> | 由资深教学设计师 Cathy Moore 创建的行动映射法，融合绩效咨询与逆向设计理念，专为职场技能培训与实战型数字课程剔除“水分”、直击真实行为转化。<br><sub>💡 以可量化业务/技能行为改变为核心节点，用可视化流程图强制先设计逼真决策演练，再补齐“完成演练所需的最小知识量”。</sub> | `通过官网方法论与可视化映射步骤，围绕单一商业结果绘制行为节点，把所有无法支撑实操练习的背景科普直接移入延伸附录。` |
| 4 | [**Google NotebookLM**](https://notebooklm.google.com/) | AI 辅助大纲、多智能体课堂与案例生成工具 | `Tool` | 必看核心 | —<br><sub>持续高频迭代</sub> | Google 推出的自有知识库溯源合成与研究工作台，是知识创作者将零散经验、长文与访谈转化为结构化课程大纲、案例手册及音频体验课的超级杠杆。<br><sub>💡 严格基于上传资料进行带引用溯源的零幻觉提炼，一键产出课程大纲、FAQ、学习指南、案例拆解与极具临场感的双人对话音频播客（Audio Overviews）。</sub> | `将个人原创文章、咨询实录、行业报告与访谈稿批量导入笔记本，先提炼结构化课程大纲与高频学员疑问，再生成双人音频微课作为免费试听或伴学资料。` |
| 5 | [**Kit (Educational Email Course & Funnel Engine)**](https://kit.com/) | 免费试读到正价转化产品梯度与自托管交付 | `Platform` | 必看核心 | —<br><sub>行业主流平台 / 活跃运营</sub> | 面向知识创作者的邮件营销与自动化转化中枢，堪称以“免费 5 天教育型邮件微课”替代低效静态 PDF、稳定转化旗舰正价课程的行业金标准。<br><sub>💡 原生支持 Opt-in 落地页、5~7 天自动化教育型邮件微课（EEC）序列、点击行为打标签与精细化分支催单，是私域转化效率最高的创作者漏斗中枢。</sub> | `搭建单页承诺型落地页承接公域流量，配置 5 天“快速赢→破除误区→案例证明→揭示系统缺口→过渡正价课”自动化邮件序列并关联结账页。` |
| 6 | [**Maven & Course Accelerator**](https://maven.com/) | 训练营架构与高完课率交付 | `Platform` | 必看核心 | —<br><sub>主流商业平台 / 活跃运营</sub> | 全球标杆级训练营课程（Cohort-Based Course, CBC）平台及配套课程加速器，通过强社交督学、直播实操与同伴互评系统解决传统录播课完课率极低的痛点。<br><sub>💡 内置同步开营节奏、作业提交截止线、小组讨论与官方 Course Accelerator 课程孵化体系，将在线课程完课率提升至 70%~90%+。</sub> | `在 Maven 官网注册讲师账号并参与 Course Accelerator 方法论培训，完成课程定位验证、大纲共创与首期高客单训练营招募。` |
| 7 | [**MIT TLL Backward Design Framework**](https://tll.mit.edu/teaching-resources/course-design/backward-design/) | 逆向教学设计与绩效导向教学法 | `Framework` | 必看核心 | —<br><sub>活跃维护</sub> | 麻省理工学院教学实验室推出的预期学习成果（ILOs）驱动课程逆向设计框架，将教学重心从“讲师覆盖了多少内容”彻底转向“学员实际掌握并能迁移何种能力”。<br><sub>💡 强调“预期学习成果（ILOs）—形成性评估—课堂活动”的迭代三角对齐，并提供可落地的可衡量行为动词撰写范式。</sub> | `在线查阅 MIT 课程设计蓝图，将课程商业承诺拆解为可验证的 ILOs，若某目标无法设计实操考核则立即精简或重写。` |
| 8 | [**The State Change Method (Wes Kao)**](https://www.weskao.com/blog/the-state-change-method) | 训练营架构与高完课率交付 | `Guide` | 必看核心 | —<br><sub>长期经典指南</sub> | altMBA 与 Maven 联合创始人 Wes Kao 总结的直播课与训练营核心教学指南，拆解如何通过高频注意力状态切换消除在线课堂疲劳、大幅拉升直播留存与完课率。<br><sub>💡 提出每 5~10 分钟交替使用微讲授、聊天区风暴、热座点评与分组讨论的“状态切换法”，并配套“Super Specific How”超具体实操框架提升感知价值。</sub> | `精读文章并在设计每场 60 分钟直播课逐字稿时，预先编排至少 5~8 个互动状态切换触发点，杜绝单向念 PPT。` |
| 9 | [**Understanding by Design (UbD) Course Design Guide**](https://cft.vanderbilt.edu/guides-sub-pages/understanding-by-design/) | 逆向教学设计与绩效导向教学法 | `Guide` | 必看核心 | —<br><sub>经典权威 / 长期维护</sub> | 范德堡大学教学中心发布的经典逆向设计（Backward Design / UbD）权威实践指南，由 Ryan S. Bowen 编写，系统阐释 Grant Wiggins 与 Jay McTighe 提出的以终局理解为核心的课程规划框架。<br><sub>💡 将逆向设计拆解为“预期成果→评估证据→学习活动”三阶闭环，提供三层内容优先级过滤法，彻底根治课程照本宣科与重点失焦。</sub> | `直接访问在线指南，结合其中的三阶段模板在课程立项前先撰写学员终局能力清单与考核标准，再反推章节目录。` |
| 10 | [**Quarto Publishing System**](https://github.com/quarto-dev/quarto-cli) | 开源课程结构模板与行业导航 | `GitHub Repo` | 强烈推荐 | ⭐ 6.32k<br><sub>2026-12-28</sub> | 基于 Pandoc 的新一代开源科学、技术与知识出版系统，完美支撑“免费公开试读网站引流 + 付费深度讲义与课件多格式交付”的内容架构。<br><sub>💡 支持从同一套 Markdown/Notebook 课程源码单源多发编译为在线试读网站、PDF 讲义、电子书与 Reveal.js 交互式幻灯片，原生集成代码执行与数学公式渲染。</sub> | `安装 Quarto CLI 后使用 `quarto create project website` 或 `book` 初始化课程文档库，结…` |
| 11 | [**CourseLit**](https://github.com/codelitdev/courselit) | 免费试读到正价转化产品梯度与自托管交付 | `GitHub Repo` | 强烈推荐 | ⭐ 1.32k<br><sub>2026-12-29</sub> | 定位为 Teachable 与 Podia 开源替代方案的全功能自托管知识付费建站与 LMS 系统，支持一站式承载“免费试读内容→低价资料包→正价数字课程”全梯度变现。<br><sub>💡 开箱内置在线课程托管、免费数字资料下载、公开试读博客、会员社区与 Stripe 支付集成，零平台交易抽成且完全掌握学员私域数据主权。</sub> | `通过 Docker 或 Node.js 部署至自有云主机并绑定独立品牌域名，用内置博客与免费微课做 SEO/私域试读引流，直接在同一站点完…` |
| 12 | [**Educhain**](https://github.com/satvik314/educhain) | AI 辅助大纲、多智能体课堂与案例生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 390<br><sub>2026-05-29</sub> | 基于生成式 AI 与 LangChain 构建的开源 Python 教育内容工程化 SDK，适合教研团队与独立开发者以代码流水线方式批量生产课程大纲、案例习题与学习包。<br><sub>💡 提供标准化 Python API，可直接从纯文本、PDF、网页 URL 或 YouTube 视频批量提取知识点，自动化生成分级教案、多选题库（MCQs）、闪卡与学习路径。</sub> | `执行 `pip install educhain`，配置 OpenAI 或 Google Gemini API Key，通过 `qna_e…` |
| 13 | [**LiaScript**](https://github.com/LiaScript/LiaScript) | 微课拆解结构与交互式课程引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 293<br><sub>2026-12-21</sub> | 将扩展 Markdown 语法即时渲染为全功能交互式在线微课的开源解释器与生态，极度适配版本化管理的技术类、实操类开放教育资源（OER）与免费试读微课。<br><sub>💡 纯文本驱动交互课程开发，原生支持内嵌测验、多语种语音合成（TTS）、浏览器代码执行沙箱与分步动画，并可一键导出 SCORM/xAPI 课件包。</sub> | `在 GitHub 编写扩展 Markdown 课程文件，直接通过 LiaScript 在线解析器免后端托管发布，或本地使用 `npm` 工…` |
| 14 | [**The Carpentries Collaborative Lesson Development Training**](https://github.com/carpentries/lesson-development-training) | 逆向教学设计与绩效导向教学法 | `GitHub Repo` | 强烈推荐 | ⭐ 15<br><sub>2026-12-15</sub> | 全球知名开源技术培训组织 The Carpentries 维护的协作式课程开发训练体系，是技术与实操类高完课率课程的开源教研金标准。<br><sub>💡 将逆向设计深度适配短时高密度实战工作坊，系统覆盖学员画像（Learner Profiles）、认知负荷管理、概念图与高频形成性测验设计。</sub> | `浏览 GitHub 仓库或基于 The Carpentries Workbench 使用 Markdown 克隆标准教案结构，用于团队协作…` |
| 15 | [**Project-Based Curriculum Template**](https://github.com/jlooper/curriculum-template) | 开源课程结构模板与行业导航 | `Template` | 强烈推荐 | ⭐ 9<br><sub>2023-10-12</sub> | 由前微软首席布道师 Jen Looper 主导设计的项目制（Project-Based）课程仓库模板，将高完课率所需的课前预热、实操引导与课后巩固固化为可复用目录脚手架。<br><sub>💡 开箱提供 12 周/24 课标准骨架，每节完整预置课前摸底测验、分步项目教程、课后自测题、实战作业与进阶挑战模板，大幅降低课程初始化设计成本。</sub> | `在 GitHub 点击 `Use this template` 一键复刻为自有课程仓库，按周填充项目实操讲义与测验题，并可配合静态站点工具…` |
| 16 | [**7taps Microlearning**](https://www.7taps.com/) | 微课拆解结构与交互式课程引擎 | `Tool` | 强烈推荐 | —<br><sub>成熟商用 / 含免费社区版</sub> | 移动优先的卡片式微课制作与零摩擦分发工具，严格围绕“1 单元 = 1 核心目标 = 3 分钟”认知模型构建高完课率碎片化学习体验。<br><sub>💡 采用社交媒体 Stories 式竖屏卡片流与 AI 草稿生成，支持免登录通过链接、邮件、Slack/Teams 与二维码直接推送，并内置间隔重复巩固测验。</sub> | `登录 Web 编辑器输入主题或上传文档生成 5~7 张卡片式微课，通过免登录短链嵌入公众号/社群/邮件序列，3 天后自动触发复习微测验。` |
| 17 | [**Coursebox AI**](https://www.coursebox.ai/) | AI 辅助大纲、多智能体课堂与案例生成工具 | `Tool` | 强烈推荐 | —<br><sub>活跃运营 (Freemium SaaS)</sub> | 集 AI 课程大纲生成、互动评测与轻量化 LMS 于一体的现代课程创作平台，大幅压缩从原始资料到结构化可售数字课程的冷启动周期。<br><sub>💡 支持上传自有文档/视频在分钟级生成课程大纲、互动测验与评分量规（Rubrics），内置 AI 助教批改并支持 SCORM/LTI 导出与无限学员托管。</sub> | `注册免费版或创作者版，上传已有电子书、讲稿或培训视频一键拆出课程结构与练习题，微调后直接发布或在外部 LMS 中通过 SCORM 导入。` |
| 18 | [**Disco Social Learning Platform**](https://disco.co/) | 训练营架构与高完课率交付 | `Platform` | 强烈推荐 | —<br><sub>活跃运营 (SaaS)</sub> | 面向社群驱动型训练营与知识学院打造的 AI 原生社交学习平台，专为高互动、强留存的私域课程交付与规模化开营而设计。<br><sub>💡 将课程路径、实时日程、社群频道、小组项目与 AI 自动督学深度融合，支持多期训练营模板一键克隆复用与私域学习学院品牌化交付。</sub> | `通过 SaaS 后台创建学习社群与训练营排期，配置课前预习、直播提醒、作业互评与结业证书自动化流程。` |
| 19 | [**Mini Course Generator**](https://minicoursegenerator.com/) | 微课拆解结构与交互式课程引擎 | `Tool` | 强烈推荐 | —<br><sub>活跃运营 (SaaS)</sub> | 面向创作者与营销增长的 AI 卡片微课生成平台，同时打通微课原子化拆解、网站内嵌试读与 Lead Magnet 线索捕获变现闭环。<br><sub>💡 专注将 PDF、URL 或提示词一键拆解为可嵌入网页的卡片微课，原生集成留资表单、支付网关与结业证书，极其适合制作免费获客微课与低价体验课。</sub> | `使用 AI Assistant 输入受众痛点生成大纲与卡片内容，将生成的微课以卡片网格嵌入落地页，设置中途解锁表单引导潜客进入私域或正价课…` |
| 20 | [**Podia Digital Products Pricing & Product Ladder Guide**](https://www.podia.com/articles/comprehensive-guide-to-pricing-digital-products) | 免费试读到正价转化产品梯度与自托管交付 | `Guide` | 强烈推荐 | —<br><sub>官方核心指南 / 持续更新</sub> | 知名一体化知识变现平台 Podia 发布的数字产品定价与价值阶梯实战指南，清晰梳理从免费试读获客到高客单价正价课程转化的完整商业产品梯度设计。<br><sub>💡 系统拆解免费诱饵（Lead Magnet）、低价引流模板/微课（Tripwire）、正价旗舰课与周期会员社群的定价锚点与心理阶梯设计，兼具战略框架与实操案例。</sub> | `结合指南中的定价梯度矩阵盘点自身知识资产，先上线免费试读与 $19~$49 低价微课验证市场付费信号，再向上衔接百美元级旗舰正价课与社群。` |
| 21 | [**OpenMAIC (Open Multi-Agent Interactive Classroom)**](https://github.com/THU-MAIC/OpenMAIC) | AI 辅助大纲、多智能体课堂与案例生成工具 | `GitHub Repo` | 前沿追踪 | ⭐ 49.6k<br><sub>2026-12-29</sub> | 清华大学 MAIC 团队开源的多智能体互动课堂生成平台，可将任意主题或参考文档一键转化为多角色协作、带实时白板演示与情境讨论的沉浸式 AI 课堂。<br><sub>💡 基于 Next.js 与 LangGraph 编排 AI 讲师、助教与同学多角色互动，集成实时 SVG 板书绘图、TTS 语音讲授、互动测验与 PBL 仿真，支持导出可编辑 PPTX 与独…</sub> | `克隆仓库并配置 OpenAI/Claude/Gemini/DeepSeek API Key（可选接入 MinerU 解析复杂 PDF 讲义…` |
| 22 | [**Awesome AI Education**](https://github.com/KaynXu/awesome-ai-education) | 开源课程结构模板与行业导航 | `Awesome List` | 进阶扩展 | ⭐ 45<br><sub>2026-12-24</sub> | 经人工循证整理的 AI 教育实践与教学工具导航仓库，系统汇总提升课程设计、备课效率与教学互动质量的前沿工具与研究指南。<br><sub>💡 坚持人工循证筛选，覆盖 AI 教学设计、教案生成、自适应辅导、学习评测与开源教育项目，有效过滤营销噪音。</sub> | `作为课程架构师的常态化情报雷达，定期查阅仓库新增条目，发掘可用于提升课程互动性与教研效率的新兴开源工具。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 多智能体仿真互动课堂规模化落地：以 OpenMAIC 为代表的“AI 讲师 + AI 助教 + AI 同学”协同演练与实时白板教学架构，正加速从高校科研走向高客单价实战技能训练营。
- [ ] 千人千面动态自适应微课（Just-in-Time Curriculum）：课程形态将从静态固定大纲演进为基于学员能力诊断实时生成的补弱微课与定制化行业案例库。
- [ ] “播客化听学 + 交互式沙箱”多模态交付普及：结合 NotebookLM 式双人音频导学与浏览器内可执行代码/Prompt 练习，打通碎片化通勤听学与沉浸式桌面实操。
- [ ] 知识产品从“卖信息”加速转向“卖可执行 AI 资产”：纯理论录播溢价趋近归零，将教学大纲与即用型 AI Agent 工作流、模板库及评估量规绑定交付成为核心定价壁垒。
- [ ] 混合式“AI 异步微课 + 轻量高频训练营（Hybrid CBC）”成为主流：利用 AI 助教接管 80% 标准化概念讲解与作业初评，让主理人专注 20% 高互动热座点评与实战纠偏。
- [ ] 开源自托管与私有域主权学习栈回潮：为降低 SaaS 平台抽成与账号封禁风险，越来越多知识创作者采用 CourseLit、Quarto、LiaScript 与独立邮件列表构建自有变现闭环。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
