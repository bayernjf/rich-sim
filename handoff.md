# Handoff — rich-sim

> 2026-12-03 分层：RS-01/03/04 从 active blocker 降为 `planned p3 / prod`——功能侧无发布阻塞，仅剩 owner 发布窗口与法务/外部 API 条件；当前不挡本地自用。
> 2026-12-01 复核（仅状态核对，无代码改动）：当前分支 `dev`，`git rev-list --count origin/dev..HEAD` = **0**、`origin/main..HEAD` = **0**，工作区干净；`origin/main` 顶部为 `fb3d366 Merge pull request #83 from bayernjf/dev`。11-03 两笔（`3f66024` sync 失败重试退避、`4da1e3e` 对应测试）与 11-26 `c7836ad`（machine-readable todo register）均已推送。
> 更新时间：2026-10-23。**发布前准备就绪**：生产冒烟 **238 条 FAILS 0**、六路由 200；首访双主线中英文/桌面+移动走查通过（`docs/first-run-walkthrough.md`，结论「可发布」，唯一可选小修是 390 宽 sim 成本表偏挤）；各平台可直接粘贴终稿已备（`docs/launch-posts-final.md`，HN/PH/Reddit/X/中文，硬限制逐字符核对）。**D1 复拉仍仅 10-05（15）/10-08（26）、付费意愿探针 0——功能侧已无发布阻塞，唯一动作是按终稿对外发布**。
> 上一轮 2026-10-11。**本轮收尾**：结果页 CLS 已修（PR #74，0.9751→0.0091/0.0000）、隐私文案与 `/privacy` 对齐（M5 后「数据不上传」是假承诺，改为「默认不出本机 / 登录后可选同步」）、PRD §9/§11 首次拿到实测数（五路由 LCP/INP/CLS 全达标、对比度 620 文本节点 0 处不达 AA）；待决 #5/#11/#12 关闭。**全局瓶颈仍是真实访客≈0**（裸名事件仅 10-05、10-08，付费意愿探针 0），最高杠杆是把 `docs/showcase-pitch.md` 对外发布。**2026-10-17 补充**：待决 #10（`joy`/`carryingJoy` 有数据无出口）拍板方案 (a) 已实现——商城详情卡相对呈现（爽感高/中/低、持有感轻快/平淡/负担）、不给分，冒烟 238、单测 382。**现值（单测/冒烟/check）统一看 `docs/m4-task-breakdown.md` 顶部那一行**，详细改动日志见文末「已关闭待决（归档）」。
> 上一轮 2026-10-10（拟物衣柜 S2a：首批 5 件带来源衣物已上架并本地提交，冒烟 224；二手变卖 `9dc93ca` + 拟物衣柜框架 `98a278e` 已上线 push；玩法清单维持 28 项；**C-1 特权通道细化：CEO 任命 $16.5M/年进购物池 + 冠名 $42M 一次性价签独立展示，冒烟 225、单测 302；C-2 家族传承剧本 + C-3 剧情随机已实现（拍板做），冒烟 229、单测 307**）
> 本仓库是**产品仓库：文档 + 应用代码一体**（M1 代码已并入，2026-10-04）。

## 待办登记（标准）

> 本段是本产品唯一活跃待办入口；详细背景见下方原有章节。
> 最近同步：2026-12-03

<!-- tier:todos v1 -->
| id | title | status | priority | owner | next | evidence | updated |
|---|---|---|---|---|---|---|---|
| RS-01 | 对外发布（素材包已备） | planned | p3 | owner | 发布素材与终稿已备；等 owner 指定发布窗口；当前不挡本地自用 | `handoff.md` 下一步 | 2026-12-03 |
| RS-02 | 付费墙 S4 + 支付 G3/G4 | planned | p3 | owner | 先解决访客量或直接按产品判断拍板；后置 | `handoff.md` 待决问题 #2 | 2026-12-03 |
| RS-03 | 名人原型卡合规复核 | planned | p3 | external | 等 `deferred #5` 法务复核；发布批次启动时再处理 | `handoff.md` 待决问题 #6 | 2026-12-03 |
| RS-04 | AI 衣物图 / 商品插画 | planned | p3 | external | 等 `OPENAI_API_KEY`；不挡本地核心模拟 | `handoff.md` 仍外部阻塞 | 2026-12-03 |
| RS-05 | 品牌商标拍板 | planned | p3 | owner | 拍板；后置 | `handoff.md` 仍外部阻塞 | 2026-12-03 |
<!-- /tier:todos -->

## 文档地图

- 文档入口：`docs/README.md`。
- 待办入口：本文件 `## 待办登记（标准）`。

## 归档惯例

- 最近 5 条变更保留在本文件；更早记录滚入 `docs/handoff-archive-YYYY-MM-DD.md`。
- 归档文件冻结只读，不再追加新决策。


---
## 这个仓库是什么

产品全部资产：构想 / 需求 / 架构文档（`docs/`）+ 产品应用代码（`apps/web`）+ 计算引擎（`packages/core`）+ 工程约定（`CONVENTIONS.md`）。

## 当前状态

- **文档**：见下表——**这张表就是本仓库的唯一文档清单**，别在别处复制份数或文件名（`README` 与 `AGENTS.md` 只指到这里）。2026-10-23 现测：`docs/` 下 24 份、表内 24 行（`launch-posts-final.md` 各平台可直接粘贴终稿 + `first-run-walkthrough.md` 首访走查记录 2026-10-23 入表，计数 22 → 24）
- **分支**：`dev`。S1 已随 PR #31 合并进 main（2026-10-05），生产已上；体验项补源是其上的后续提交。**同步/领先状态不写死**（AGENTS.md「不要写死会变的结论」）——需要时现测：`git rev-list --count origin/dev..dev`（本地未推）与 `git rev-list --count origin/main..origin/dev`（dev 未合并进 main）。2026-10-10 衣柜 S2a 提交前现测两者均为 **0**；提交后本地领先数以 `git status`/`git log` 为准。
- **发布路径**：`dev → main` 的 PR 由 **pr-helper**（用户自建的 GitHub App）按 `ahead_by >= 1` 自动创建并自动合并，main 推送即触发 Cloudflare Pages 生产构建；见「下一步」与 `docs/DEPLOYMENT.md`。
- **默认分支**：`main`
- **远程**：`git@github.com:bayernjf/rich-sim.git`（public）

