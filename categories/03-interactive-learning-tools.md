# 03. 交互式课件、代码沙箱与可视化教学工具

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-education-course-creation/#cat=interactive-learning-tools) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦提升数字课程溢价与私域交付体验的 22 款开源交互式教学神器，覆盖浏览器代码沙箱（Sandpack/WebContainers/TutorialKit/LiveCodes/Codapi）、零后端计算笔记本（marimo/JupyterLite/Quarto Live）、H5P/Lumi/LiaScript 互动课件、Excalidraw/tldraw/Manim/Motion Canvas/Mafs 教学白板与可视化动画、Slidev/Reveal.js/Code Hike 互动演示，以及 Anki/FSRS/Orbit 间隔重复记忆闭环，助力创作者打造零配置实操、高完课率、抗盗版的高客单价知识产品。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **470,314** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 核心痛点与课程溢价逻辑
传统图文专栏与单向录播视频正面临同质化严重、完课率低与极易被盗版搬运三大困局。通过引入浏览器内代码沙箱、交互式课件、程序化教学动画与间隔重复卡片，创作者能够将课程从“被动看视频”升级为“边学边练、即时反馈、长期留存”的沉浸式交付体验。这类强交互设施天然难以被录屏盗版，直接构成高客单价技术课与 AI 实战营的溢价护城河。

### 六大开源交互教学技术栈
1. **浏览器代码沙箱**：借助 WebAssembly（WASM）与浏览器虚拟化，Sandpack、StackBlitz WebContainers、TutorialKit、LiveCodes 与 Codapi 实现全栈与多语言代码零配置在线运行，彻底告别学员环境报错。
2. **反应式计算笔记本**：marimo、JupyterLite 与 Quarto Live 将 Python、R 及科学计算栈搬进浏览器，单文件即可交付带参数滑块与自动判题的 AI/数据科学互动教材。
3. **开源互动课件标准**：H5P 搭配 Lumi 离线编辑器及 LiaScript，可低成本制作带视频节点测验、分支情景与语音导览的富媒体课件，并导出标准 HTML/SCORM 包。
4. **白板与可视化动画**：Excalidraw 与 tldraw 赋能直播架构拆解与内嵌画板；Manim Community、Motion Canvas 与 Mafs 将抽象公式、算法演进转化为 3Blue1Brown 级动态视觉资产。
5. **互动演示与代码叙事**：Slidev、Reveal.js 与 Code Hike 让 Markdown 幻灯片与文档原生具备实时编码、代码变形动画与滚动聚光灯讲解能力。
6. **科学记忆巩固闭环**：Anki 卡组交付、新一代 FSRS 算法内核及 Orbit 嵌入式记忆介质，将短期听课转化为长期记忆资产。

### 零边际成本的私域交付策略
优先采用客户端 WASM 执行方案（如 JupyterLite、marimo WASM、WebContainers），可在静态站点上支撑万人并发实操而几乎零服务器算力开销。建议在变现架构上将视频降维为引流层，把“在线沙箱通关 + 互动测验 + 随课配套 Anki 记忆卡包”锁定在会员鉴权门户内，实现高客单价、高完课率与低盗版率的三重跃升。

## ⚡ 实操落地路线

