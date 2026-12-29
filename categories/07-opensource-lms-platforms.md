# 07. 自托管开源网校与 LMS 学习管理系统

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-education-course-creation/#cat=opensource-lms-platforms) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦可私有化部署的自托管开源网校、AI 原生学习管理系统（LMS）、付费会员专栏引擎与 Next.js 商业课程站脚手架，帮助知识创作者、训练营与企业实现 100% 数据主权、零平台抽成与高体验私域交付。

**本专题统计**：收录 **17** 条精选资源 ｜ GitHub 累计 **96,603** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 为什么知识变现需要自托管开源网校？

在 AI 知识付费与私域教育进入深水区的当下，依赖 Teachable、Kajabi 或国内第三方 SaaS 平台的创作者普遍面临**高额抽成、学员数据孤岛、品牌白标受限与平台封控风险**。通过私有化部署开源网校与 LMS（Learning Management System），个人讲师、训练营团队与企业大学能够实现 **100% 数据主权、零交易抽成、深度品牌定制**，并将视频课程、AI 助教、社区问答与邮件滴灌统一沉淀在自有域名之下。

### 四大技术象限与选型策略

1. **轻量现代与 AI 原生 LMS**：以 `Frappe LMS`、`ClassroomIO`、`LearnHouse`、`CourseLit` 与 `Mentingo` 为代表。它们采用现代前后端架构与 Docker 容器化部署，兼具极简 UI、训练营分期（Cohort/Batch）及原生 LLM 辅助建课与陪练能力，是 2026 年独立创作者与 SaaS 客户教育的首选。
2. **高校与超大规模企业级 LMS**：`Moodle`、`Open edX`（配合官方 `Tutor` 编排）、`Canvas LMS`、`Chamilo` 与 `Sakai` 历经十余年验证，在 SCORM/xAPI/LTI 标准兼容、复杂题库评阅、多租户隔离与高并发直播/点播支撑上无可替代。
3. **内容会员与生态插件派**：若核心形态为“专栏文章 + 付费通讯 + 轻视频”，`Ghost` 原生内置 Stripe 会员分层与 Newsletter 引擎，交付成本最低；若已有成熟 WordPress 内容站，`Tutor LMS` 与 `LifterLMS` 可直接挂载 WooCommerce 实现零迁移变现。
4. **中文网校与 Next.js 二开脚手架**：国内支付与私域生态优先选择 `MeEdu`、`PlayEdu` 或 `EduSoho`；具备全栈研发能力的团队则可基于 `Cubite`、`AntonioErdeljac/next13-lms-platform` 或 `WebDevSimplified/course-platform`，用 Next.js + Stripe + Mux/Cloudflare Stream 快速打造差异化高端知识产品。

### 生产级自托管架构原则

选型落地时应坚持**“LMS 业务逻辑与重媒体/支付基础设施解耦”**：将视频转码与防盗链交给 Mux、Cloudflare Stream 或国内云点播，交互测验通过 `Lumi`（H5P）标准化封装，配合 Caddy/Nginx 反向代理与自动化数据库备份，以最小运维成本跑通“引流—成交—交付—复购”完整私域闭环。

## ⚡ 实操落地路线

