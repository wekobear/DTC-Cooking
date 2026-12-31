# DTC-Cooking

**独立站实践流程与脱敏案例索引**

这里收录我在独立站项目中实际用过的工作流程。每条流程都从一个具体问题出发，说明手上要有什么、怎么做、最后怎么验收。遇到需要取舍的地方，我会在[脱敏案例](cases/README.md)里记录当时的判断和结果。

## 流程索引

按工作阶段归类，覆盖前期准备、市场调研、产品定位、建站、上市和复盘。目录只列已有内容的流程。

| 阶段 | 流程 | 适合什么时候用 | 可以拿到什么 |
| --- | --- | --- | --- |
| 市场调研与复盘 | [竞品商品页监控流程](https://github.com/wekobear/pdp-monitor) | 想知道竞品改了价格、优惠、功能还是购买交互 | 手机与桌面端的前后截图、价格历史和逐轮变化记录 |
| 建站与复盘 | [独立站页面优化流程](https://github.com/wekobear/DTC-Page-Optimization) | 想知道顾客在哪一步难以选购或下单，要决定先改什么 | 有证据的优先级、页面改法和验收步骤 |

### 竞品商品页监控流程

先固定商品规格，分别在手机和桌面端记录默认状态与操作后的页面。首轮建立基线，后续只比较相同规格、视口和展示状态下的有效记录。

例如，切换到升级套餐后价格变高，只能说明套餐有差价。要判断单机是否涨价，需要对照前后两轮选中同一款单机时的标价。

| 现在要解决的问题 | 直接打开 |
| --- | --- |
| 这一轮哪些价格、优惠或购买操作变了？ | [查看监控看板](https://wekobear.github.io/pdp-monitor/) |
| 从采集到归档怎么走，哪些截图能作为变化证据？ | [流程图](https://github.com/wekobear/pdp-monitor/blob/main/manual/workflow.png) · [操作手册](https://github.com/wekobear/pdp-monitor/blob/main/manual/SOP.md) |
| 怎样配置定期监控，或临时加采一轮？ | [执行指令](https://github.com/wekobear/pdp-monitor/blob/main/AI_START.md) |
| 如何核对 Amazon 和 Walmart 的同款报价？ | [手动截图与读图说明](https://github.com/wekobear/pdp-monitor/blob/main/manual/visitor-check.md) |

官网记录公开标价，结账实付价需另行核实。Amazon 和 Walmart 只采用当轮手动提供的截图，缺图不填报价，缺少可比记录不判断涨跌。

### 独立站页面优化流程

从一条购买路径开始。选一个入口、一款商品和一个具体动作，跟着顾客走一遍，再决定要不要改页面。

| 现在要解决的问题 | 直接打开 |
| --- | --- |
| 只有网址或截图，先看哪里？ | [快速审核](https://github.com/wekobear/DTC-Page-Optimization/blob/main/dtc-cooking/references/quick-audit-zh.md) |
| 有流量、加购和订单数据，哪些可以放在一起比较？ | [转化诊断方法](https://github.com/wekobear/DTC-Page-Optimization/blob/main/dtc-cooking/references/conversion-methodology-zh.md) |
| 确定要改了，怎样把问题讲清楚并交给设计和开发？ | [页面改进说明书模板](https://github.com/wekobear/DTC-Page-Optimization/blob/main/dtc-cooking/references/report-template-zh.md) |
| 改完后，怎样确认手机端能买、线上版本正确？ | [实施与验收流程](https://github.com/wekobear/DTC-Page-Optimization/blob/main/dtc-cooking/references/workflow-execution.md) |

[查看完整流程](https://github.com/wekobear/DTC-Page-Optimization/blob/main/docs/workflow.md) · [下载公开版 Skill](https://github.com/wekobear/DTC-Page-Optimization/releases/latest)

公开版 v0.3.2 保留原调用名 `$dtc-cooking`。安装包和版本记录由对应的流程仓库维护。

## 跨境工具矩阵索引

这里按跨境业务环节收录了 10 个独立公开仓库，包括 1 个导航门户和 9 个工作台。各工具支持的数据导入、保存、导出与跨工具联动方式详见对应仓库的使用说明。

| 阶段 | 工具仓库 | 适合什么时候用 | 可以拿到什么 |
| --- | --- | --- | --- |
| 总入口与导览 | [独立站与跨境工具导航门户](https://github.com/wekobear/dtc-nav-hub) | 想在一个总入口串起全部工作台和常用跨境导航站 | 9 合 1 工作台矩阵、4 条业务闭环导览、实时在线状态自检与 67 站目录 |
| 节点与备货规划 | [季序｜2027 北美营销日历](https://github.com/wekobear/dtc-seasonmap) | 想提前排全年大促节奏、核对北美 23 国节日并倒推筹备期 | 23 国 149 个公共节点、示例排期与提前筹备期开关、离线可用的静态日历 |
| 前期选品立项 | [跨境选品分析评分卡](https://github.com/wekobear/dtc-product-scorecard) | 要比较多个候选品、算净利红线并决定优先立项哪一款 | 五维动态权重评分、零净利否决、目标净利率反推器、A4 立项评审单与下游参数接力 |
| 利润与投放止损 | [跨境广告费占比测算台](https://github.com/wekobear/dtc-ad-ratio) | 要按多口径核对广告费占比、定盈亏红线或测汇率波动 | TACOS/ACOS/实付/标价四口径、5×5 灵敏度矩阵、7 币种可编辑汇率与 A4 止损简报 |
| 销量与库存预警 | [跨境商品销量与库存预警台](https://github.com/wekobear/dtc-inventory-alert) | 要看各仓可售天数（DOS）、防断货或在途补货排期 | 三口径销量预测、断货/补货/滞销分层、未来 60 天断货与在途救场时间线与 A4 采购单 |
| 投放素材策划 | [跨境 AI 投放素材策划工坊](https://github.com/wekobear/dtc-creative-studio) | 要快速出多市场短视频脚本分镜、图文卡片与英文生图提示词 | 5 市场双语分镜、合规体检、4 画幅实时 SVG 与 2× PNG 下载及生图 Prompt |
| 素材质检与汰换 | [跨境投放素材判断台](https://github.com/wekobear/dtc-creative-judge) | 投前要防合规踩雷、投后要快速决定哪些素材放量或关停 | 投前 5 维质检（合规一票否决）、投后四象限汰换、A/B 对比、批量打标与 A4 周会简报 |
| 流量与归因诊断 | [跨境多渠道流量分析台](https://github.com/wekobear/dtc-traffic-funnel) | 要查各渠道在哪一步掉量、对比末次归因 ROAS 与首次、线性归因的估算值 | 末次/首次/线性三归因、全漏斗掉量诊断、2–3 渠道并排对比、增长模拟与 A4 周报 |
| 大促活动复盘 | [跨境运营活动复盘台](https://github.com/wekobear/dtc-campaign-retro) | 大促结束后要对照目标做复盘、沉淀踩坑与跨部门待办 | 目标与实际达成对比、亮点与待办跟踪、按 2027 季序节点预填复盘单与 A4 简报 |
| 达人团队协作 | [TikTok 电商团队合作管理系统](https://github.com/wekobear/dtc-tiktok-collab) | 团队需要本地轻量化管达人建联、寄样进度与权限隔离 | 本地 SQLite 权限隔离、并发冲突保护、本机体验角色与 A4 周报打印 |

以上工具的源码、测试记录与本地运行说明均由各自独立仓库维护。

## 脱敏案例

[浏览案例与记录方式](cases/README.md)

每个案例都会关联对应流程，保留问题、证据、取舍和验证结果。只完成了页面验收的案例，会注明转化效果尚未验证。
