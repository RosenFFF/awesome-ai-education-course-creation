# 10. 课程发售漏斗、公开课转化、定价梯度与分销裂变

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-education-course-creation/#cat=launch-funnels-pricing) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 AI 知识付费与技术课程的高转化发售体系，涵盖 Product Launch Formula 发售心法、开源诱饵与互动测验留资、公开课/Lightning Lessons 转化、事件驱动邮件自动化培育、阶梯早鸟与全球购买力平价（PPP）结账，以及学员分销返佣与口碑裂变全栈工具。

**本专题统计**：收录 **13** 条精选资源 ｜ GitHub 累计 **96,644** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

在 AI 知识付费与技术训练营领域，单纯依赖“录完课再挂网卖”的货架模式转化率往往低于 1%，规模化与高客单变现必须依靠系统化的**发售漏斗（Launch Funnel）**与**复利增长飞轮**。

### 一、从流量捕获到高转化发售的四段式闭环
成熟的知识产品变现体系以 Jeff Walker 的 **Product Launch Formula (PLF)** 与 Alex Hormozi 的价值方程为底层心法，在工程落地中拆解为四个递进环节：
1. **开源诱饵与交互留资（Lead Magnet）**：用开源知识库、代码模板或基于 Typebot、Formbricks、Tally 构建的互动诊断测验替代静态留资框，采集“零方数据”完成受众分层，并借助 RightMessage 动态适配销售页话术与见证。
2. **公开课与种子发射（Webinar / Lightning Lesson）**：通过 Luma 承接低阻力报名与自动日历提醒，采用 Maven 30 分钟高密度闪电公开课或 Demio 自动化研讨会建立深度信任；高客单私教营则直接导流至 Cal.com 预约 1v1 诊断咨询。
3. **事件驱动邮件培育（Email Nurture）**：围绕 Listmonk（超低成本自托管群发）、Resend + React Email（代码化模板）、Loops（行为事件触发）及 Kit（创作者可视化画布）编排 7~10 天预热序列，按“价值交付 → 案例佐证 → 异议拆解 → 截止紧迫感”精准推进成交。
4. **阶梯定价与学员裂变（Pricing & Affiliates）**：通过早鸟阶梯价、ParityDeals 购买力平价（PPP）全球差异化定价与 Deadline Funnel 真实跨设备倒计时捍卫稀缺性；结账后用 Dub Partners、Rewardful 或 beehiiv 将完课学员转化为自带口碑的返佣节点，并由 n8n 串联全链路 Webhook。

### 二、2026 生态变局与架构选型提示
随着 Stripe 收购整合推进，**Lemon Squeezy 已于 2026 年 11 月关闭新注册并将于 2027 年 3 月停服**，创作者与技术团队正加速向开源 MoR 基础设施 **Polar**、已开源的 **Gumroad** 及 Stripe 原生体系迁移。建议优先采用“开源核心资产自控（Listmonk / Typebot / Polar / Dub / n8n）+ 高杠杆商业节点（Luma / ParityDeals / Deadline Funnel）”混合架构，兼顾数据主权、全球税务合规与极限转化率。

## ⚡ 实操落地路线

