---
name: a-share-technical-analysis
description: >
  当用户要求计算或比较 MA/EMA、分析板块均线位置、缠论结构与回测、测算波段回撤时使用。
  单独判断日线高低点结构与周线共振时使用 trend-structure-tracker。产业趋势研究不触发。
version: 1.1.0
references:
  - sector-ma-table.md: 板块均线位置表（WuChuan Style）— 跨板块多周期趋势对比，Wind MCP 自动生成
  - ema-quick-reference.md: EMA vs SMA 对比、参数表、实战解读要点
  - chanlun-engine-comparison.md: 缠论算法差异与历史改进记录
  - semiconductor-drawdown-profile.md: 2026 年 7 月样本
  - technical-workflows.md: 操作、依赖与交付约定
metadata:
  author: starsmith
  hermes:
    tags: [a-share, technical-analysis, ema, ma, python, plotly]
    category: data-science
    requires_toolsets: [terminal]
allowed-tools: Bash(python3:*) Read Write
---

# A股技术分析工具箱

我当前的指令优先于 skill 里的指令，但不得突破平台安全、权限和业务数据约束。
仅加载匹配任务的章节。先核实数据截止日、标的、周期、复权口径和可用工具。不得静默缩短样本或替换数据源。

- 计算均线与交叉信号时看 [EMA 参数](references/ema-quick-reference.md)。
- 比较板块均线时看 [板块表](references/sector-ma-table.md)，保留七档状态及轮动接口。
- 做缠论引擎比较时看 [历史对比](references/chanlun-engine-comparison.md)，现状以目标版本源码为准。
- 需要命令、成本、文件名、交付方式或回撤方法时看 [工作说明](references/technical-workflows.md) 的对应章节。
- 回撤计算入口为 scripts/drawdown_analysis.py。现有批处理缺省截止 2026-07-15，不能表示最新行情。历史比较可查 [半导体样本](references/semiconductor-drawdown-profile.md)。

输出遵守各工具的文件名和字段约定。未实际生成的文件不得报为已生成，信号可用时间不得早于确认数据可得时间。