1. 步骤 1 · 场景定型与选型：按交付形态在内容会员派（Ghost）、AI 原生现代 LMS（Frappe LMS/ClassroomIO/LearnHouse）、中文网校（MeEdu/PlayEdu）、标准巨型 LMS（Moodle/Open edX + Tutor/Canvas）与 Next.js 定制模板间选定基座
2. 步骤 2 · 基础设施解耦准备：采购独立域名与云服务器（VPS/K8s），将视频存储与加密分发解耦至 Mux、Cloudflare Stream 或阿里云/腾讯云点播，并申请 Stripe 或国内微信/支付宝商户支付接口
3. 步骤 3 · 容器化部署与安全加固：通过官方 Docker Compose（如 Frappe Docker、Tutor CLI、Ghost Docker）完成一键部署，配置 Caddy/Nginx 自动 HTTPS、对象存储挂载、SMTP 事务邮件与定时数据库异地备份
4. 步骤 4 · 课程资产化与互动封装：搭建清晰的“课程—章节—课时”结构，结合 Lumi (H5P) 制作交互测验/打卡任务，并为技术类或实战类课程接入 AI 助教与自动化结业证书触发器
5. 步骤 5 · 支付闭环与私域运营联调：完整压测从落地页下单、Webhook 自动授权开通、防盗链视频播放到完课率追踪的全链路，并通过 Webhook/API 将学员行为同步至 CRM 或邮件自动化系统实现复购转化

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["明确知识产品交付形态与受众规模"] --> B{"核心场景与技术团队评估"}
    B -->|"付费专栏 / Newsletter / 轻会员"| C["内容会员引擎: Ghost / WordPress + Tutor LMS"]
    B -->|"训练营 / 客户教育 / AI 助教"| D["现代 AI 原生 LMS: Frappe LMS / ClassroomIO / LearnHouse"]
    B -->|"中文独立网校 / 企业私域内训"| E["中文生态方案: MeEdu / PlayEdu / EduSoho"]
    B -->|"高校联盟 / 万人 MOOC / 强合规"| F["标准重型 LMS: Moodle / Open edX + Tutor / Canvas"]
    B -->|"高溢价定制站 / 全栈研发团队"| G["Next.js 付费脚手架: Cubite / next13-lms-platform / Drizzle 模板"]
    C --> H["基础设施解耦层: Stripe 或微信支付宝 + Mux/云点播 + Lumi H5P 互动课件"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Docker / K8s 容器化部署、HTTPS 域名与私域数据沉淀"]
```

## 📚 精选索引表（共 17 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Ghost (开源付费会员专栏引擎)**](https://github.com/TryGhost/Ghost) | 付费会员专栏与内容变现引擎 | `Platform` | 必看核心 | ⭐ 56.1k<br><sub>2026-12-29</sub> | 全球领先的开源无头（Headless）Node.js 内容出版、付费会员与 Newsletter 变现平台，极适合创作者以极简运维跑通订阅制私域专栏。<br><sub>💡 MIT 协议且零交易抽成；原生内置 Stripe 多档付费会员订阅、内容付费墙、Newsletter 邮件群发与精准受众分层，结合轻量主题或嵌入视频即可极速搭建“专栏 + 会员制”知识私域站</sub> | `推荐使用官方 Docker 部署仓库 TryGhost/ghost-docker（Ghost + MySQL + Caddy）或 ghos…` |
| 2 | [**Open edX Platform**](https://github.com/openedx/openedx-platform) | 经典企业级与高校级开源 LMS 巨头 | `GitHub Repo` | 必看核心 | ⭐ 8.27k<br><sub>2026-12-29</sub> | 基于 Python/Django 与 React 构建的超大规模开源在线课程引擎，专为高校联盟、大型企业大学与高并发公开课平台设计。<br><sub>💡 支撑 edX 等超大规模 MOOC 平台的核心开源引擎；内置 Studio 专业课程编排后台与 LMS 学员端，支持 XBlock 可插拔组件、百万级并发与多租户学院架构</sub> | `生产环境强烈建议不要手工编译源码，而是通过官方容器发行版 overhangio/tutor（tutor local launch）一键完成…` |
| 3 | [**Moodle**](https://github.com/moodle/moodle) | 经典企业级与高校级开源 LMS 巨头 | `GitHub Repo` | 必看核心 | ⭐ 7.75k<br><sub>2026-12-15</sub> | 历经二十余年演进的全球标准开源 LMS，广泛服务于高校、职业教育机构与大型企业培训中心，扩展生态极为庞大。<br><sub>💡 全球装机量第一的开源学习平台；拥有数千款官方与社区插件，全面兼容 SCORM/xAPI/LTI 标准，题库、防作弊考试与细粒度角色权限体系无出其右</sub> | `基于 PHP 8.1-8.3 + MariaDB/PostgreSQL + Redis 运行；本地开发可用 moodlehq/moodle…` |
| 4 | [**ClassroomIO**](https://github.com/classroomio/classroomio) | 现代开源创作者网校与 AI 原生 LMS | `GitHub Repo` | 必看核心 | ⭐ 1.76k<br><sub>2026-12-29</sub> | 面向独立讲师、训练营与 SaaS 客户教育的 AI 原生开源 LMS，定位为 Teachable、Thinkific 与 Moodle 的现代化自托管替代方案。<br><sub>💡 AI 原生开源客户教育与训练营平台；支持接入 Claude/GPT-4o/Gemini 辅助建课与课内 AI 助教、Cohort 同期班管理、多租户工作空间、证书颁发及 REST API/…</sub> | `通过仓库内置多容器 Docker Compose（PostgreSQL + Redis + SeaweedFS + App/API）一键自…` |
| 5 | [**Tutor (Open edX 官方 Docker 发行版)**](https://github.com/overhangio/tutor) | 经典企业级与高校级开源 LMS 巨头 | `Tool` | 必看核心 | ⭐ 1.14k<br><sub>2026-12-28</sub> | 专为 Open edX 打造的官方容器化部署、定制、升级与扩缩容工具链，将原本极其复杂的 MOOC 平台运维大幅简化。<br><sub>💡 Open edX 官方标准 Docker 发行版与运维编排工具；自动化管理 MySQL、MongoDB、Redis、Meilisearch 与 Caddy SSL，内置丰富插件系统并原生支…</sub> | `pip install "tutor[full]" && tutor local launch（按交互提示输入域名后即可自动拉起带 HTT…` |
| 6 | [**Canvas LMS**](https://github.com/instructure/canvas-lms) | 经典企业级与高校级开源 LMS 巨头 | `GitHub Repo` | 强烈推荐 | ⭐ 6.96k<br><sub>2026-11-10</sub> | Instructure 开源的旗舰级学术与机构学习管理系统，以流畅的师生交互体验、强大的作业评分体系与高可扩展性著称。<br><sub>💡 欧美高校占有率领先的现代企业级开源 LMS；拥有广受好评的 SpeedGrader 高效作业批改流水线、评分量规（Rubrics）、完善的 REST/GraphQL API 与庞大 LTI…</sub> | `基于 Ruby on Rails + React + PostgreSQL + Redis；可参考仓库内 doc/docker/ 目录或官…` |
| 7 | [**MeEdu 开源在线教育点播系统**](https://github.com/Qsnh/meedu) | 中文生态开源网校与企业内训系统 | `GitHub Repo` | 强烈推荐 | ⭐ 3.87k<br><sub>2026-09-14</sub> | 面向中文个人讲师与中小教育机构的开源网校与知识付费系统，本土化交付体验、支付生态与中文文档完善。<br><sub>💡 中文知识付费独立网校标杆开源项目；采用 PHP Laravel + Vue 前后端分离，原生适配 PC 与 H5，内置视频点播、电子书、VIP 会员、网校装修及国内主流支付对接</sub> | `支持官方 Docker Compose 镜像部署或常规 LNMP + Composer 环境安装，前后端分离配置域名即可对外售课` |
| 8 | [**PlayEdu 开源企业内训系统**](https://github.com/PlayEdu/PlayEdu) | 中文生态开源网校与企业内训系统 | `GitHub Repo` | 强烈推荐 | ⭐ 3.34k<br><sub>2026-10-12</sub> | 由 MeEdu 团队衍生的纯开源企业内部培训与在线学习平台，无营销冗余、专注高安全性的私有化员工赋能与视频交付。<br><sub>💡 100% 开源企业级内训 LMS；基于 Java Spring Boot 3 + React 18 + MySQL 打造，UI 清爽现代，支持部门架构、视频私有化存储、强制防拖拽学习进度统…</sub> | `直接通过官方 Docker / Docker Compose 镜像启动（包含 Java 后端、React 管理与学员前端及 MySQL/M…` |
| 9 | [**Chamilo LMS**](https://github.com/chamilo/chamilo-lms) | 经典企业级与高校级开源 LMS 巨头 | `GitHub Repo` | 强烈推荐 | ⭐ 1.06k<br><sub>2026-12-29</sub> | 欧洲广泛应用的轻量级开源 PHP 学习管理系统，主打低硬件开销、高易用性与完整 E-Learning 教学标准兼容。<br><sub>💡 相比 Moodle 更轻量直观，非技术教务团队上手极快；原生支持 SCORM 课件导入、学习路径追踪、社交化学习与无障碍标准，官方提供多数据库 Docker 镜像生态</sub> | `使用官方 Docker 生态（chamilo/docker-chamilo）快速拉起容器，支持 MariaDB/MySQL 及 Postg…` |
| 10 | [**WebDevSimplified Course Platform**](https://github.com/WebDevSimplified/course-platform) | Next.js 开源付费课程站模板与二开脚手架 | `Template` | 强烈推荐 | ⭐ 180<br><sub>2025-01-16</sub> | 结构极其清爽的现代 Next.js 商业付费课程平台开源源码，适合希望采用 Drizzle ORM 与 shadcn/ui 构建高性能定制网校的工程团队。<br><sub>💡 采用现代 Next.js + Drizzle ORM + PostgreSQL + shadcn/ui + Stripe + Arcjet 安全防护栈；包含课程/商品多对多组合售卖、章节拖…</sub> | `克隆仓库配置 PostgreSQL、Stripe 与 Arcjet 环境变量后执行 Drizzle 数据库推送，支持 Docker 或 V…` |
| 11 | [**Tutor LMS (WordPress 开源插件)**](https://github.com/themeum/tutor) | 付费会员专栏与内容变现引擎 | `Framework` | 强烈推荐 | ⭐ 132<br><sub>2026-12-28</sub> | 面向 WordPress 独立站的完整开源 LMS 插件，让拥有内容营销与 SEO 流量基础的知识博主无缝扩展在线课程变现业务。<br><sub>💡 WordPress 生态极受欢迎的开源 LMS 核心插件；内置可视化拖拽课程构建器、测验引擎与学员面板，原生打通 WooCommerce/Stripe 支付与多讲师佣金分润体系</sub> | `直接在 WordPress 插件后台搜索安装 Tutor LMS，或从 GitHub 克隆构建后放入 wp-content/plugins…` |
| 12 | [**LearnHouse**](https://github.com/learnhouse/learnhouse) | 现代开源创作者网校与 AI 原生 LMS | `GitHub Repo` | 前沿追踪 | ⭐ 2.57k<br><sub>2026-12-27</sub> | 新一代高颜值开源学习管理与在线教育平台，融合协作白板、社区互动与 AI 教学工具，适合技术社区、创作者与企业培训。<br><sub>💡 采用 Next.js + FastAPI + Hocuspocus 现代 Monorepo 架构；内置块级编辑器、AI 辅助建课、实时协作白板（LearnHouse Boards）、代码自…</sub> | `克隆仓库后使用官方 Docker Compose 配置（依赖 PostgreSQL 与 Redis）快速启动前后端服务` |
| 13 | [**Mentingo**](https://github.com/Selleo/mentingo) | 现代开源创作者网校与 AI 原生 LMS | `GitHub Repo` | 前沿追踪 | ⭐ 124<br><sub>2026-12-28</sub> | MIT 协议开源的 AI 原生企业内训与合规学习平台，将大语言模型角色扮演与自动评测直接融入 LMS 课程交付流程。<br><sub>💡 MIT 宽松协议商用友好；原生内置 AI 导师与沉浸式 AI 角色扮演（Role-Play）实操演练、自动评分反馈、多租户隔离与企业白标定制</sub> | `基于 Node.js + TypeScript + PostgreSQL 构建，支持 Docker 容器化私有部署并配置大语言模型 API…` |
| 14 | [**EduSoho 开源网络课堂**](https://github.com/edusoho/edusoho) | 中文生态开源网校与企业内训系统 | `GitHub Repo` | 进阶扩展 | ⭐ 1.87k<br><sub>2026-12-27</sub> | 深耕中文职业教育与垂直机构多年的全功能开源网校系统，适合需要完整教务、班级督学与招生营销闭环的团队。<br><sub>💡 国内历史悠久且教务逻辑完备的开源网校系统；覆盖课程点播、班级管理、作业题库、招生营销与多终端适配，兼顾教培机构商业变现与企事业单位内训需求</sub> | `基于 PHP/Symfony 架构与 MySQL 运行，支持 Linux LNMP 环境安装包或 Docker 容器化私有部署` |
| 15 | [**Sakai CLE**](https://github.com/sakaiproject/sakai) | 经典企业级与高校级开源 LMS 巨头 | `GitHub Repo` | 进阶扩展 | ⭐ 1.25k<br><sub>2026-12-26</sub> | 由 Apereo 基金会维护的企业级 Java 开源教学与协作环境，适合对学术流程严谨度与深度定制有高要求的高校及科研教育机构。<br><sub>💡 高校社区深度共治的开源协作学习环境；强于高阶学术评估、同行互评、研究型项目协作与校园教务（SIS）深度集成，采用对机构二次开发友好的 ECL-2.0 协议</sub> | `Java + Tomcat + MySQL/MariaDB 架构，支持通过 Maven 编译或社区 Docker 镜像部署到企业/校园私有…` |
| 16 | [**LifterLMS (WordPress 开源插件)**](https://github.com/gocodebox/lifterlms) | 付费会员专栏与内容变现引擎 | `Framework` | 进阶扩展 | ⭐ 212<br><sub>2026-12-18</sub> | 强调私域会员体系与教学互动激励的开源 WordPress LMS 引擎，适合教练咨询、系列训练营与复合型知识产品交付。<br><sub>💡 专为高客单价教练营与会员分级交付设计；支持按节奏滴灌解锁课程（Drip Content）、徽章与证书激励、私有化会员权限控制及灵活的商业支付扩展</sub> | `在自托管 WordPress 环境中通过插件市场或 GitHub 源码安装激活核心包，按需搭配支付网关与自动化营销扩展` |
| 17 | [**Awesome LMS (开源学习系统清单与架构蓝图)**](https://github.com/mhaidarhanif/awesome-lms) | 交互式课件制作与生态索引 | `Awesome List` | 进阶扩展 | ⭐ 3<br><sub>2017-01-09</sub> | 面向开发者与教育科技架构师的开源 LMS 精选索引与功能规范参考库，涵盖主流教学平台生态对比与模块化设计思路。<br><sub>💡 系统汇总主流开源与商业 LMS 对比矩阵，并沉淀了“Super LMS”模块化架构蓝图（含大纲 JSON 共享结构、多角色账号与教学组件拆解），适合选型前做全景架构评审</sub> | `直接在线阅读 GitHub 仓库文档与清单，作为自研或选型开源网校系统的功能核对基准（Checklist）` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI 原生 LMS 深度演进：内置基于课程知识库的 RAG 助教、AI 角色扮演实战演练（如 Mentingo）及自动批改主观作业成为标配
- [ ] MCP 与 Agent 化教学工作流：类似 ClassroomIO 已引入 MCP 协议，未来课程搭建、学员学情诊断与助教排期将由 AI Agent 自动协同完成
- [ ] Headless LMS 与组件化课程站点：Next.js + Stripe + Mux/Cloudflare Stream 的组合正加速替代传统单体 PHP/Rails 架构，满足高溢价品牌定制需求
- [ ] 互动式可执行内容交付：浏览器端 WASM 代码沙箱（如 Pyodide）与 H5P 交互课件将大幅替代纯录播视频，成为提升完课率的核心壁垒
- [ ] 容器化一键编排普及：以 Open edX Tutor 和 Frappe Docker 为代表的声明式部署生态，正在将企业级网校的运维门槛从专职团队降至单人可用
- [ ] 联邦身份与私域多端联通：SSO 单点登录、Passkey 无密码认证及 LMS 与 CRM/社群/邮件营销系统的 Webhook 双向联动将持续深化

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