1. 1. 选型定位：按课程形态匹配交互技术栈——前端/全栈选 TutorialKit 或 Sandpack，AI/数据课选 marimo WASM 或 JupyterLite，泛知识/职场课选 H5P + Lumi 制作互动视频与情景分支。
2. 2. 视觉资产升级：使用 Excalidraw/tldraw 绘制高辨识度手绘架构图，关键抽象原理片段用 Manim Community 或 Motion Canvas 生成程序化教学动画，配合 Slidev 或 Code Hike 编排代码步进演示。
3. 3. 零配置实训打包：将每节实操案例封装为浏览器端 WASM 沙箱（含预设依赖、Starter 代码与一键对照 Solution），并在关键节点加入 Quarto Live 或 H5P 随堂自动判题校验。
4. 4. 静态低成本鉴权部署：将互动课件与静态 WASM 产物托管至 Cloudflare Pages/Vercel 并接入会员登录鉴权，实现万人同时实操零后端容器算力开销且天然防录屏盗版。
5. 5. 记忆留存闭环交付：提炼每章核心概念批量生成课程专属 Anki（.apkg）卡包作为会员配套赠品，或在自有课程站集成 ts-fsrs / Orbit 实现正文内嵌智能间隔重复复习。
6. 6. 数据驱动持续迭代：采集学员在沙箱中的报错高频点、H5P 测验通过率与 FSRS 难记卡片分布，定向补充可视化图解与微调题干，持续放大完课率与私域转介绍口碑。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["课程内容研发与脚本设计"] --> B["演示与可视化制作层"]
  A --> C["浏览器零配置沙箱层"]
  A --> D["互动课件与评测层"]
  B --> B1["Slidev / Reveal.js / Code Hike"]
  B --> B2["Excalidraw / tldraw / Manim / Motion Canvas"]
  C --> C1["Sandpack / WebContainers / TutorialKit"]
  C --> C2["marimo / JupyterLite / LiveCodes / Codapi"]
  D --> D1["H5P + Lumi / LiaScript / Quarto Live"]
  B1 --> E["会员鉴权交互式课程站与私域交付"]
  B2 --> E
  C1 --> E
  C2 --> E
  D1 --> E
  E --> F["学后科学留存闭环 (Anki / FSRS / Orbit)"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Excalidraw**](https://github.com/excalidraw/excalidraw) | 教学白板、数学可视化与程序化教学动画 | `Tool` | 必看核心 | ⭐ 138.3k<br><sub>2026-12-28</sub> | 风靡全球技术圈的开源手绘风协作白板与系统架构绘图神器，是技术讲师制作高审美课程配图、开展直播实时系统设计推演与互动头脑风暴的首选标配工具。<br><sub>💡 辨识度极高的手绘草图视觉风格大幅拉近讲师与学员心理距离；支持端到端加密多人协作、海量社区架构图标库、文本一键生成 Mermaid 架构图，以及作为 React 组件嵌入课程系统。</sub> | `直接访问在线白板用于直播/录课板书，或通过 npm install @excalidraw/excalidraw 将手绘交互白板作为教学辅…` |
| 2 | [**tldraw**](https://github.com/tldraw/tldraw) | 教学白板、数学可视化与程序化教学动画 | `Framework` | 必看核心 | ⭐ 52.0k<br><sub>2026-12-23</sub> | 高性能、高扩展性的开源无限画布 SDK 与交互式白板引擎，既可直接作为在线授课白板使用，更是知识付费 SaaS 与训练营自研“多媒体互动学习画板”的顶级底层框架。<br><sub>💡 极致丝滑的 TypeScript 无限画布引擎，允许开发者自定义交互图形节点（如在画布内直接嵌入视频、代码块、思维卡片与实时表单），并积极探索 AI 画布交互工作流。</sub> | `npm install tldraw，在 React 应用中挂载 <Tldraw /> 即可获得完整无限画布，亦可通过自定义 ShapeU…` |
| 3 | [**Slidev**](https://github.com/slidevjs/slidev) | 极客互动演示文稿与步进代码讲解 | `Framework` | 必看核心 | ⭐ 50.0k<br><sub>2026-12-29</sub> | 基于 Vite 与 Vue 3 的开源开发者演示文稿框架，彻底革新传统 PPT 贴代码截图的低效模式，支持代码化版本管理、组件级交互演示与高质量线上课程直出。<br><sub>💡 集 Markdown 极速写作、Shiki Magic Move 代码平滑变形动画、Monaco 幻灯片内实时编码、手绘荧光笔批注、Mermaid/LaTeX 渲染、双屏演讲者视图与浏览器…</sub> | `npm init slidev@latest 创建演示工程，用 slides.md 编写课件，通过 npm run build 导出交互式…` |
| 4 | [**Anki**](https://github.com/ankitects/anki) | 间隔重复记忆卡片与嵌入式记忆介质 | `Tool` | 必看核心 | ⭐ 33.8k<br><sub>2026-12-24</sub> | 全球最权威的开源间隔重复（SRS）智能记忆卡片系统，通过科学调度复习间隔帮助学员克服遗忘曲线，是高单价备考课、语言课与硬核技术课打造“学完真记住”口碑闭环的核心抓手。<br><sub>💡 全球间隔重复记忆标杆软件；创作者可将每章核心概念、代码片段、公式与面试高频考点打包为专属 .apkg 卡组随课交付，支持图片遮挡、语音与内置 FSRS 算法，直接提升学员学后留存与口碑复购。</sub> | `桌面端免费下载制作卡组或用 Python（genanki）批量程序化生成 .apkg 记忆卡包，在私域社群/会员中心作为高附加值课程赠品交…` |
| 5 | [**marimo**](https://github.com/marimo-team/marimo) | 交互式计算笔记本与数据/AI课件 | `Tool` | 必看核心 | ⭐ 24.1k<br><sub>2026-12-29</sub> | 新一代反应式 Python 笔记本与交互式 Web 应用构建器，修改滑块或代码单元格时所有依赖自动联动重算，并原生支持 WASM 浏览器运行，是打造高溢价 AI 与数据科学课程的革命性工具。<br><sub>💡 基于有向无环图（DAG）彻底消除 Jupyter 隐藏状态痛点；以纯 .py 文件存储完美契合 Git 版本管理；内置丰富交互 UI 控件，支持一键导出纯浏览器 WASM 交互式 AI/数…</sub> | `pip install marimo 或 uvx marimo edit notebook.py 启动创作；使用 marimo expor…` |
| 6 | [**Sandpack**](https://github.com/codesandbox/sandpack) | 浏览器代码沙箱与互动教程引擎 | `Framework` | 必看核心 | ⭐ 6.28k<br><sub>2025-04-24</sub> | CodeSandbox 开源的浏览器内实时代码编辑与运行组件库，专为技术文档和交互式前端课程打造，开箱即用支持 React、Vue、Next.js、Vanilla JS 等模板。<br><sub>💡 React 官方文档同款实时编辑沙箱；支持零后端浏览器打包、多文件标签页、自定义主题与自托管 Bundler，极大提升前端与全栈付费课程的实战质感与防盗版壁垒。</sub> | `npm install @codesandbox/sandpack-react，直接在 React/Next.js/Docusaurus/…` |
| 7 | [**JupyterLite**](https://github.com/jupyterlite/jupyterlite) | 交互式计算笔记本与数据/AI课件 | `Platform` | 必看核心 | ⭐ 4.93k<br><sub>2026-12-28</sub> | 完全运行在浏览器内的零后端 JupyterLab 发行版，无需学员本地折腾 Anaconda/CUDA 环境，也无需讲师租用昂贵的 JupyterHub 云集群即可大规模交付交互式编程作业。<br><sub>💡 完整保留学员熟悉的 JupyterLab 界面与 .ipynb 生态，基于 Pyodide/Xeus 在浏览器 WebAssembly 本地执行 Python 代码，可直接部署到 GitH…</sub> | `pip install jupyterlite-core jupyterlite-pyodide-kernel，将课程 .ipynb 放入…` |
| 8 | [**StackBlitz WebContainers**](https://github.com/stackblitz/webcontainer-core) | 浏览器代码沙箱与互动教程引擎 | `Framework` | 必看核心 | ⭐ 4.67k<br><sub>2025-04-22</sub> | 基于 WebAssembly 的浏览器内轻量级运行时操作系统，可在学员本地浏览器安全运行完整 Node.js 环境与全栈开发工具链，彻底摆脱高昂的云端容器维护成本。<br><sub>💡 毫秒级冷启动浏览器内 Node.js 操作系统；支持真实 npm/pnpm 安装依赖、启动 Vite/Express/Next.js 后端服务及交互终端，实现零服务器算力消耗的全栈实训课交…</sub> | `npm install @webcontainer/api，在配置 COOP/COEP 响应头的网页中调用 WebContainer.bo…` |
| 9 | [**Reveal.js**](https://github.com/hakimel/reveal.js) | 极客互动演示文稿与步进代码讲解 | `Framework` | 强烈推荐 | ⭐ 72.8k<br><sub>2026-09-30</sub> | 最经典且高度可扩展的开源 Web 演示文稿框架，凭借纯前端标准化架构与完善的插件体系，广泛应用于大学 MOOC、企业内训及独立开发者的网页互动课件系统。<br><sub>💡 十余年检验的开源 HTML 演示引擎，独创二维矩阵（主线横向+扩展纵向）课件结构、Auto-Animate 元素自动补间动画、演讲者备注计时器与庞大生态插件，适合深度定制嵌入式课件门户。</sub> | `npm install reveal.js 或克隆仓库编写 HTML/Markdown 幻灯片，也可配合 Quarto/Pandoc 自动…` |
| 10 | [**Manim Community**](https://github.com/ManimCommunity/manim) | 教学白板、数学可视化与程序化教学动画 | `Framework` | 强烈推荐 | ⭐ 45.1k<br><sub>2026-12-28</sub> | 社区维护的开源 Python 程序化数学与科学可视化动画引擎，是 AI 底层原理课、算法课与理工科知识博主打磨“一眼看懂”高质量动态图解的核心生产力工具。<br><sub>💡 3Blue1Brown 同源数学可视化引擎；通过 Python 代码精确编排向量变换、微积分曲面、神经网络前向/反向传播与算法状态演进动画，结合 LaTeX 渲染出电影级硬核教学片段，直接…</sub> | `pip install manim（或使用官方 Docker 镜像免配 LaTeX/FFmpeg 环境），编写 Scene 子类后运行 m…` |
| 11 | [**Code Hike**](https://github.com/code-hike/codehike) | 极客互动演示文稿与步进代码讲解 | `Tool` | 强烈推荐 | ⭐ 5.41k<br><sub>2026-03-17</sub> | 面向 React 与 MDX 生态的开源交互式代码展示与叙事工具包，将枯燥的大段静态代码文档重构为电影分镜般丝滑的步进拆解体验，极大增强高价文字/互动专栏的稀缺感。<br><sub>💡 专为技术专栏与付费课程打造的 MDX 代码叙事神器；支持随页面滚动自动触发的 Scrollytelling 步进代码演进、行内标注气泡、聚焦聚光灯与平滑代码过渡，显著提升长文代码课阅读完读…</sub> | `npm install codehike，在 Next.js/Astro/Fumadocs 等 MDX 文档站点配置 remark/rec…` |
| 12 | [**LiveCodes**](https://github.com/live-codes/livecodes) | 浏览器代码沙箱与互动教程引擎 | `Tool` | 强烈推荐 | ⭐ 1.54k<br><sub>2026-11-29</sub> | 功能极其全面的开源纯客户端多语言代码游乐场与嵌入式沙箱 SDK，适合跨语言编程训练营、SQL 数据分析课与全栈教程的低成本嵌入式交付。<br><sub>💡 纯前端客户端运行、零服务器依赖，原生支持 90+ 编程语言与框架（含 TypeScript、Python、SQL、Go/WASM、React、Tailwind 等），提供轻量嵌入式 SDK…</sub> | `npm install livecodes 或通过 CDN 引入 SDK，调用 createPlayground('#container'…` |
| 13 | [**TutorialKit**](https://github.com/stackblitz/tutorialkit) | 浏览器代码沙箱与互动教程引擎 | `Framework` | 强烈推荐 | ⭐ 730<br><sub>2025-12-04</sub> | StackBlitz 开源的交互式技术教程建站框架，让课程创作者无需从零搭建在线编程平台，仅通过 Markdown 和代码模板即可发布对标官方互动文档的高溢价实战课程站。<br><sub>💡 基于 Astro 与 WebContainers 的开箱即用互动编程课建站引擎；用 Markdown 定义章节、代码骨架与正确答案对比，自带左侧目录、实时编辑、终端与预览分屏。</sub> | `执行 npm create tutorial@latest 脚手架初始化课程项目，按章节目录编写 Markdown 讲解与 starter…` |
| 14 | [**Lumi Education (Lumi Desktop)**](https://github.com/Lumieducation/Lumi) | 开源交互式课件与测验框架 | `Tool` | 强烈推荐 | ⭐ 210<br><sub>2026-12-18</sub> | 开源跨平台 H5P 交互课件桌面创作与导出工具，搭配其开源 H5P-Nodejs-library 生态，让个人知识博主零服务器门槛即可制作并交付专业级互动视频与测验课件。<br><sub>💡 彻底解决 H5P 必须依赖重型 LMS 才能制作的痛点；提供跨平台桌面端可视化编辑器，支持一键将 H5P 互动课件打包导出为独立单文件 HTML 或 SCORM 包，极适合私域网校与独立创…</sub> | `从 GitHub Releases 下载 Windows/macOS/Linux 桌面端安装包，离线创建或导入 .h5p 课件后点击 Ex…` |
| 15 | [**Motion Canvas**](https://github.com/motion-canvas/motion-canvas) | 教学白板、数学可视化与程序化教学动画 | `Framework` | 前沿追踪 | ⭐ 21.8k<br><sub>2026-07-02</sub> | 现代 TypeScript 程序化动态图形与技术解说视频制作框架，让熟悉 Web 技术栈的课程创作者能够像写代码一样批量生产高精度、可复用的技术原理动效。<br><sub>💡 采用 TypeScript 生成器语法精准控制时间轴与动画并发，配备可视化实时预览编辑器与音频波形对齐面板；相比 Manim 更贴合前端/全栈工程师工作流，擅长代码高亮演进与系统架构动态图…</sub> | `执行 npm init @motion-canvas@latest 创建动画工程，运行 npm start 打开浏览器时间轴编辑器实时调试…` |
| 16 | [**Orbit**](https://github.com/andymatuschak/orbit) | 间隔重复记忆卡片与嵌入式记忆介质 | `Platform` | 前沿追踪 | ⭐ 1.85k<br><sub>2026-10-20</sub> | 认知工具研究者 Andy Matuschak 开源的嵌入式间隔重复记忆平台，将传统割裂的“看课”与“背卡”合二为一，代表高阶交互式数字教科书与深度付费专栏的前沿交付形态。<br><sub>💡 开创“记忆介质（Mnemonic Medium）”教学范式（如著名交互教材 Quantum Country），允许在长文数字课程段落间直接穿插微型记忆提示卡片，学员阅读时即可一键收藏并在后…</sub> | `在网页教材或个人知识站引入 Orbit Web Components 脚本，通过 <orbit-reviewarea> 与 <orbit-…` |
| 17 | [**FSRS (ts-fsrs)**](https://github.com/open-spaced-repetition/ts-fsrs) | 间隔重复记忆卡片与嵌入式记忆介质 | `Framework` | 前沿追踪 | ⭐ 936<br><sub>2026-12-28</sub> | 开源社区主导的新一代科学记忆调度算法 Free Spaced Repetition Scheduler 的标准 TypeScript SDK，让独立知识产品平台无需强迫学员跳转第三方 App 即可内建顶级智能复习系统。<br><sub>💡 新一代基于记忆三组件模型（稳定性/难度/可提取性）的开源间隔重复调度算法 TypeScript 实现，相比传统 SM-2 算法降低 20%-30% 无效复习量，可直接嵌入自有 Web 课程…</sub> | `npm install ts-fsrs，在课程平台前端或 Node.js 后端调用 fsrs().repeat(card, now) 即可…` |
| 18 | [**Quarto Live**](https://github.com/r-wasm/quarto-live) | 交互式计算笔记本与数据/AI课件 | `Tool` | 前沿追踪 | ⭐ 272<br><sub>2026-06-08</sub> | Posit WebAssembly 团队打造的 Quarto 交互式出版扩展，将学术与商业数据科学教材一键升级为免安装、自带随堂练习与自动评分反馈的动态数字教科书。<br><sub>💡 让 Quarto 电子书与 Reveal.js 幻灯片原生嵌入基于 Pyodide（Python）与 webR（R）的实时代码编辑器，支持分步提示、标准答案展示与前端自动化代码判题校验。</sub> | `安装 Quarto CLI 后在课程项目目录运行 quarto add r-wasm/quarto-live，在 .qmd 文件设置 fo…` |
| 19 | [**Mafs**](https://github.com/stevenpetryk/mafs) | 教学白板、数学可视化与程序化教学动画 | `Framework` | 进阶扩展 | ⭐ 3.47k<br><sub>2026-11-05</sub> | 专为交互式数学、机器学习与图形学教学打造的 React 组件库，帮助创作者在网页课件中快速构建丝滑、高精度的可操控数学可视化实验。<br><sub>💡 声明式 React 交互数学组件库，支持自由拖拽坐标控制点实时联动向量、矩阵变换、贝塞尔曲线与函数图像，将静态公式讲解升级为学员可亲手把玩的“可探索解释（Explorable Explan…</sub> | `npm install mafs，在 React/Next.js 课程页面引入 <Mafs>、<Coordinates.Cartesian…` |
| 20 | [**Codapi**](https://github.com/nalgeon/codapi) | 浏览器代码沙箱与互动教程引擎 | `Tool` | 进阶扩展 | ⭐ 2.15k<br><sub>2026-08-22</sub> | 轻量级嵌入式代码执行器与文档交互增强引擎，专注于将传统博客、电子书与 API 教程中的静态代码示例一键升级为可动手验证的交互式代码片段。<br><sub>💡 极轻量无侵入式改造静态技术文章，只需加一行 HTML 标签即可让 <pre><code> 代码块变成可编辑、可运行的交互沙箱，兼容 WASI 浏览器本地沙箱与自托管 Docker 容器。</sub> | `在课程网页引入 codapi-js 脚本与样式，在代码块后添加 <codapi-snippet sandbox="python" edit…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] WebGPU 与浏览器端本地小模型结合 WASM 代码沙箱，实现零 API 成本的实时 AI 纠错与交互式编程助教
- [ ] LLM 自动编排 Manim Community 与 Motion Canvas 动画脚本，将 3Blue1Brown 级硬核原理动画制作周期从数天压缩至分钟级
- [ ] 基于 FSRS 算法的自适应学习引擎与课程平台深度融合，按学员遗忘曲线自动推送复习卡片与变式实操题
- [ ] 以 marimo WASM、JupyterLite 和 Quarto Live 为代表的“零后端静态托管实训教材”成为数据科学与 AI 课程标准交付形态
- [ ] tldraw 与 Excalidraw 结合 AI 画布（Make Real / Canvas Agents），演进为支持实时手绘生成可运行原型的互动教学白板
- [ ] 以 Andy Matuschak 的 Orbit 为代表的“嵌入式记忆介质（Mnemonic Medium）”普及，打破独立卡片软件与数字教材的割裂
- [ ] “录播视频免费引流 + 鉴权交互沙箱与闯关评测收费”的反盗版高溢价知识产品架构逐步取代纯视频网课

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