| 文档 | 内容 | 状态 |
|---|---|---|
| `docs/product-concept.md` | 原始构想 + 独立评估 + 验证计划 | 完成 |
| `docs/original-qa.md` | 发起时的完整问答存档 | 完成（存档，不再更新） |
| `docs/PRD.md` | 产品需求：功能分级、旅程、度量、里程碑 | Draft |
| `docs/technical-design.md` | 技术选型与架构 | Draft |
| `docs/wealth-lifestyle-framework.md` | 富豪生活方式内容框架（F5 富豪模拟的内容骨架） | Draft |
| `docs/simulation-gameplay.md` | 模拟玩法设计草案（购物 / 六通道体验 / 对比闭环 / 名人原型合规） | Draft |
| `docs/deferred-items.md` | 可边迭代边讨论的待决事项（每条带触发条件与阻塞性） | 活跃 |
| `docs/m1-task-breakdown.md` | M1 任务分解与并行执行规划（13 任务 × 4 Wave，多 agent 编排） | 活跃 |
| `docs/DEPLOYMENT.md` | Cloudflare Pages Git 集成部署配置、发布流程、冒烟清单与发布事故记录 | 活跃 |
| `docs/comparison-converter.md` | 对比换算器方案（把富人年成本翻译成用户的时间单位）：两种口径、币种/边界规则、红线对照、MVP 范围 | **v1.1：§2.1 轻量口径（M2 S3）与 §2.2 本金口径（2026-10-08，设计器 sticky 可展开）均已实现**；§4 记录了挂载位与原方案的差异及理由 |
| `docs/homepage-claim-experience.md` | 首页「领一百万」方案 **v2**：虚拟起始金走独立 `rich-sim:sim:v1`、两拍特效、SIM/REAL 两条账本单向桥、逐条红线对照、分期 P1-P3 | **P1 已实现（2026-10-05，切片 S4），生产入口已打开**（`PUBLIC_HOMEPAGE_CLAIM=1`，Preview 未配）；P2 金币雨、§9 #1 起始金三档（$100K/$1M/$10M）与 P3 投资线（五资产类别 + 自填收益率，2026-10-08；+ 蒙特卡洛波动路径 GBM×300 种子化、常驻非预测标注，2026-10-09）均已实现，守全部红线；见该文档 §7/§7.1 |
| `docs/m2-decisions.md` | M2 决策包 D1–D5：F5 首个剧本、六通道取舍、F2 逐项支出、账号体系、投资线——每条一个可批选项 + 理由 + 翻转条件 | **已整包确认（2026-10-05）**，保留翻转条件备查 |
| `docs/m2-task-breakdown.md` | M2 实施分解 S1–S4：卡 A 看板 / 账单日 / 换算条 / 领钱入口，含两个必须先过的冻结契约闸门与内容取值规则 | **S1–S4 全部上线（2026-10-05）**；埋点管道同日接通并修掉 sendBeacon 静默丢事件缺陷，§5 已更新 |
| `docs/m3-task-breakdown.md` | M3 实施分解 S1–S5：购物机制 / 购物车 / 购物即记账 / 一键成目标（SIM→REAL 单向桥），含 G1–G4 四个契约闸门与体验项内容规则 | **已开工（2026-10-06）**：G4 拍板走方案 (a)（`goalOverride`）；**S1–S5 全部已上线**（S1 随 PR #31，S5 随 PR #36，均已合并 main） |
| `docs/sim-shopping-mall.md` | 富豪商城设计 v1（2026-10-09）：清单式购物区升级为购物网站形态——商品卡片流 + 分类 tab + 购物车抽屉 + 「结算=账单日」反转；算术层零改动 | **S1–S3 已上线（2026-10-09）**：MallArea 替换旧 ShoppingArea（已删）、`mall:checkout` 埋点、copy-guard 增促销禁语闸门。**商城扩展三件同日上线（§8 已勾销）**：商品详情卡（`optionCostComponents` 拆项 + 75% 回笼/无一残值口径）、「逛而不买」收藏夹（sim 账本可选 `favorites`，永不进账单，`mall:favorite`/`mall:unfavorite` 零 props）、抽屉内年度账单 SVG 环形图（`cartKindCosts` 三桶 + 基线，单测钉三桶之和 = 新增总额）；账单日参数 2/4（`BILLS_PER_PAGE` / `RESALE_RECOVERY_RATE` / `resaleRecovery`）已参数化进 core，web 不再持有副本；冒烟步骤 8.6 新增 14 条、**170 条 FAILS 0**。§8 仅剩 AI 商品插画（等 OPENAI_API_KEY）；拟物衣柜 S1 框架已上线（2026-10-10，见 `sim-wardrobe.md`） |
| `docs/sim-resale-market.md` | 二手变卖设计 v1（2026-10-10）：商城已持有资产可卖出——账单消失 + 一次性回笼现金（`annualCost` × 75% 教学口径）进 sim 账本；含「加购不扣本金 ⇒ 卖出不能按本金回笼」的口径取舍与红线对照 | **S1+S2 已上线（2026-10-10）**：`resaleProceeds` 账本字段 + `sellCartItem` + 抽屉卖出按钮/播报 + runway 新分子 + `sim:sell` 埋点 + 文案口径修正；冒烟步骤 8.8 新增 7 条、**218 条 FAILS 0** |
| `docs/sim-wardrobe.md` | 拟物衣柜设计 v1（2026-10-10）：商城内拟物衣橱挑衣服——木纹柜体/挂杆/衣架纯 CSS，选中件计入购物车；图片槽位按 `/mall/wardrobe/<optionId>.webp` 约定、缺失自动回退占位 | **S1 框架 + S2a 首批衣物已上线（2026-10-10）**：S1 `sim-wardrobe.ts`（入池闸门与购物池同规则）+ 衣柜 tab + 空态 + allItems 账务合并；S2a 首批 5 件通用品类（全定制西装/高定礼服/复杂功能腕表/稀有皮手袋/定制皮鞋）全部带 http(s) 公开来源（Huntsman/Couture Notebook/Jomashop/苏富比/George Cleverley），年成本走「零售价按 10–30 年教学摊提」持有口径、算式入 `note`，英文词典 `WARDROBE_LABELS_EN` 经 `poolOptionLabel(…, extraEn)` 覆盖抽屉/账单，`sim-wardrobe.test.ts` 3 条钉闸门/英文穷尽/摊提；冒烟 7.6/8.9 由空态改为有货+加购链路（净 +3）、**224 条 FAILS 0**，web 299 单测绿、check 0/0/0、build 通过。**仅剩 S2b AI 衣物图（等 OPENAI_API_KEY），补图零代码改动** |
| `docs/m5-task-breakdown.md` | M5 实施分解：账号体系（2026-10-08 发起人拍板立项，D4 翻转）——Supabase Auth + 草稿云端同步，localStorage 优先不动摇，含隐私/契约闸门 | **S1 Auth 代码完成（2026-10-08）**：magic link 登录岛挂三页，未配置 env 零渲染；G1（Supabase 项目）/G2（magic link）已过；dashboard 两步已完成（agent 浏览器代办）；S2 草稿同步代码已完成（decideSync + SyncBridge，web 244 测试绿、冒烟 142 条 FAILS 0）；S3（SIM 账同步 + 登出语义）同日完成，M5 三片代码齐；已随 PR #54 合并 main 上线（S3 随 PR #55）；**生产确实配了 Supabase Pages 变量**（2026-10-11 由线上构建产物证明，读法见 `docs/DEPLOYMENT.md` §环境变量，所以线上真有云同步）；G3 隐私政策页已实现（/privacy 双语 SSR + 页脚入口，文案待发起人过目）；登录方式 2026-10-09 翻转为邮箱+密码（Confirm email 已关，注册即登录）；**真人联调已闭环（2026-10-09 凌晨）**：生产注册成功即登录、改存款 2s 防抖上行、`plans` 表 plan/sim 两行核对一致（payload 存款数字与页面输入逐位相符、时间戳吻合）——M5 端到端全通 |
| `docs/gameplay-inventory.md` | 玩法清单（2026-10-10 新建，G1）：28 个玩法条目按新手引导路径重排（玩一把富豪 → 对照你自己 → 养账本 → 系统层），含计数口径、维护纪律、红线自查 | **唯一事实源 = 玩法说明页 `/app/guide`**（同批上线，SSR 双语 + `guide:view` 零 props 埋点，落地页与 sim 页入口；玩法增删改须三处同步：本文档 + guide.astro STEPS + messages.ts `guide.*` 键） |
| `docs/showcase-pitch.md` | 发布素材包（2026-10-10 新建，G2 配套）：通用英文主帖 + Product Hunt 版 + 中文社区版 + 发布检查清单与备选标题；配图 `public/og-cover.png`（OG meta 已全站生效） | 就绪可用；渠道节奏与「付费墙待定」口径见文档本身 |
| `docs/m4-task-breakdown.md` | M4 实施分解：F7 多情景推演 + F8 深度报告导出，含 G1–G6 六个闸门（报告生成位置 / 导出格式 / 付费墙 / 支付渠道 / 是否动冻结契约 / 报告挂载位） | **S1（F7）随 PR #43、S1.5 随 PR #44、S1.6（F6 本机版测算历史）、S1.7（本金口径）均已上线**（2026-10-08）。**S2（F8 报告 + 打印导出）已随 PR #47–#49 合并 main**：纯前端报告、`@media print` 样式与打印入口。**假付费信号已随 PR #51 上线**：报告页两个不收款选项（`paywall:intent:*`，props 只带档位），先攒 PRD §11.2 的付费意愿读数。**只剩 S4（付费墙 + 支付）**——M4 里唯一需要服务端的一片，等 G3 / G4 基于意愿读数拍板。现值（单测 / 冒烟 / check）统一写在 m4 分解顶部那一行 |
| `docs/new-user-e2e-checklist.md` | 新用户核心功能验证清单（2026-10-17 新建）：双主线闭环分阶段验收（阶段 0–5、24 项），每项带定位钩子（`data-*` 选择器/按钮文案）与预期，供人工走查或 agent 浏览器 E2E 直接驱动；含红线一票否决、核心判定（阶段 1+3）、与 `e2e-smoke.mjs` 的覆盖对照 | **活跃**；生产实测基线 2026-10-17 复核（六路由 200、领钱入口/语言切换器/购物/剧情/特权在线） |
| `docs/launch-posts-final.md` | 发布终稿（2026-10-23 新建）：HN Show HN / Product Hunt / Reddit r/SideProject / X / V2EX / 即刻**可直接复制粘贴**的标题、正文、maker comment；硬限制逐字符核对（PH name 40/tagline 60/description 260、HN 标题 71 字符、Reddit 78、X 252）并附平台规则来源；含发布节奏、「怎么赚钱」统一口径与发布后 D1 读数命令 | **就绪，待发布**；母版是 `showcase-pitch.md`，配图 `og-cover.png` |
| `docs/first-run-walkthrough.md` | 首次访客体验走查记录（2026-10-23）：生产 headless Chrome、桌面 1280 + 移动 390、中英文双视口走双主线闭环；逐页结论 + 红线自查 + 观察项；同日生产冒烟 238 FAILS 0 | **结论：可发布**；记录的 390 宽 sim 成本表三列偏挤同日已修（移动两行/桌面单行，本地冒烟 238、check 0/0/0） |

## 已做的决策

