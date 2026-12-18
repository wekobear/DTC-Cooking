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

## 脱敏案例

[浏览案例与记录方式](cases/README.md)

每个案例都会关联对应流程，保留问题、证据、取舍和验证结果。只完成了页面验收的案例，会注明转化效果尚未验证。
