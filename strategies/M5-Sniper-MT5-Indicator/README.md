# M5 Sniper v1.16 (MT5) — Architecture Review, `.MQ5` Source Notes & `XAUUSD / 主流品种` Set Presets

> **Documentation & Downloads:** [Full .MQ5 Source Architecture & Specs (EN)](https://unex45.com/en/mql5/199-m5-sniper-mt5-source-code/) · [中文完整 .MQ5 源码解析与文档](https://unex45.com/mql5/199-m5-sniper-mt5-source-code/) · [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/198/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/198/)

![M5 Sniper MT5 Cover](https://unex45.com/wp-content/uploads/2026/11/unex45-hd-cover-199689.jpg)

## 1. Executive Summary

**M5 Sniper** (`v1.16`) is a **MT5 Custom Indicator** engineered for `XAUUSD / 主流品种` on the `M5` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/M5SniperMT5IndicatorRiskGuard.mqh`](include/M5SniperMT5IndicatorRiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/M5-Sniper-MT5-Indicator_RawSpread_M5.set`](presets/M5-Sniper-MT5-Indicator_RawSpread_M5.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | M5 Sniper (M5 Sniper) |
| **Category** | MT5 Custom Indicator / 自定义信号指标 |
| **Version** | `v1.16` |
| **Recommended Symbols** | `XAUUSD / 主流品种` |
| **Primary Timeframe** | `M5` |
| **Original Author** | MeanFX (Rating ★ 5) |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/mql5/199-m5-sniper-mt5-source-code/](https://unex45.com/en/mql5/199-m5-sniper-mt5-source-code/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/198/](https://unex45.com/en/resource/198/) |

## 2. Strategy Architecture & Execution Logic (English)

### 核心策略与算法拆解

M5 Sniper 并非简单的均线交叉或振荡器组合，其核心在于**多重共振分形动量框架**。该框架首先识别更高时间周期（如H1/H4）的结构性枢轴点，确定市场的主要偏向；随后在M5图表上，通过专有的波动率过滤器（基于真实波幅True Range）对盘中价格波动进行标准化处理，仅当结构偏向与短期动量状态一致时，才确认入场信号。这种双层共识机制有效抑制了低概率的交易形态，确保每个信号都经过严格验证。

指标采用**分层利润提取架构**，算法动态计算四个止盈阈值。当价格达到第一阈值时，自动将止损移至保本位置，锁定利润；后续阈值允许部分平仓，而完整仓位可持有至最大目标。所有TP/SL水平均根据实时市场波动率调整，而非固定点数，从而适应不同市场环境。

### 实盘运行条件与参数建议

M5 Sniper 专为**XAUUSD（黄金）M5周期**优化，同时兼容主流外汇对与指数。建议使用**ECN账户**，点差低于1.5点（黄金点差低于20美分），以确保信号触发时的滑点控制。指标每天在每个交易品种上产生1-8笔信号，平均胜率约75%，信号比率（平均盈利/平均亏损）不低于1.1。用户无需复杂设置，仅需将指标拖入图表，并启用弹窗、Push通知或邮件警报即可。对于Push通知，需在MT5桌面端“工具 > 选项 > 通知”中启用，并与手机端MT5应用关联。

尽管指标几乎适用于所有资产，但作者强调**专注单一时间周期**以获取稳定统计优势。建议首次使用时，在模拟账户中观察至少两周，熟悉信号频率与TP/SL行为。

### 风控机制与Prop Firm适配评估

M5 Sniper 内置**自适应风险管理**：每笔交易的止损水平由波动率过滤器动态生成，避免固定止损在剧烈波动中被轻易触发。保本机制在第一目标达成后自动激活，将反转风险转化为已锁定收益。此外，双层方向共识过滤器大幅减少了低质量交易，从而降低连续亏损概率。

对于Prop Firm（自营交易公司）交易者，该指标的特性极具吸引力：**高胜率、低回撤、每日有限交易次数**，且不涉及马丁格尔或网格等高风险策略。信号100%不重绘、不滞后，所有历史信号均为已确认状态，便于回溯测试与绩效验证。然而，请注意Prop Firm通常对最大回撤和单日亏损有严格限制，建议结合自身资金管理规则，将单笔风险控制在0.5%-1%以内。

### 版本交付优势与安装指引

您将获得**完整的MQ5源码文件**，无任何账号或交易品种限制，可自行编译、修改或二次开发。相比MQL5市场仅提供编译版（.ex5），源码交付让您完全掌控指标逻辑，并可根据需要调整参数或集成至自有EA。此外，购买后还可获得作者提供的**自动化EA奖励**（需向作者发送消息获取），该EA可基于指标信号自动执行交易，进一步提升效率。

安装步骤：将.mq5文件放入MT5数据文件夹的“MQL5/Indicators”目录，在MetaEditor中编译（F7），然后在导航器中双击加载至图表。确保启用“允许实时更新”选项，并检查警报设置。首次使用前，请务必在模拟账户中测试，以验证与您的经纪商环境的兼容性。

## 3. Strategy Tester Charts & Live Execution Snapshots

![M5 Sniper Backtest & Signal Chart #1](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199689-1-938f25f9.jpg)

![M5 Sniper Backtest & Signal Chart #2](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199689-2-911253c0.jpg)

![M5 Sniper Backtest & Signal Chart #3](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199689-3-9d08b0d3.png)

![M5 Sniper Backtest & Signal Chart #4](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199689-4-4e5a6f86.png)

## 4. Technical FAQ (English)

**Q: What is the difference between MQL5 Market ($40) and UNEX45 M5 Sniper full source code (UNEX45 source edition)?**  
MQL5 Market sells a locked compiled .ex5 binary limited to fixed activations. UNEX45 delivers the complete, readable, compilable 1:1 .mq5 source code with zero account locks and full freedom to customize or compile in MetaEditor.

**Q: Can I run M5 Sniper on unlimited live accounts and Prop Firm challenges?**  
Yes. Because you own the unrestricted .mq5 source code, there are no account number limits, DLL dependencies, or expiration locks—suitable for personal live accounts and Prop Firm evaluations.

**Q: What symbols, timeframe, and account type are recommended for M5 Sniper?**  
Recommended trading symbol is XAUUSD / 主流品种 on M5 with a low-spread Raw/ECN broker and continuous VPS uptime.

**Q: How do I receive future version updates after buying?**  
Every purchase is permanently bound to your UNEX45 account. Whenever we upload an updated version of M5 Sniper, download the latest source package free inside Account → My Orders.

---

## 5. 中文策略架构深度解析（M5 Sniper v1.16）

### 核心策略与算法拆解

M5 Sniper 并非简单的均线交叉或振荡器组合，其核心在于**多重共振分形动量框架**。该框架首先识别更高时间周期（如H1/H4）的结构性枢轴点，确定市场的主要偏向；随后在M5图表上，通过专有的波动率过滤器（基于真实波幅True Range）对盘中价格波动进行标准化处理，仅当结构偏向与短期动量状态一致时，才确认入场信号。这种双层共识机制有效抑制了低概率的交易形态，确保每个信号都经过严格验证。

指标采用**分层利润提取架构**，算法动态计算四个止盈阈值。当价格达到第一阈值时，自动将止损移至保本位置，锁定利润；后续阈值允许部分平仓，而完整仓位可持有至最大目标。所有TP/SL水平均根据实时市场波动率调整，而非固定点数，从而适应不同市场环境。

### 实盘运行条件与参数建议

M5 Sniper 专为**XAUUSD（黄金）M5周期**优化，同时兼容主流外汇对与指数。建议使用**ECN账户**，点差低于1.5点（黄金点差低于20美分），以确保信号触发时的滑点控制。指标每天在每个交易品种上产生1-8笔信号，平均胜率约75%，信号比率（平均盈利/平均亏损）不低于1.1。用户无需复杂设置，仅需将指标拖入图表，并启用弹窗、Push通知或邮件警报即可。对于Push通知，需在MT5桌面端“工具 > 选项 > 通知”中启用，并与手机端MT5应用关联。

尽管指标几乎适用于所有资产，但作者强调**专注单一时间周期**以获取稳定统计优势。建议首次使用时，在模拟账户中观察至少两周，熟悉信号频率与TP/SL行为。

### 风控机制与Prop Firm适配评估

M5 Sniper 内置**自适应风险管理**：每笔交易的止损水平由波动率过滤器动态生成，避免固定止损在剧烈波动中被轻易触发。保本机制在第一目标达成后自动激活，将反转风险转化为已锁定收益。此外，双层方向共识过滤器大幅减少了低质量交易，从而降低连续亏损概率。

对于Prop Firm（自营交易公司）交易者，该指标的特性极具吸引力：**高胜率、低回撤、每日有限交易次数**，且不涉及马丁格尔或网格等高风险策略。信号100%不重绘、不滞后，所有历史信号均为已确认状态，便于回溯测试与绩效验证。然而，请注意Prop Firm通常对最大回撤和单日亏损有严格限制，建议结合自身资金管理规则，将单笔风险控制在0.5%-1%以内。

### 版本交付优势与安装指引

您将获得**完整的MQ5源码文件**，无任何账号或交易品种限制，可自行编译、修改或二次开发。相比MQL5市场仅提供编译版（.ex5），源码交付让您完全掌控指标逻辑，并可根据需要调整参数或集成至自有EA。此外，购买后还可获得作者提供的**自动化EA奖励**（需向作者发送消息获取），该EA可基于指标信号自动执行交易，进一步提升效率。

安装步骤：将.mq5文件放入MT5数据文件夹的“MQL5/Indicators”目录，在MetaEditor中编译（F7），然后在导航器中双击加载至图表。确保启用“允许实时更新”选项，并检查警报设置。首次使用前，请务必在模拟账户中测试，以验证与您的经纪商环境的兼容性。

### 常见问题解答（FAQ）

**问：M5 Sniper 是马丁格尔或网格策略吗？**  
答：不是。M5 Sniper 是基于分形动量与波动率过滤的趋势跟踪指标，每笔交易独立设置自适应止损止盈，不涉及加仓、网格或马丁格尔等高风险资金管理方式。

**问：该指标适合 Prop Firm（自营交易公司）考核吗？**  
答：适合。其高胜率、低回撤、每日有限交易次数以及不重绘的特性，与Prop Firm的风控要求高度契合。但建议将单笔风险控制在0.5%-1%，并严格遵守自营公司的回撤规则。

**问：M5 Sniper 支持哪些交易品种和周期？**  
答：专为XAUUSD M5周期优化，同时兼容主流外汇对、指数等。作者建议专注单一品种与周期以获取稳定统计优势，避免多品种分散精力。

**问：信号会重绘或滞后吗？**  
答：不会。指标100%不重绘、不滞后，所有买卖信号均在K线收盘后确认，历史信号固定不变，便于回溯测试与实时交易。

**问：最低需要多少资金才能运行？**  
答：指标本身不限制资金，但建议账户净值不低于500美元，以便在合理风险下（如1%单笔风险）执行交易。对于Prop Firm考核，请根据其最低资金要求操作。

**问：对经纪商点差和账户类型有要求吗？**  
答：建议使用ECN账户，黄金点差低于20美分（1.5点），以减少滑点影响。标准账户亦可运行，但点差较高可能影响信号触发精度。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/M5SniperMT5IndicatorRiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/M5-Sniper-MT5-Indicator_RawSpread_M5.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
3. **Full 1:1 Compilable `.MQ5` Source Code & Updates**: [https://unex45.com/en/mql5/199-m5-sniper-mt5-source-code/](https://unex45.com/en/mql5/199-m5-sniper-mt5-source-code/) · [中文通道](https://unex45.com/mql5/199-m5-sniper-mt5-source-code/)
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/198/](https://unex45.com/en/resource/198/) · [中文免费下载](https://unex45.com/resource/198/)

## 7. Related MetaTrader 5 Quant Repositories

- [My AI Gold (MT5 v1.82)](https://github.com/Xiaoniao1337/My-AI-Gold-MT5-EA)
- [Hedgehog MT5 (MT5 v1.00)](https://github.com/Xiaoniao1337/Hedgehog-MT5-EA)
- [Scraper Gold (MT5 v3.80)](https://github.com/Xiaoniao1337/Scraper-Gold-MT5-EA)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