| 决策 | 结论 | 出处 |
|---|---|---|
| **产品名** | **rich-sim**，中文名「财富模拟」（2026-10-03 拍板） | `product-concept.md` §7.2 |
| 产品方向 | 双主线：富豪模拟做钩子，现实测算做落点 | `product-concept.md` §7.1 |
| 目标市场 | 先海外，后大陆 | `technical-design.md` §9 |
| 技术栈 | Astro + React 岛 + 独立纯函数计算引擎 | `technical-design.md` §3 |
| 数据库 / 账号 | Supabase（Postgres + Auth + Storage） | `technical-design.md` §3 |
| 托管 | 海外 MVP：应用 + 营销**全 Cloudflare**（一个平台管 DNS/CDN/WAF/部署）；Vercel 后置为触发选项（服务端变重时评估迁入） | `technical-design.md` §9 |
| MVP 形态 | ~~无后端，方案存 `localStorage`~~ **2026-10-08 翻转（发起人拍板：账号体系立项）**：localStorage 优先、不登录可全程使用；登录后草稿云端同步（Supabase Auth + Postgres）。红线不变：同步是**用户显式登录后的主动行为**，匿名分析与事件管道仍不碰财务数据 | `technical-design.md` §10、`docs/m5-task-breakdown.md` |
| 产品形态节奏 | M1 响应式 Web（移动端达标）；M2 加 PWA；大陆做微信小程序（Taro）；原生 App 以付费+回访触发门驱动 | `technical-design.md` §10.1 |
| 币种与汇率 | 计算在本位币、换算只在展示层；汇率 = 假设的一部分（快照进 Assumptions 并参与版本化）；M1 实时汇率（SSR 代理），M2 历史汇率 | `technical-design.md` §4.2 |
| **M2 决策包 D1–D5** | **D1** F5 首个剧本 = 卡 A 科技独角兽创始人（年成本 $1,317,000，$1M 起始金只够 76%）；**D2** 六通道只做 看见 / 感受（账单日）/ 比较（换算器），购物与剧情与特权后置；**D3** F2 逐项支出移出 MVP 降 P2（撞 §3.2 Non-Goal）；**D4** ~~账号体系暂不立项，等同设备回访读数~~ **2026-10-08 翻转：发起人拍板立项**（读数为 0、判据短期读不出，发起人直接拍），实施分解见 `docs/m5-task-breakdown.md`；**D5** 投资线、付费墙、支付渠道一起押后（2026-10-05 整包确认） | `docs/m2-decisions.md`、`docs/m2-task-breakdown.md` |
| **F5 排期** | **维持 P0，最小版从 M3 提到 M2**（1 个身份剧本 + 资产看板 + 持有成本 + 现金流波动，纯前端）；购物机制 / 六通道 / 原型卡 / 多剧本仍归 M3。M2 第一步是接度量而非写 F5（2026-10-05 拍板） | `docs/PRD.md` §13.7、§12 |
| **M3 桥口径 G4** | 走方案 **(a)**：`Draft` 增可选 `goalOverride?: { annualCost, from: 'sim-cart' }`，一键成目标**只携带年成本一个数字**进 REAL（不带起始金、不带资产占比）；`choices` 仍写「每维最贵项」作展示回显。过 `draft.ts` 冻结闸门（2026-10-06 拍板） | `docs/m3-task-breakdown.md` §0 G4、§3 S4 |
| **界面语言（i18n 切片）** | 双语 zh / en，**默认 en**，选择存 Cookie 并在 SSR 期生效（合规文本不能靠客户端改写）；目录英文名放 `catalog-data.ts` 的 `CATALOG_LABELS_EN` + 穷尽性测试，**不动冻结的 types.ts**；UI chrome 走 `lib/messages.ts`（`en` 用类型强制覆盖每一个 zh key）；逐页迁移：设计器、财务录入、结果页、首页与领钱入口已完成（2026-10-07）；六个界面全部迁移完毕（2026-10-07）；残留：目录项 `note` 仍是中文（内容层，且**当前无任何页面渲染它**）；会渲染的 `costComponents` 已于 2026-10-07 补英文（`CATALOG_COST_COMPONENTS_EN` + `optionCostComponents`） | `docs/PRD.md` §9、`apps/web/src/lib/i18n.ts`、`lib/messages.ts`、`packages/core/src/catalog-data.ts` |
| **可调假设范围 M4 S1.5** | 只有 `returnRate`（`0–20%`）与 `withdrawalRate`（`1–20%`）可改，**`inflation` 保持只展示**——没有任何公式吃它，给一个不动数字的输入框等于骗人；越界**拒绝并说明区间、不静默夹紧**；提取率下限 > 0 是算术要求（够用线要除以它）。跨岛即时重算走 `writeDraft` 派发的同页事件 `rich-sim:draft-updated`（不是存储 key、不落盘，故不在冻结清单）；SSR 合规清单由岛按 `[data-assumption]` 钩子改成真正生效的数值（2026-10-08） | `docs/m4-task-breakdown.md` §7、`docs/PRD.md` §6.2 |
| **F6 本机版 M4 S1.6** | 进度追踪**不做成完成度进度条**，只做「上一次测算 vs 这一次」的差值读数，且「什么都没变」照实说——形状来自 `product-concept.md` §3.2 的自我否定（净资产按月几乎不动，进度条看不见反而劝退）。快照**按历日一条**、当天覆盖；记的是**算出来的数**而不是输入（否则等于替昨天说一套它当时不成立的话）；跨币种**不给金额差**、年限仍比（齐次性已用 USD/CNY 双 profile 差分验证）；`Draft` 增可选 `history`（`schemaVersion` 不动，2026-10-07 口头批准）；`writeDraft` 对 `history` 隐式保留；`progress:view` 零 props，**不是回访率**（无分母，§11.2 死结未解） | `docs/m4-task-breakdown.md` §8、`CONVENTIONS.md` localStorage 节 |
| **本金口径挂载位 S1.7** | 展开位放**设计器 sticky**（对象=当前最贵单项），**不放结果页**——那页的主数字「够用线」本身就是整份生活的本金，再做一个点开才看到的同一数字是重复不是教育。偏离 `comparison-converter.md` §4 原文，已在该文档 §2.2 / §4 双侧记录差异与理由（2026-10-08） | `docs/comparison-converter.md` §4、本文「下一步」S1.7 段 |
| **M4 报告形态 G1 / G2** | ✅ **已拍板（2026-10-08）**：**G1 = 纯前端生成**——服务端生成必须先把用户的收入/支出/存款/负债上传，撞「用户自填的财务数据不得上传」红线；且不动「MVP 无后端」，成本低一个数量级（报告只是 `computeResults` 已有输出的排版视图）。**G2 = 浏览器打印样式（`@media print`）导出 PDF，分享链接不做**（分享同样要上传数据）。**服务端不是被否决，而是推迟到 S4 且只用于收款 / 验权**——S2 / S3 因此解锁 | `docs/m4-task-breakdown.md` §0、§2、§6 |
| **域名 / 英文名** | 产品 `app.rich-sim.bayjf.com`（2026-10-04 绑定，浏览器实测可达、canonical/robots/sitemap 同域、冒烟 15/15），落地页 `rich-sim.bayjf.com`；英文名沿用 `rich-sim`。**品牌视觉 / 商标仍 `待定`** | `docs/deferred-items.md` #2、`docs/DEPLOYMENT.md` |
| **F2 逐项支出（2026-10-08 拍板 (b)）** | **扩 `Profile` 让逐项支出真进引擎**：`expenseBreakdown?`（住房/交通/食品/其他四大类，月口径，可选、旧草稿兼容），引擎经 `profileMonthlyExpense` 取数（`project`/`gap`/`buildMilestones`/换算器全走它）；财务页支出为「高级：拆开填（默认收起）」，任一子项填写即写 breakdown 并参与测算，全空回落单个数（旧草稿逐位不变）。**部分推翻 m2 D3**：恢复"进引擎"，保留其顾虑（只 4 大类、默认收起，不重开 §3.2 记账工具 Non-Goal）；`assumptionsVersion` 不升版（无公式变化）。切币种时 breakdown 逐项换算不丢（CurrencySwitcher） | `docs/PRD.md` §8、`docs/m2-decisions.md` D3、`CONVENTIONS.md` |
| **T0-3 目标口径（2026-10-09 拍板方案 A，进契约）** | `Draft` 增可选 `goal?: { kind: 'net-worth'; value }`（value 为录入/展示币种下的净资产目标）：存在时 `project` / `gap` / `buildMilestones` 全部按净资产目标算，`results.goal` 随之切换；结果页「目标口径」切换器（够用线 / 目标净资产），提交才写盘、清空即回够用线（`writeDraft` 不隐式保留 goal）；报告 goal 小节随口径；`SavedPlan` 含 goal（剧本输入）。与 `goalOverride` 互不排斥。`schemaVersion` 维持 1 | `CONVENTIONS.md` localStorage 节、`lib/results.ts` `goalFor`、本文件「下一步」T0 段 |
| **特权通道细化 C-1（2026-10-10）** | 特权价目补两个带来源特权：①**任命标普 500 级 CEO $16.5M/年**（Equilar 2025 中位总薪酬，PR Newswire 来源）——年成本口径，进购物池 `exp-hire-ceo`（池 14→15），自动进特权价目与负担率账单，教学点「雇一个比你更贵的人」；②**捐赠冠名商学院楼 $42M 一次性**（Purdue 2026-10 新闻）——独立 `ONEOFF_PERKS` 常量 + sim 页「一次性价签」展示区，**不进购物池/账单**（口径隔离：一次性承诺 ≠ 年成本）。`EXPERIENCE_LABELS_EN` 穷尽性同步；测试 +5、冒烟 +1（225） | `simulation-gameplay.md` §2.3、`apps/web/src/lib/sim-content.ts` |
| **C-2/C-3 拍板做（2026-10-10）** | **C-2 家族传承剧本**：卡 B 专属（`?card=card-b`）新增 `data-legacy` 章节——三分支 SSR 并列（直接继承税单 = (应税−免税额)×40% 示意，$34M + 付清 ≈4.5 年 / 信托 / 慈善），带 IRS（2026 起免税额 $15M/人）与 LII（最高 40%）来源 + 免责「不是税务 / 法律建议」；纯函数 `legacyPlan` + 示意常量 `LEGACY_ASSUMPTIONS`（应税 $100M / 免税额 $15M / 税率 40%），参数随税法年度更新即改常量。**C-3 剧情随机（方案 B）**：三张黑天鹅全渲染 + 本次「抽中」一张随机置顶高亮（展示层 `Math.random`、`plotEvents` 纯函数零改动、`data-drawn` + 徽章）。冒烟 229 FAILS 0、单测 307 | `simulation-gameplay.md` §4.5/§4.6、`apps/web/src/lib/sim-content.ts` |
| **待决 #10 情绪字段（2026-10-17）** | 拍板方案 **(a) 轻量版**：`joy`/`carryingJoy` 接进商城详情卡做**相对呈现**——`joyTier`（≥4 高 / 3 中 / ≤2 低）+ `carryingJoyTone`（>0 轻快 / 0 平淡 / <0 负担）两个分档纯函数，**界面不显示 1–5 分数**（§5.2 伪精确禁令不变）；体验类无持有情绪、不渲染持有行；测试 +4 钉域与边界、冒烟 +5（步骤 8.6 ①，**TOTAL 238 FAILS 0**）、单测 **382** 全绿、check 0/0/0 | `simulation-gameplay.md` §5.2、`apps/web/src/lib/sim-content.ts`、`MallArea.tsx` |
| **结果页 CLS 修（2026-10-11，PR #74）** | 走待决 #12 方案 **(a)**：首帧前 `is:inline` 脚本同步读本机草稿 `profile` 存否（只读键、**不取值、不上传**），给 `<html>` 打 `data-plan=full\|empty`，CSS 据此给 `[data-results-root='loading']` 预留高度（full 1414px / empty 346px，390 宽实测）。修法只在 hydration 前占位、算完即撤下限，不留无解释空白。修复后生产 **有草稿态 CLS 0.0091 / 无草稿态 CLS 0.0000**（预算 0.1），真人跳版同时消失 | `apps/web/src/pages/app/result.astro`、`apps/web/src/styles/global.css`、`docs/DEPLOYMENT.md` §9 |
| **`note` 字段定位（2026-10-11，待决 #11 决策 b）** | `note` 是**维护者口径注、不进界面**：页面只渲染数字 + `source` 链接即可溯源，因此 `note` 只保留中文、不参与 i18n、不算漏翻。在 `types.ts` 加 JSDoc 钉语义、`catalog-data.ts` 文件头与 `PRD.md` §9「残留」段同步定性为「已定性非缺陷」 | `packages/core/src/types.ts:126`、`packages/core/src/catalog-data.ts` 文件头、`docs/PRD.md` §9 |
| **首个付费场景（2026-10-11，待决 #5）** | 首个付费场景定为 **买房 vs 租**（设计器「居住」维 / 购物车最大资产 / Persona A 痛点 / 静态推演成本最低），辞职·生娃·退休后置。**构建暂缓**：付费墙 S4 + 支付 G3/G4 按 #2 推荐走法（a）**先解决访客量**——真人意愿读数 0 使「先攒再拍」空转，真实读数为止不投入构建 | `docs/PRD.md` §10、`docs/DEPLOYMENT.md` §11 |