1. 1. 打造高价值 Lead Magnet 与零方数据分层：以开源知识库、模板仓库或 Typebot/Tally 互动水平测评作为免费诱饵，在收集邮箱的同时打上受众基础、痛点与预算标签。
2. 2. 种子发射与 30 分钟公开课冷启动验证：借力 PLF 种子发射思路，先用 Luma 发起免费公开课或 Maven Lightning Lesson，结合课前调研打磨课程大纲并在直播尾声验证首批付费意愿。
3. 3. 搭建 7~10 天事件驱动邮件培育序列：使用 Listmonk/Resend/Loops/Kit 按“免费方法论拆解 → 学员蜕变案例 → 高频异议解答 → 早鸟截止倒计时”四阶段自动触达，对高意向点击者精准加推或导流至 Cal.com。
4. 4. 配置阶梯早鸟定价、PPP 与真实稀缺闭环：在 Polar/Gumroad 设置种子价→早鸟价→正式价三档阶梯与增值档位，接入 ParityDeals 覆盖全球差异化购买力，并用 Deadline Funnel 为常青漏斗执行不可伪造的个人倒计时。
5. 5. 激活完课学员分销与 n8n 全链路自动化：在学员完成核心项目或给出好评的峰值时刻，通过 n8n 自动触发 Dub Partners/Rewardful 专属分销短链与 beehiiv 裂变奖励邀请，形成“低 CAC 口碑获客 → 持续发售”增长飞轮。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["Lead Magnet 与互动留资 (Typebot / Tally / Formbricks)"] --> B["公开课与种子发射 (Luma / Maven / Demio)"]
    B --> C["邮件自动化培育 (Listmonk / Resend / Loops / Kit)"]
    C --> D["阶梯早鸟与PPP结账 (Polar / Gumroad / ParityDeals / Deadline Funnel)"]
    C --> E["高客单诊断预约 (Cal.com)"]
    E --> D
    D --> F["学员分销返佣与口碑裂变 (Dub Partners / Rewardful / beehiiv)"]
    F -->|口碑推荐回流| A
    G["全链路自动化胶水层 (n8n)"] -.-> B
    G -.-> C
    G -.-> D
    G -.-> F