## 下一步

**M1：核心闭环** —— 理想生活设计器 + 轻量财务录入 + 计算引擎。无后端、无账号。移动端响应式达标（PRD §12）。

任务分解与并行排期见 `docs/m1-task-breakdown.md`（13 任务 × 4 Wave：T01 建仓 → Wave1 三线并行 [core 链 / Catalog 内容 / UI 骨架] → Wave2 组装 → Wave3 达标 → Wave4 验收）。

落地页里已有一个可复用的测算器雏形，见 `rich-sim-landing/src/components/Calculator.astro`。

实施拆解（2026-10-03 规划）：
1. ~~建 `rich-sim-app` 仓库（Astro 5 + React 19 + TS + Tailwind v4，单仓库 + `packages/core`）~~ ✅ 已完成（T01，2026-10-03，`npm run dev`/`test`/`check`/`build` 实测通过）
2. ~~`@rich-sim/core` 类型契约~~ ✅ 已冻结（T02，`packages/core/src/types.ts`，TS 严格 0 错误）；函数实现与测试（T03–T04）✅ 37 条全绿，手算样例独立复核一致
3. ~~理想生活设计器（7 维度 × 3–5 选项，合理默认值）~~ ✅ T05 Catalog（7 维 × 23 选项，**23 项全部带可查证公开来源**，2026-10 校准，见 `26b4f4b`）✅ T06 设计器（2026-10-03）
4. ~~轻量财务录入（≤4 项）~~ ✅ T07（2026-10-03）
5. ~~测算输出：三状态 + 假设清单 + 免责声明（服务端渲染，不被 JS 关掉）~~ ✅ T08（三状态/阶梯目标，43 测试全绿）+ ✅ T09（纯 SSR 面板，2026-10-03）
6. ~~币种：本位币选择 + 实时汇率（SSR 代理）~~ ✅ T10（2026-10-03；实测 Frankfurter 已迁移至 api.frankfurter.dev/v1，base=CNY 可用）
7. ~~移动端响应式达标~~ ✅ T11（2026-10-04；生产口径 LCP<2.5s / INP<200ms / CLS<0.1 全达标）
8. ~~参照落地页 Calculator.astro 校验口径一致~~ ✅ T12（2026-10-04，五组样例双侧一致，无需回写）+ ✅ T13（E2E 15/15 + 完成率埋点可观测）
9. ~~M1 移动端指标~~ ✅ T11（2026-10-04）

**M1 状态：核心闭环完成（2026-10-04）**。**部署状态**：`rich-sim-landing`（落地页）→ https://rich-sim-landing.pages.dev（**Git 集成**：GitHub `bayernjf/rich-sim-landing`，push main 自动构建，另绑 `rich-sim.bayjf.com`）；产品应用 `rich-sim` → **https://rich-sim.pages.dev 已上线**（Git 集成：GitHub `bayernjf/rich-sim`，monorepo 根部署 + `.nvmrc` Node 22；首次构建因 main 缺 `package-lock.json` 报 EUSAGE，已修复推送；详见 `docs/DEPLOYMENT.md`）。线上冒烟全过（2026-10-04 实测）：首页 200「财富模拟 · rich-sim」、`/api/fx` 返回完整汇率快照（CNY base，Frankfurter ECB）、`/app/result` 假设清单+免责声明纯 SSR 源码可见——**M1 遗留风险（Cloudflare 环境冒烟）已关闭**。下一步（**2026-10-05 拍板 F5 后重排**）：① ~~配 `PUBLIC_CF_WEB_ANALYTICS_TOKEN`~~ ✅ **2026-10-08 已配置**（建站点 + Pages Production 变量 + 重建，线上 HTML 已见 beacon，PV/会话开始积累；详见 `docs/DEPLOYMENT.md` 分析埋点节）；**自定义事件管道已全通（2026-10-05 晚）：收集端部署 + Pages Production 变量 + beacon 修复均完成并端到端验证，见 M2 段**；② **F5 最小版**（1 个身份剧本 + 资产看板 + 年持有成本 + 现金流波动，纯前端），启动前须拍 gameplay §6 的「首个剧本身份」与「六通道取舍」；③ 账号体系是否立项（`待定`，会推翻「MVP 无后端」）。域名 `app.rich-sim.bayjf.com` 已绑定并复验通过。

**M2（F5 最小版 + 三通道）进度**（2026-10-05）：S1 卡 A 资产看板（`/app/sim`，纯 SSR）、S2 账单日（现金流波动 + 断裂负担率）、S3 换算条（轻量口径，挂设计器 sticky 与结果页）**均已上线**；**S4 领钱入口**代码完成——独立账本 `rich-sim:sim:v1`（第二个冻结 key，见 `CONVENTIONS.md`）、首页两拍受 `PUBLIC_HOMEPAGE_CLAIM` 控制、**2026-10-05 晚已在生产打开**（Pages Production 配 `PUBLIC_HOMEPAGE_CLAIM=1`；Preview 未配），A 线「够撑多久」挂在 `/app/sim`（`$1M ÷ 卡 A 年成本 = 9.1 个月`；加游艇后 1.8 个月；纯除法，不走 `project`——SIM 态没有收入，用法与 §8 验收 #8 的例外处理见 `homepage-claim-experience.md` §7.1）。
**M2 四片至此全部交付且埋点管道已通**（2026-10-05 晚）：Pages Production 配好 `PUBLIC_ANALYTICS_ENDPOINT=https://rich-sim-collect.jiangfengkxi.workers.dev/collect` 与 `PUBLIC_HOMEPAGE_CLAIM=1`，Retry deployment 让变量进构建后，线上冒烟 37/37、首页已见「领一百万」、analytics chunk 已内联端点。首日发现并修复一个**静默丢事件**缺陷：`sendBeacon` 固定 no-cors，原实现以 `application/json` Blob 发送被浏览器在发出前拦截（`net::ERR_FAILED`），而 beacon 仍返回 true、队列照常裁剪（`c6894a2` 改为纯字符串载荷，worker 无需改动）。修复后经 headless Chrome 真实 beacon + D1 console 双重确认入库；联调用的 3 条 `probe:*` 诊断事件验证后已删除，当前 D1 仅余真实漏斗事件。下一步不再是既定切片，需要重新排：账号体系 / 投资线等仍押后（D4、D5），判据依赖真实流量下的漏斗读数。PV/会话分母已于 2026-10-08 接通（`PUBLIC_CF_WEB_ANALYTICS_TOKEN` 已配）。

**2026-10-07 补记（传输换了）**：上面那条 beacon 事故只修了一半——纯字符串载荷解决了 Content-Type 被拦，但 beacon 在卸载路径上仍会**随机丢**，而旧实现凭「beacon 返回 true」就裁剪队列。本地 sink 实测一次冒烟：约 15 个事件**只有 1 条到达收集端**（比全丢更危险，表面一切正常）。现改为 `fetch(..., { keepalive: true })` + **收到 2xx 才裁队列**，代价是至少一次语义：同一条冒烟 21 个事件落成 78 行、按 `(event, ts)` 去重得 20 个。收集端 `/summary` 计数已相应改成 `COUNT(DISTINCT event, ts)`，**代码改了、还没重新部署**。口径与验证纪律见 `docs/DEPLOYMENT.md`。

诚实边界：埋点管道已通但**真实流量读数尚为零**——当前 D1 里只有联调产生的事件；S1–S4 有没有效果仍要等真实访客积累，口径见 `m2-task-breakdown.md` §5、`docs/DEPLOYMENT.md` §分析埋点。**（2026-10-09 起这句作废：D1 已有真人裸名事件，读数与「不能复现」的边界见下面「第一次真人读数」与「D1 读数（10-10 复拉）」两段；本行保留只作当时判断的记录。）**

**M3（F5 完整化：购物机制 + 一键成目标）**：2026-10-05 晚产出分解草案 `docs/m3-task-breakdown.md`（S1–S5：core 玩法字段 + 2–3 个带来源的体验项 → `/app/sim` 购物车 → 购物即记账/负担率联动 → SIM→REAL 一键成目标 → 埋点冒烟），**2026-10-06 已开工**：发起人拍板 G4 走方案 (a)——`Draft` 增可选 `goalOverride`（只携带年成本一个数字进 REAL，不带起始金与资产占比）；备选「限制同维一件」与卡 A 事实冲突，已排除。**S1 已完成**：G1 类型扩展、catalog 字段标注、`shoppingPool()`（池 = 12 个 catalog 标注项）随 PR #31 合并上线；2 个纯体验项（私人喷气环球之旅 $189,500/人、Met Gala 门票 $100,000/张，均带已核验 http 来源）放在 **web 侧** `sim-content.ts` 而非 core catalog（不破坏每维 3–5 项/递增/单一默认档契约），购物池现为 14 项。**S2、S3 已上线**：`sim-draft.ts` 扩可选 `cart`（schemaVersion 维持 1、旧草稿空车兼容、幂等加删、坏数据收敛、与 `draft.ts` 仍零 import），新 `ShoppingArea.tsx` 岛挂 `/app/sim`（不新增路由 = G3），按资产/消费品/体验三组陈列，年成本与来源齐全，`aria-pressed`/`aria-live`/44px 触摸目标/`motion-reduce` 达标；SSR 首帧岛渲染 null、看板与免责声明完整。**S3 代码完成**：`sim-content.ts` 增 `cartAddedAnnualCost`/`cartKindCounts`/`cartBurdenSummary`（逐项求和、基线项不双算、阈值仍取 core 的 burdenStatus），购物区岛显示下一期账单预览（基线+加购、负担率色）、资产>体验时的 1:1 配比提示（明示只呈现算术、非消费建议）、红区 75% 折价变卖引导；空车基线负担率 ≈78% 即黄（与账单日一致）。本地 86 测试绿、check/构建通过。名人原型卡（路径 B）仍等 `deferred #5` 法务，不进本轮。**S4 代码完成（2026-10-06，待推送）**：过冻结闸门——`Draft` 增可选 `goalOverride`，`computeResults` 在 override 存在时直接取其年成本（choices 仍写每维最贵项作回显，非法 override 退回 choices）；新 `sim-bridge.ts` 的 `adoptCartAsGoal` 只写 `rich-sim:plan:v1`、不碰 sim，只带年成本一个数字，按 profile 完整性跳 `/app/result` 或 `/app/finance`；结构测试钉死 sim 账本不变、REAL 无起始金；购物区底部 CTA + 结果页「目标来自富豪模拟购物车」标签，关 JS 降级链接放 SSR 层（岛内 noscript 不渲染，已修正）。本地 95 测试绿。**S5 已上线（PR #36）**：购物区加购/移出埋 `sim:add`/`sim:remove`（`cart:to-goal` 已在 S4 埋），worker 事件名正则天然放行、零改动；`e2e-smoke.mjs` 加步骤 8–9（购物车加购/幂等/同维多件/账单预览变色/折价/一键成目标单向桥），断言 37→49 且实测全过；DEPLOYMENT 事件清单与断言数已同步。**冒烟抓出并修复一个 S2/S3 真实缺陷**：未领起始金（无 sim 账本）时连续加购会互相覆盖——`saveCartItem` 改为吃调用方当前车、有账本才持久化，无账本为纯内存会话态。M3 五片至此**全部上线**（PR #31–#36 已合并 main）。**剩余已关闭（2026-10-07）**：D1 实收 `smoke:sim:add` / `smoke:sim:remove` / `smoke:cart:to-goal` 各 1 行，worker 零改动。**证据分两半**：入库那三条是带系统代理的 POST 探针打 `/collect`（本机直连 `*.workers.dev` 的 DNS 被污染），「客户端会发这三个事件」则由本地冒烟的队列读数证明（`sim:add`×3 / `sim:remove`×2 / `cart:to-goal`×1）——合起来才算闭环。冒烟流量现自标记为 `smoke:` 前缀，真人流量查 `NOT LIKE 'smoke:%'`；口径与两个投递坑见 `docs/DEPLOYMENT.md`。**真实访客仍为 0**：D1 里裸名事件全部停在 2026-10-05。**2026-10-09 追加**：卡 B（老钱继承人，§4.4 第二张虚构卡，纯虚构不碰真名）已上线——`?card=card-b` 切换器、负担率约 5% 绿区与卡 A 78% 黄区同一 4% 口径对照、`cardBurden` 改为每卡现金流参数；六通道补齐三通道最小版（经历·人生快进 30 年 / 感受·黑天鹅收入腰斩 / 地位·特权价目，均 `/app/sim` 纯 SSR，数字全由卡片参数与带来源目录项现算），剩操作通道的「收购谈判 / 加杠杆」与剧情通道随机事件未做。

**2026-10-09 晚 · 商城扩展 + 账单日参数化（批 2 可做部分）**：①**商品详情卡**：卡片原生 `<details>` 展开 core `optionCostComponents` 拆项（3 个大资产中英双语，其余显示来源口径说明），资产类明示强制变现只回笼原价 75%、体验类明示无一残值；②**「逛而不买」收藏夹**：sim 账本增可选 `favorites?`（与 `cart` 同形状、同持久化纪律，已登记进 `CONVENTIONS.md`，schemaVersion 维持 1），独立「收藏」tab + 空态，结构上保证收藏不进年成本 / 账单 / 一键成目标，`mall:favorite` / `mall:unfavorite` 零 props；③**年度账单环形图**：购物车抽屉内纯 SVG 环形图，基线 + `cartKindCosts` 三桶（与新增年成本求和同口径，单测钉三桶之和 = 新增总额），图例金额 + 占比，收藏项排除；④**账单日玩法参数化进 core**（§2.4 参数 2/4）：`BILLS_PER_PAGE = 4`、`RESALE_RECOVERY_RATE = 0.75`、`resaleRecovery()`（非法输入收敛 0），sim.astro 与 MallArea 的 0.75/4 副本全部删除改引 core（参数 5/6 的 `BURDEN_RATE_*` 本就在 core）。现值：core 70 / web 268 单测全绿、check 0 错 0 警 0 hint、build 通过、冒烟 **170 条 FAILS 0**（新增步骤 8.6 共 14 条）。**批 2 剩余三项仍外部阻塞**：S4 付费墙 + 支付（M4 文档原文：先读付费意愿读数再拍 G3/G4，不先建支付链路）、名人原型卡（等 deferred #5 海外 publicity 法务复核）、拟物衣柜（等衣物条目公开来源 + OPENAI_API_KEY，见 `sim-shopping-mall.md` §8）。

**2026-10-09 晚 · 第一次真人读数（修正上文「真实访客为 0」的说法）**：经 wrangler D1 直查（本机无 READ_TOKEN，`wrangler d1 execute --remote` 有权限）：库内 1227 行中裸名（`NOT LIKE 'smoke:%'`）**41 行**——10-05 有 15、10-08 有 26，按时间聚成两簇，最深点到投资线编辑 / 蒙特卡洛 resample / `auth:login` / 3 次 `sync:push`。形态与发起人本人上线走查高度一致，而库结构（无 IP/UA/标识）**无法证明任何一行来自外部访客**，结论改为：**尚无可证明的外部访客，但也不能再说「裸名全是联调」**——请发起人本人以后走查一律带 `?smoke=1`。另：`wrangler deployments list` 证实收集端去重版（`COUNT(DISTINCT event, ts)`）**至今未部署**（线上仍是 10-05 初版），准数要么先部署 worker、要么查询侧去重；详见 `docs/DEPLOYMENT.md`。**（当晚深夜已部署，Version `21e00ced`，见下方 T0 段；「本机无 READ_TOKEN」也已配。）**

**M4（F7 多情景推演 + §6.2 可调假设）**：**S1 已上线**——`41a8cc9` 随 **PR #43** 合并进 main（2026-10-08 现测 `git merge-base --is-ancestor 41a8cc9 origin/main` = yes）。**S1.5「假设可调」已随 PR #44 合并 main（2026-10-08 复核；提交 `632a28c` + `6420638` + `9c52265`）**：结果页新岛 `AssumptionsEditor.tsx` 直接写 `draft.assumptions.returnRate / withdrawalRate`，即时重算（跨岛靠 `writeDraft` 派发的同页事件），合规清单按 `[data-assumption]` 钩子同步成真正生效的数值；`inflation` 保持只展示（没有公式吃它）。零契约改动、不新增路由、事件不带数值。**本地实测（S1.5 收尾时）**：212 单测绿（core 59 + web 153）、`astro check` 0 错、冒烟 92 条（开 `PUBLIC_HOMEPAGE_CLAIM`）/ 86 条（关）全过。理由、区间与验收见 `docs/m4-task-breakdown.md` §7。**（下面 S1.6 那段的读数才是现值。）**