```

## 📚 精选索引表（共 13 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Dub (含 Dub Partners)**](https://github.com/dubinc/dub.link) | 学员分销返佣与裂变编排 | `GitHub Repo` | 必看核心 | ⭐ 25.4k<br><sub>2026-12-26</sub> | 现代开源链接归因与联盟伙伴（Affiliate）基础设施，实现从分享点击到课程成交的端到端分销返佣闭环。<br><sub>💡 集开源自定义品牌短链、全链路转化归因与 Dub Partners 联盟分销管理于一体，深度整合 Stripe 支付事件，为推荐学员提供独立分销数据看板、自动化阶梯佣金核算与批量打款能力。</sub> | `可自托管开源短链核心或直接启用 Dub Partners 云服务，为每位完课学员自动生成专属追踪短链，按 20%~35% 返佣激励其在社媒…` |
| 2 | [**Resend & React Email**](https://github.com/resend/react-email) | 邮件自动化培育与高客单转化 | `GitHub Repo` | 必看核心 | ⭐ 20.1k<br><sub>2026-12-23</sub> | 现代开发者生态最受欢迎的开源 React 邮件组件库与高送达率邮件 API，适合全代码驱动的课程发射漏斗。<br><sub>💡 开源 React Email 让开发者用 React + Tailwind 编写兼容全端邮箱的高颜值响应式发售邮件；搭配 Resend 云端 Audiences 分群与 Broadcast…</sub> | `通过 `npx create-email` 创建并本地预览响应式邮件模板，接入 Resend SDK 实现“领资料触发事务邮件 + 发售期…` |
| 3 | [**Acquisition.com Free Training ($100M Offers & Leads)**](https://www.acquisition.com) | 发售方法论与公开课转化 | `Guide` | 必看核心 | —<br><sub>免费公开 / 持续更新</sub> | Alex Hormozi 免费公开的高客单报价设计、价值阶梯构建与免费 Lead Magnet 引流实战指南，极适合规划课程定价梯度。<br><sub>💡 官方完全免费公开完整视频与实操手册，量化拆解价值方程（梦想结果×达成概率 / 时间延迟×付出努力）、大满贯报价（Grand Slam Offer）设计及四类核心获客漏斗。</sub> | `直接访问官网免费学习 $100M Offers 与 $100M Leads 课程模块，用来重构课程核心卖点、赠品矩阵、风险逆转退款承诺与三…` |
| 4 | [**Product Launch Formula (PLF)**](https://productlaunchformula.com) | 发售方法论与公开课转化 | `Framework` | 必看核心 | —<br><sub>经典持续迭代 (2026)</sub> | 全球知识付费与数字课程发射领域最具影响力的经典发售方法论，将一次性卖货重构为持续 7~10 天的高期待事件营销。<br><sub>💡 首创种子发射（Seed Launch，先收款验证再录课）、内部发射（Internal Launch）与联营发射（JV Launch）三大战法，系统化提炼“横向销售信（Sideways Sa…</sub> | `依据 PLF 四阶段节奏（预预热 → 3 集预热内容 PLC → 限时开窗售卖 → 关窗倒计时）拆解 7~14 天发售日历，并映射到公开课…` |
| 5 | [**Cal.com**](https://github.com/calcom/cal.diy) | 邮件自动化培育与高客单转化 | `GitHub Repo` | 强烈推荐 | ⭐ 51.2k<br><sub>2026-12-25</sub> | 开源日程预约与销售路由基础设施，是将高客单知识产品与私教陪跑服务推向成交的关键转化枢纽。<br><sub>💡 支持轮询分配（Round-Robin）给多名课程顾问、预约前资格预审问卷、支付定金防放鸽子（No-show）及自动化短信/邮件提醒，完美承接高客单训练营与企业内训咨询转化。</sub> | `可自托管或使用云端版，将专属预约页嵌入公开课尾声 CTA 与高意向邮件底部，筛选合格潜客直接进入 1v1 成交环节。` |
| 6 | [**beehiiv**](https://beehiiv.com) | 学员分销返佣与裂变编排 | `Platform` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | 内置病毒式推荐裂变引擎与付费互推网络的新一代 Newsletter 平台，是打造课程发售前置私域流量池的利器。<br><sub>💡 将内容发布、里程碑式病毒裂变（邀请 3/10/25 位好友自动解锁免费电子书、代码库或私密直播）与 Boosts 付费互推网络融为一体，实现低获客成本的种子读者自增长。</sub> | `将周刊作为课程的免费前哨阵地，配置多级推荐奖励诱饵激励读者裂变转发，并在新课预售期通过内嵌投票与定向群发直接向高粘性读者发射。` |
| 7 | [**Deadline Funnel**](https://deadlinefunnel.com) | 阶梯早鸟定价与稀缺结账 | `Tool` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | 常青课程发售（Evergreen Launch）真实倒计时与稀缺性强制执行引擎，彻底杜绝伪倒计时伤害品牌信任。<br><sub>💡 独创跨设备、跨浏览器的“截止时间指纹（Deadline Fingerprint）”技术，为每位进入漏斗的新订阅者锁定唯一 72 小时早鸟窗口，邮件动态倒计时与网页浮条实时同步，超时自动硬重…</sub> | `对接 Kit/Loops 邮件自动化序列，当新潜客完成 Lead Magnet 领取或观看录播公开课后自动触发专属早鸟倒计时，把直播发售复…` |
| 8 | [**Loops**](https://loops.so) | 邮件自动化培育与高客单转化 | `Platform` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | 事件驱动型现代邮件自动化平台，兼顾极高设计质感与精准行为触发逻辑，深受独立开发者与 AI 讲师欢迎。<br><sub>💡 专为现代 SaaS 与数字产品打造，将营销滴灌序列（Drip Campaigns）与事件触发交易邮件统一在极简界面中，原生支持 Framer/Carrd 表单与 Stripe 支付状态自动…</sub> | `通过 API 或 Webhook 上报 `lead_magnet_downloaded`、`webinar_attended`、`chec…` |
| 9 | [**Luma**](https://lu.ma) | 发售方法论与公开课转化 | `Platform` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | AI 创作者与技术社区最主流的公开课、工作坊及线下沙龙报名中枢，是现代发射漏斗顶部的低阻力留资入口。<br><sub>💡 极简高颜值的活动报名页设计、一键写入 Google/Apple 日历、自动化倒计时提醒邮件、支持审核制准入与付费早鸟票务，显著提升公开课实际到课率（Show-up Rate）。</sub> | `创建公开课或直播工作坊活动页并开启自定义报名提问字段，通过 Webhook 或 Zapier/n8n 将注册名单实时同步至邮件培育引擎。` |
| 10 | [**ParityDeals**](https://paritydeals.com) | 阶梯早鸟定价与稀缺结账 | `Tool` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | 全球购买力平价（PPP）动态定价与地域折扣风控引擎，帮助面向全球发售的课程最大化非欧美地区营收。<br><sub>💡 基于 IP 与反 VPN/代理风控自动识别访客所在国购买力水平，在课程落地页动态展示本地化友好横幅，并自动向 Stripe、Paddle 或 Gumroad 同步生成区域专属折扣码，最高可…</sub> | `连接支付网关 API 并设定一/二/三类国家折扣梯度，在销售页引入一行 JS/React 组件即可实现防羊毛党的自动化 PPP 定价。` |
| 11 | [**Rewardful**](https://www.rewardful.com) | 学员分销返佣与裂变编排 | `Platform` | 强烈推荐 | —<br><sub>活跃运营 (2026)</sub> | Stripe 生态最成熟的 SaaS 与数字课程分销返佣管理平台，开箱实现零人工对账的学员口碑分销体系。<br><sub>💡 原生绑定 Stripe 订阅与一次性支付 Webhook，精准处理循环分润、课程升级补差价与退款自动扣回（Clawback），内置防自买作弊规则与专属优惠码双归因（摆脱纯 Cookie 失…</sub> | `在课程站点嵌入两段追踪脚本并关联 Stripe 账号，设置首单与续费佣金比例，完课后通过自动邮件邀请高满意度学员一键加入推广计划。` |
| 12 | [**Demio**](https://demio.com) | 发售方法论与公开课转化 | `Platform` | 进阶扩展 | —<br><sub>活跃运营 (2026)</sub> | 专为营销转化打造的浏览器原生 Webinar 平台，支持直播首发与常青自动化公开课全流程转化追踪。<br><sub>💡 零客户端浏览器直入减少流失，原生支持直播与“常青自动化录播（Automated Webinar）”，内置定时弹出限时购买 CTA（Featured Actions）、互动投票、资料派发与观…</sub> | `配置自定义字段注册页与课前自动提醒，在公开课第 45 分钟价值交付峰值自动弹出限时早鸟结账按钮，并对未购观众触发 48 小时回放追单。` |
| 13 | [**RightMessage**](https://rightmessage.com) | Lead Magnet与互动留资 | `Tool` | 进阶扩展 | —<br><sub>活跃运营 (2026)</sub> | 专为课程创作者设计的零方数据测验漏斗与动态落地页个性化引擎，显著拉升精准流量转化率。<br><sub>💡 通过站点内嵌引导问答采集零方数据（身份角色、预算区间、学习阶段），实时改写销售页首屏标题、对应学员见证与推荐课程档位，并双向同步至邮件服务商实现千人千面培育。</sub> | `在课程官网接入 RightMessage 脚本并连接 Kit 等邮件平台，为“零基础转行者”与“进阶工程师”动态呈现不同主卖点与对应定价卡…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Lemon Squeezy 于 2026 年 11 月关闭新注册并将于 2027 年 3 月底停服后，Stripe Managed Payments 与开源 MoR（Polar、Gumroad）围绕创作者全球税务与分销生态的格局重构
- [ ] AI Agent 驱动的自动化 GTM 与发售漏斗 Skills（如基于 Claude Code / Cursor 编排着陆页文案、CRO 实验与邮件序列的开源技能库）走向实战化
- [ ] 事件驱动型开源客户触达平台（如 Dittofeed、Plunk）替代传统重型营销自动化系统（Mautic），实现“学习进度/代码仓库活跃度”触发个性化课程升单
- [ ] 30 分钟高频“闪电公开课（Lightning Lessons）”叠加 AI 实时助教互动，正逐步取代冗长的 90 分钟传统推销式 Webinar 成为技术课程主流首单转化漏斗
- [ ] 零抽成开源联盟分销与推荐追踪项目（如 Refferq、自托管 Stripe Webhook 归因引擎）兴起，并与 Tolt、PromoteKit 等轻量化 Stripe 分销工具展开分层竞争
- [ ] 创作者跨平台 Newsletter 付费互推网络（SparkLoop Partner Network、Kit Creator Network、beehiiv Boosts）与课程高客单分销深度打通，形成低 CAC 自造血获客飞轮

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