**这一片顺带解开的与留下的**：`comparison-converter.md` §2.2 的**本金口径**（「想养住它需要多少本金」+ `converter:expand`）此前卡在「两个率不可调」，前置条件满足后**已由 S1.7 做掉**（见下面那段）；`AssumptionsPanel` 的**汇率行**曾是 SSR 印的静态快照、切币种后不改写——**已由 2026-10-09 的 T0-2 修掉**（`[data-assumption="fx"]` + `formatFxLine`）；`Goal: 'net-worth'` 引擎支持但无 UI 入口。**已知未自动化**：`prefers-reduced-motion` 与键盘走查（沿用 S1 的诚实记录）。设计器页没有任何按假设算出来的数字（sticky 只有年成本与纯除法的换算条，`grep -n enoughLine apps/web/src/components/DesignerShell.tsx` 无命中），所以那一页只需要把底部的清单同步对，已由 `DesignerShell` 挂载时做掉。**2026-10-09 晚关闭三项**：汇率行已修（`[data-assumption="fx"]` 钩子 + `formatFxLine`，切币种/改假设后随清单同步）；`net-worth` 目标入口已做（T0-3 方案 A，见决策表与「下一步」T0 段）；`prefers-reduced-motion` 与键盘走查已补冒烟断言（`e2e-smoke.mjs` 步骤 1.1，DEPLOYMENT 计数 175→181）。

**M4 S1.6（F6 本机版 · 测算历史与复盘）代码完成（2026-10-08）**：过 `draft.ts` 冻结闸门——`Draft` 增**可选** `history?: Snapshot[]`（发起人 2026-10-07 口头批的形态，`schemaVersion` 维持 1，旧草稿天然兼容）。结果页每次测算落一条**当日**快照（年限 / 三状态 / 年成本 / 够用线 / 净资产 / 币种），下一次进来给「和上一次比」的差值。**形状是被 `product-concept.md` §3.2 逼出来的**：那句话（净资产按月几乎不动，进度条看不见、反而劝退）成立，所以不做完成度百分比、只做两次读数之间的差，且「什么都没变」照实说。跨币种时金额不给差（不同单位相减无意义），年限仍然比——这条齐次性用 USD 与 CNY 两份 profile 各跑一遍引擎**差分验证**过。`writeDraft` 现在对 `history` 做隐式保留（写方全是重建整个字面量，逐条透传漏一处就静默抹历史）。埋点 `progress:view` 零 props：它计数的是「这台机器今天回来看过并且有至少两个历日的记录」，**不是回访率**（无分母、无标识符，§11.2 的死结没被解开，只是多了一个此前完全没有的计数）。**本地实测（S1.6 收尾时；现值见下面 S1.7 段）**：238 单测绿（core 59 + web 179）、`astro check` 0 错 0 警、冒烟 **107 条**（开 `PUBLIC_HOMEPAGE_CLAIM`）/ **101 条**（关）全过。见 `docs/m4-task-breakdown.md` §8、`CONVENTIONS.md` 的 `history` 例外纪律。

**M4 S1.7（§2.2 本金口径 + 一处真实 i18n 缺陷）代码完成（2026-10-08）**：设计器 sticky 上「想养住它，需要多少本金？」默认折叠的展开位（原生 `<details>`），算术零新增——本金 = `enoughLine(年成本本位币, a)`、年限 = 同一个 `{ kind: 'enough-line' }` 喂 `project`，所以句子里那两个数**必然同源**。它吃整套假设，因此在结果页把提取率从 4% 改成 2% 之后，这一屏的本金从 $675,000 变 $1,350,000、年限 6 → 12（浏览器实测）。`converter:expand` 零 props、一次访问只报一次。**顺带修掉一个漏翻**：换算条把目录项的中文 `label` 直接插进英文句子（`"自有公寓（房贷+物业+水电）" costs $27,000 a year`）——SSR 抓不到、整页汉字断言也漏了它；现在对象名过 `optionLabel`，并有一条冒烟断言盯住。挂载位与 `comparison-converter.md` 原文不同（结果页不重复放，因为那页的主数字够用线**就是**这个数），差异与理由写在该文档 §2.2 / §4。**本地实测（现值）**：250 单测绿（core 59 + web 191）、`astro check` 0 错 0 警、冒烟 **115 条**（开 `PUBLIC_HOMEPAGE_CLAIM`）/ **109 条**（关）。

**2026-10-10 · /privacy 三条款已确认（发起人「按清单来」）→ M5 彻底收尾**：账号删除走人工流程 / 联系渠道用公开 GitHub issue（`github.com/bayernjf/rich-sim/issues`）/ 保持最小政策不补 GDPR，均与 `privacy.astro` 真实代码行为一致（见 `docs/m5-task-breakdown.md` M5-G3）。T1-6 关闭。

**2026-10-10 · T3（内容批次）已完成并本地提交（未 push）**：
①**操作通道最小版**（§2.3 剩余）：`/app/sim` 纯 SSR「加杠杆 / 收购谈判」——借 2× 现金流 × 5% 示意年息（新账单 $1.485M / 负担率 88%）、6× 年营收估值全杠杆收购（新账单 $2.217M / 负担率 132% 红）；临界倍数显式算出（超 4.35× 杠杆 / 2.44× 估值即现金流断裂）；倍数与利率为教学示意参数，UI 显式标注、不构成建议。纯函数 `leverageDeal` / `acquisitionDeal` 进 `sim-content.ts`，+5 单测。
②**剧情通道随机事件**：三张黑天鹅卡 SSR 确定性全渲染（诉讼：现金流减半负担率 157%；市场危机：股权收入缩水 30% → 现金流 783k 负担率 168%；家庭分产：现金流永久减半负担率 157%），参数从卡片现有数值推导、显式标注示意，不引入任何无来源金额字面量。`plotEvents` 纯函数，+5 单测。
③**汇率时间机**（technical-design §4.2 M2 历史汇率 + 波动教育点）：`lib/fx.ts` 的 `fetchFx` 支持 `date` 参数（Frankfurter `/v1/{date}` 历史端点），`/api/fx?date=YYYY-MM-DD` 校验非法日期 400；sim 页新岛 `FxTimeMachine`（预设 2025-10-09 / 2021-10-08 / 2016-10-07 三个工作日锚点 + 日期选择），换算锚定 $1M 走 core `convert`，展示「当时值 vs 今天 vs 波动 ±Z%」，历史汇率**只做教育展示、零污染冻结假设**；埋点 `fx:historical` 零 props；+4 单测（fx.test.ts 新建）。冒烟新增步骤 8.7 共 9 条 → **199 条 FAILS 0**（汇率时间机实测拉到真实历史：2025-10-09 $1M ≈ ¥7.12M vs 今天 ¥6.69M，波动 +6.4%）。现值：core 70 / web 291 单测全绿、check 0/0/0、build 通过。六通道至此**全部有最小版**（`simulation-gameplay.md` §2.3 已同步）。**T3 待办仅剩文档提及的细化项**（任命高管 / 捐赠冠名、家族传承剧本）与「真实随机」增强，均低优——**（2026-10-10 C 组已全部落地，见决策表 C-1/C-2/C-3 行与下方 C 组段）**。

**2026-10-10 · 玩法说明（G1，同 T3 之后本地提交，未 push）**：①**玩法清单落成文档** `docs/gameplay-inventory.md`（新建，26 个玩法条目按新手引导路径重排：玩一把富豪 → 对照你自己 → 养账本 → 系统层；含计数口径、维护纪律、红线自查）；②**产品内玩法说明页 `/app/guide`**（新路由，SSR 双语，四步分组 + 26 条目，落地页与 sim 页各加入口链接；`guide.*` zh/en 各 27 键，i18n 测试强制成对）；③埋点 `guide:view` 零 props（一次访问报一次），DEPLOYMENT 事件清单已加；冒烟新增步骤 12 共 6 条 → **205 条 FAILS 0**；现值 core 70 / web 291 全绿、check 0/0/0、build 通过。维护纪律：玩法增删改须三处同步（gameplay-inventory.md + guide.astro STEPS + messages.ts `guide.*` 键）。

**2026-10-09 深夜 · T0/T1 收尾（路线图盘点出的「可落地批次」，发起人指派执行）**：①**T0-1 收集端去重版已部署**——`COUNT(DISTINCT event, ts)` 经 `wrangler deploy` 上线（Version `21e00ced`），线上 `/summary` 现返回去重计数（原「代码已改未部署」关闭；上文第 97 行读数段与 DEPLOYMENT 已同步修正）；②**T0-2 汇率行切币种刷新已修**——`AssumptionsPanel` 汇率行加 `[data-assumption="fx"]` 钩子，新 `formatFxLine(a, locale)` 纯函数（zh/en 两条句子、缺币种显示 —），`patchAssumptionDisplay` 扩 locale 参数并 patch 汇率行，`AssumptionsEditor` / `DesignerShell` 传真实 locale；切币种/改假设后随清单同步（M4 遗留段「汇率行仍未做」关闭，+3 单测）；③**T0-3 目标净资产入口已实现（方案 A，进契约）**——见「已做的决策」T0-3 行与 `CONVENTIONS.md`：`Draft`/`SavedPlan` 增可选 `goal`、`results.ts` 新 `goalFor` 口径切换、结果页「目标口径」切换器（提交才写盘、清空即回够用线）、报告 goal 小节随口径、zh/en 各 8 key；单测 277 全绿、check 0 错、冒烟 **190 条 FAILS 0**（开领钱开关实测 2026-10-09 深夜；关开关 182——步骤 5.3 六条 + 步骤 1.1 五条 + 步骤 0.5 首页切换器一条，见 DEPLOYMENT）；④**T0-4 键盘走查 + reduced-motion 已补机器断言**——`e2e-smoke.mjs` 步骤 1.1 五条（第一个 Tab 落 skip link / Tab 可达 radio / 无焦点陷阱 / `reducedMotion:'reduce'` 下点选仍生效 / 无未捕获 JS 错误；「重新导航=新进一页」语义，blur 在 React 页不可靠），「没有机器断言的两项」关闭；⑤**T0-5 读数通道规范化**——`READ_TOKEN` 已 `wrangler secret put`（值存 `~/.rich-sim-read-token`、600 权限、不入仓库；无 token 401 / 带 token 200 实测），本机带代理 `/summary` 命令与「先按 `(event, ts)` 去重」纪律固化进 DEPLOYMENT；⑥**T1-6 /privacy 文案过目清单已交付**——逐句核对与真实代码行为一致，剩 3 个承诺性条款待发起人一句话确认（账号删除走人工流程 / 联系渠道用公开 GitHub issue / 最小政策不补 GDPR 等缺失条款），确认后 M5 彻底收尾（**2026-10-10 已确认，见上**）；⑦**首页补挂语言切换器（2026-10-09 深夜，`0ce6bfd` 之后未提交）**——`index.astro` 顶部右上角与 app 页同款位置、同一组件（`data-locale-switcher`，SSR 渲染），此前首页无切换入口（生产同样没有），补挂后首页语言不再只能靠 `?lang=`/浏览器语言；SSR 断言 +1 条（步骤 0.5）。**本批改动已提交**（`f9867a8` feat(web): net-worth goal + fx-line refresh + keyboard smoke asserts；`08240d0` docs: T0/T1 wrap-up + deploy dedup worker + read-token discipline；`0ce6bfd` docs: mark T0/T1 commits landed），**未 push**；首页切换器一批（index.astro / e2e-smoke.mjs / DEPLOYMENT.md）在 `0ce6bfd` 之后待提交。**下一批推进按路线图**：T2 付费墙 + 支付（先读 `paywall:intent:*` 意愿读数再拍 G3/G4/付费场景/商业模式，唯一服务端切片）→ T3 内容（历史汇率切换 + 汇率波动教育点、六通道剩余「收购谈判/加杠杆 + 随机事件」）→ T4 等外部条件（deferred #5 法务 / OPENAI_API_KEY 拟物衣柜+商品插画 / 品牌视觉商标）→ T5 触发门（大陆阶段 / 竞品深调 B 端原生 App / 匿名社区 F10）。

**2026-10-10 · 分享门面 + UX 修正 + 拟物衣柜 S2a（均已 push 或本地提交）**：
- **分享门面件（G2，已随 PR #66 合并上线）**：`public/og-cover.png`（1200×630，深色主题 + 负担率面板，Chrome headless 渲染 + OCR 复核）、`BaseLayout` 全站 og/twitter meta、README 展示段、`docs/showcase-pitch.md` 发布素材包（英文主帖/PH 版/中文社区版 + 检查清单）；sitemap 补全 `/app/sim`、`/app/guide`、`/privacy`。
- **UX 三修正（已 push）**：落地页主 CTA 改为「先玩一把富豪 →」`/app/sim`（模拟做钩子挂门口）+ 次 CTA「用我的收入算账 →」`/app/designer`；sim 账单日加负担率首次解释（年账单÷现金流、>100% 断裂）；sim 顶部「从哪里开始」空态轻引导。
- **拟物衣柜 S2a（本地提交，见上表 sim-wardrobe 行）**：首批 5 件带来源衣物上架，年成本走持有摊提口径；冒烟 **224 条 FAILS 0**、web 299 单测绿、check 0/0/0、build 通过。
- **D1 读数（2026-10-10 复拉）**：裸名事件仍只有 **10-05（15）/ 10-08（26，未去重口径）**，**无 10-09/10-10 新访问日、`paywall:intent` 仍为 0**——发布素材包就绪但尚未对外发布，T2 付费墙维持暂缓；**当前全局瓶颈是真实访客与付费意愿读数，最高杠杆动作是把产品发出去**（素材包已备好）。
- **仍外部阻塞**：S2b AI 衣物图 / 商城 AI 商品插画（`OPENAI_API_KEY`）、名人原型卡（deferred #5 法务）、付费墙+支付（意愿读数 0）、品牌商标（拍板）；**低优待拍板内容项**：~~特权通道细化（任命高管/捐赠冠名，需带来源金额）~~ ✅ **2026-10-10 C-1 已完成**（CEO 任命 $16.5M/年进购物池 + 冠名 $42M 一次性价签独立展示）；~~家族传承剧本 / 剧情「真实随机」~~ ✅ **2026-10-10 C-2/C-3 已实现**（卡 B 传承剧本章节 + 剧情通道随机抽中置顶，见决策表与 C 组段）。

**2026-10-10 · C 组推进（发起人「把你能搞的按推荐的搞掉」）**：①**C-1 特权通道细化已完成**——「任命高管」是年成本（标普 500 CEO 中位总薪酬 $16.5M/年，Equilar 2025，PR Newswire 来源）→ 进购物池 `exp-hire-ceo`（购物池 14→15、自动进特权价目与负担率，「雇一个比你更贵的人」为教学点）；「捐赠冠名」是一次性承诺（Purdue 2026-10 新闻 $42M 命名商学院楼）→ 独立 `ONEOFF_PERKS` 一次性价签展示区（不进购物池/账单，一次性≠年成本口径隔离）；sim.astro 特权 section 加「一次性价签」子列表 + `sim.privOnceH` zh/en；测试 +5（ONEOFF 3 条 + 池数/穷尽性更新）、冒烟 +1 → **225 条 FAILS 0**、单测 **302** 全绿、check 0/0/0。②**C-2 家族传承剧本已实现（拍板「做」，2026-10-10）**：sim.astro 卡 B 新增 `data-legacy` 章节——三分支 SSR 并列（直接继承税单 $34M = (100M−15M)×40% 手算核对 + 付清年限 ≈4.5 年 / 信托零税单 / 慈善零税单），直接继承分支带 IRS（免税额 2026 起 $15M/人）与 LII（最高 40%）来源、全节免责「不是税务 / 法律建议」；纯函数 `legacyPlan` + 示意常量 `LEGACY_ASSUMPTIONS`（应税 $100M / 免税额 $15M / 税率 40%）进 sim-content.ts，参数显式标注教学示意、随税法年度更新；+5 单测、冒烟 +3（传承章节存在 / 税单与来源 / 卡 A 无此章节）。③**C-3 剧情「真实随机」已实现（拍板「做」，方案 B）**：剧情通道三张黑天鹅卡 SSR 全渲染 + 本次「抽中」的一张随机置顶高亮（`Math.random` 展示层随机、`plotEvents` 纯函数零改动、`data-drawn` 标记 + 「本次抽中」徽章 `sim.plotDrawn` zh/en）；冒烟 +1（恰好一张抽中）、原三卡断言不破坏。**C 组三项至此全部落地**：冒烟 **229 条 FAILS 0**、单测 **307** 全绿、check 0/0/0；代码与文档已提交（`e1c085f` feat + `25f1680` docs，未 push；本地领先 origin/dev 7 笔）。

## 待决问题

详见 `docs/technical-design.md` §12 与 `docs/PRD.md` §13。以下为**开放**项（已关闭 / 已拍板项见文末「已关闭待决（归档）」）：

2. **支付渠道**：阶段一海外（Stripe / Paddle），阶段二大陆（微信 / 支付宝）。M4 才需要，倾向 Stripe（`待定`）。**2026-10-11 前提有变**：原判据是「先攒 `paywall:intent:*` 的意愿读数再拍」，实测裸名意愿事件为 **0**（10-08 探针上线至今），而这个 0 分不出「没人来」还是「来了不想要」——采集端没有分母。所以这条现在有两种走法：**(a)** 先解决访客量，让读数有意义；**(b)** 承认支付决策与这个读数无关，直接按产品判断拍 G3/G4。**选哪条是发起人的事**，读数与它证明不了什么写在 `docs/DEPLOYMENT.md` §11
3. **仓库结构**：渐进式——M1 单仓库 + `packages/core`，小程序加入时转 pnpm workspaces（2026-10-03 建议，见 tech §11）
4. **框架终局**：维持 Astro，应用变重 / 大量客户端路由时再评估 Next.js（2026-10-03 建议，见 tech §3）
6. **富豪模拟玩法设计**：购物机制、购物车一键成目标、名人原型合规路径——**2026-10-06 M3 已开工，G4 桥口径拍板走 (a)**；名人原型合规仍待 `deferred #5` 法务复核。见 `docs/simulation-gameplay.md` §6 与 `docs/m3-task-breakdown.md`

## 相关

- 落地页仓库：`rich-sim-landing`（同级目录，独立 git 仓库）
- git 状态：见「当前状态」的现测命令；本仓库不再手工维护推送/合并节奏，`dev → main` 由 pr-helper 自动化。
- **若 `dev` 长时间没进 `main`**：优先查 pr-helper 的「合并后门禁」——它评的是上一个 PR 的 merge commit，那个提交上的红 check 不会自己变绿，会让自动创建停摆（2026-10-04 实测停摆 ≥44 分钟，靠详情页「创建 PR」按钮人工解套）。诊断全文见 pr-helper 仓库 `docs/auto-create-pr-remediation.md` 第十八节。

---

## 已关闭待决（归档）

以下为已拍板 / 已定 / 已实现的待决项，原编号保留以便追溯；详细改动日志与出处见各「已做的决策」行与对应文档。

1. ~~**托管分工**~~ **已定（2026-10-03）**：海外 MVP 应用 + 营销全 Cloudflare，Vercel 后置为触发选项，见 `docs/technical-design.md` §9
5. ~~**首个付费场景**~~ ✅ **已拍板（2026-10-11）**：首个付费场景定为 **买房 vs 租**（与理想生活设计器「居住」维度、购物车最大资产项、Persona A 痛点衔接，且静态推演成本最低）；辞职 / 生娃 / 退休后置（见 PRD §10）。**但构建暂缓**：付费墙 S4 + 支付 G3/G4 的实现按 #2 的推荐走法（a）**先解决访客量**——当前真人付费意愿读数为 0，分不出「没人来 / 不想要」，所以「先攒意愿读数再拍」这条路径空转；在真实读数为止，付费墙这片不投入构建，杠杆在分发不在功能（见「下一步」与 `docs/showcase-pitch.md`）。
7. ~~**产品形态**~~ **已定（2026-10-03）**：M1 响应式 Web → M2 PWA → 大陆微信小程序（Taro），原生 App 以触发门驱动，见 `docs/technical-design.md` §10.1
8. ~~**F5 富豪模拟的优先级与里程碑自相矛盾**~~ **已定（2026-10-05）**：维持 P0，**最小版从 M3 提到 M2**，M3 只做完整化。§8 / §12 / technical-design §架构演进 / gameplay §5.1 / deferred #6 已同步。**新的阻塞点**：F5 最小版启动前须拍 gameplay §6 的「首个剧本身份」与「六通道取舍」。详见 `docs/PRD.md` §13.7。
9. ~~**家族传承剧本 / 剧情「真实随机」（2026-10-10 新增）**~~ ✅ **2026-10-10 已拍板「做」并实现**：设计稿分别在 `simulation-gameplay.md` §4.5 / §4.6，均已上线（纯前端，见「下一步」C 组段）；参数随税法年度更新即改 `LEGACY_ASSUMPTIONS` 常量
10. ~~**`joy` / `carryingJoy` 有数据、无出口（2026-10-11 清点新增）**~~ ✅ **2026-10-17 拍板方案 (a) 轻量版并已实现**：接进商城详情卡做**相对呈现**——`joyTier`（≥4 高 / 3 中 / ≤2 低）给「买它的即时爽感」、`carryingJoyTone`（>0 轻快 / 0 平淡 / <0 负担）给「每年持有它的情绪」，**界面不显示 1–5 分数**（§5.2 伪精确禁令不变），体验类无持有行。分档纯函数在 `apps/web/src/lib/sim-content.ts`；测试 +4 钉域与边界、冒烟步骤 8.6 ① +5（**TOTAL 238 FAILS 0**）、单测 **382** 全绿（core 70 + web 312）、check 0/0/0。见决策表「待决 #10 情绪字段」行与 `simulation-gameplay.md` §5.2
11. ~~目录项 `note`（口径长文）28 条无人渲染~~ ✅ **已定性（决策 (b)，2026-10-11）**：`note` 是给维护者看的**校准/来源口径注，不进界面**——页面只渲染数字 + `source` 链接即可溯源，因此 `note` 只保留中文、**不参与 i18n、也不算漏翻**。已在 `packages/core/src/types.ts:126` 加 JSDoc 钉死这条语义、`catalog-data.ts` 文件头说明、`PRD.md` §9「残留」段改为「已定性非缺陷」。后续若要把它做成界面「口径/来源」折叠块，属新增功能、不在本次。
12. ~~结果页 CLS 0.9751 怎么销~~ ✅ **已修（PR #74，2026-10-11 合并 main）**：走方案 **(a)**——首帧前用 `is:inline` 脚本同步读本机草稿 `profile` 存否（不取值、不上传），给 `<html>` 打 `data-plan=full|empty`，CSS 据此预留计算区高度（full 1414px / empty 346px，390 宽实测；`apps/web/src/styles/global.css`）。修复后生产实测 **有草稿态 CLS 0.0091、无草稿态 0.0000**（预算 0.1），两条路径均 PASS；真人看得见的跳版也消失。成因、预留档数字、复跑方式见 `docs/DEPLOYMENT.md` §9。测量：`node scripts/measure-perf.mjs`。

### 候选一口气任务（2026-10-04 盘点，均已落地）

- **A 文档同步**（纯体力，各 ≤S）：~~① README 部署段过时~~ ✅ 4ca1bcd；~~② PRD §12 里程碑表 M1 仍标「待开发」~~ ✅ 2035316；~~③ 本表文档索引缺 DEPLOYMENT.md、文档计数过时~~ ✅ 462c23a；~~④ tech §12 残留旧托管决策（Vercel）~~ ✅ 5ea6abc；~~⑤ deferred #2 触发条件「M1 发布前」过期~~ ✅ 6c27880；~~⑥ 本表「相关」区 git 同步描述过时~~ ✅ fc2781b。
- **B 代码小功能**（各 S–M）：~~① PWA 增强（manifest + service worker，tech §10.1 定案「半天成本」）~~ ✅ 32ddb25；~~② 埋点接真实上报（现为 localStorage 队列，T13 遗留）~~ ✅ 629d53c（CF Web Analytics beacon + sendBeacon 自定义事件，均由环境变量开启，未配置零行为）；~~③ sitemap.xml + robots.txt（DEPLOYMENT.md 验证清单 #5 提到，疑未配置）~~ ✅ 584b53b；~~④ WCAG AA / 键盘可达 / 对比度检查修复（PRD §9 硬要求，M1 验收未实测）~~ ✅ 61610ad（danger token、skip link、radiogroup 语义、aria-live、44px 触摸目标、固定底条遮挡）；~~⑤ 深浅色自适应核对（PRD §9，tech §7 说沿用落地页策略，需核实）~~ ✅ 6a4115c（机制已具备：prefers-color-scheme + color-scheme + 全量 light token；仅浅色 accent 对比度 4.36→5.23 加深，双主题全部文本 token 按 WCAG 公式实测 ≥4.5:1）；~~⑥ 草稿恢复入口（方案已存 localStorage，T07，查 UI 是否有回访恢复）~~ ✅ a4dcec0（首页 client:load 岛，nextDraftStep 纯函数 + 4 测试，无草稿不渲染、SSR 空帧）。
- **C 内容**（各 M）：~~① 富豪模拟玩法细节整批（购物目录数值 / 爽痛比例 / 断裂阈值 / 账单日参数 / 首批原型卡 / 一键成目标入 PRD §7.2，deferred #6；名人原型合规除外）~~ ✅ f725218（simulation-gameplay v0.2：账单日 6 个建议默认、现金流负担率公式与阈值、爽痛 1:1、两张虚构原型卡、一键成目标入 PRD §7.2/F5；剩余为 M3 前拍板项，见 gameplay §6）；~~② Catalog 21 项「待校准」数值补公开来源（deferred #1）~~ ✅ 26b4f4b（盘点所写「21 项」实为 **20 项**；23 项现已全部附可查证来源：BLS CE 2024 / AAA / KFF / NAIS / Child Care Aware / Allianz / Zillow，富豪极端档为行业估算；统一为实际自付现金口径，移除设计器 mock、catalog 改必传，测试增至 10 条；deferred #1 的 USD 部分闭环）；~~③ PRD §2.3 市场时机论证补全（需外部检索，带来源）~~ ✅ 38eb2df（Deloitte / PwC / 美联储 SHED / TIAA-GFLEC 四来源，deferred #8 市场时机部分闭环）。
- **需拍板后才能动**：~~D1–D5~~ **2026-10-05 已整包确认**（见「已做的决策」与 `docs/m2-decisions.md`）。当前真正待拍的只剩：`deferred #5` 法务与 publicity rights 复核（M3 原型卡上线前）、`#3` 付费墙与 `#7` 支付渠道（D5 押后，等付费意愿读数）、品牌视觉 / 商标（deferred #2 剩余部分）。
  - ~~**F2 逐项支出（PRD §8 明写、当前未实现）——我先前把它列进「不需拍板」的 B 组，是错的，已移出**：`Profile.expense` 是**单个数字**（`packages/core/src/types.ts:27`），而 `types.ts` 与 `draft.ts` 都是冻结契约（`CONVENTIONS.md`：改契约 = 过闸门）。两条路必须选一条：**(a)** 展示层拆解 + 独立 localStorage key、引擎不读——零契约改动，但「精细模型」只是看起来精细，不影响测算，**有误导用户以为它参与计算的风险**；**(b)** 扩 `Profile` 让逐项支出真正进引擎——要过契约闸门，且牵动 `project` / `gap` / `buildMilestones` 口径与 `assumptionsVersion`~~ ✅ **2026-10-08 发起人拍板走 (b) 并已实现**：`expenseBreakdown?` 四类月口径 + `profileMonthlyExpense` 取数 + 财务页「高级：拆开填」默认收起 + 切币种逐项换算保留；测试 core 65 / web 218 全绿。见「已做的决策」F2 行与 PRD §8。
