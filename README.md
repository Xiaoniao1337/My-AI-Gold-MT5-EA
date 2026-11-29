# My AI Gold v1.82 (MT5) — Architecture Review, `.MQ5` Source Notes & `XAUUSD` Set Presets

> **Documentation & Downloads:** [Full .MQ5 Source Architecture & Specs (EN)](https://unex45.com/en/mql5/170-my-ai-gold-mt5-source-code/) · [中文完整 .MQ5 源码解析与文档](https://unex45.com/mql5/170-my-ai-gold-mt5-source-code/) · [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/78/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/78/)

![My AI Gold MT5 Cover](https://unex45.com/wp-content/uploads/2026/11/unex45-hd-cover-194000.jpg)

## 1. Executive Summary

**My AI Gold** (`v1.82`) is a **MT5 Expert Advisor (EA)** engineered for `XAUUSD` on the `H1` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/MyAIGoldMT5EARiskGuard.mqh`](include/MyAIGoldMT5EARiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/My-AI-Gold-MT5-EA_RawSpread_H1.set`](presets/My-AI-Gold-MT5-EA_RawSpread_H1.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | My AI Gold (My AI Gold) |
| **Category** | MT5 Expert Advisor (EA) / 自动交易策略 (EA) |
| **Version** | `v1.82` |
| **Recommended Symbols** | `XAUUSD` |
| **Primary Timeframe** | `H1` |
| **Original Author** | Vitalii Kosov (Rating ★ 4.93) |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/mql5/170-my-ai-gold-mt5-source-code/](https://unex45.com/en/mql5/170-my-ai-gold-mt5-source-code/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/78/](https://unex45.com/en/resource/78/) |

## 2. Strategy Architecture & Execution Logic (English)

### 核心策略与算法拆解

My AI Gold 的核心不是传统的指标组合，而是一套**定制神经网络模式识别引擎**。作者基于 GitHub 上成熟的开源机器学习框架进行二次架构改造，把黄金 H1 周期上的价格序列、波动率结构与阶段性趋势特征输入模型，由模型输出方向性信号，再由独立的执行层把信号翻译成带固定止损/止盈的挂单或市价单。

需要特别澄清的是它的定位：**这不是剥头皮系统**。SL 与 TP 的距离相对较宽，目标是捕捉 H1 级别的一段趋势，因此单笔盈利期望来自 1:2 的风险回报结构，而不是靠超高胜率堆砌。这一点对实盘极其重要——它意味着系统允许连续亏损，也意味着它**不会每个月都盈利**，评估窗口应以 3–4 个月为合理单位。

- 信号层：神经网络对 XAUUSD H1 特征做模式分类，输出方向与置信度。

- 执行层：每笔交易强制附带 Stop Loss 与 Take Profit，无补仓、无加仓摊平。

- 仓位层：按用户选择的风险等级换算手数，与账户净值挂钩。

### 实盘运行条件与参数建议

官方设计周期为 **H1**，品种锁定 **XAUUSD**。参数已内嵌默认值，加载后只需选择风险档位即可运行，属于即装即用型。资金门槛方面：

- 正常风险：建议最低 **1,000 美元**；

- 低风险保守运行：建议 **2,000 美元**以上；

- 500 美元级别：已属高风险；

- 200–300 美元：属于极度激进，接近投机，不建议作为长期配置。

点差方面，由于 SL/TP 距离较大，系统对点差并不敏感，但更低的点差仍能提升净收益，因此 **RAW Spread / ECN 账户**更优。执行速度与经纪商类型不构成硬性依赖，普通账户也能稳定运行。建议使用 VPS，避免 H1 信号在关键收盘时段因断线漏单。

### 风控机制与 Prop Firm 适配评估

风控是这个产品最值得强调的部分：**无马丁、无网格、无均价摊平**。每一笔订单都有硬止损，最大单笔亏损在开仓瞬间即被锁定，这对自营交易公司（Prop Firm）的日内与总回撤规则极为友好。系统本身就是按 FTMO 及同类公司的挑战规则与账户扩展逻辑设计，1:2 的风险回报比让它在不依赖极高胜率的前提下具备长期正期望的可能。

但必须客观提示：硬止损不等于低回撤。连续多笔止损叠加时，账户仍会出现明显回撤，这也是为什么官方反复强调不要用 200–300 美元去跑“正常风险”。对于 FTMO 类挑战，建议把风险档位调低一档，把单笔风险控制在账户的 0.5%–1%，为连亏段留出缓冲。

### 版本交付优势与安装指引

MQL5 市场版本是编译后的 **.ex5**，无法查看逻辑、无法调整内部参数，且绑定账号激活数量。本站交付的是 **1:1 完整可读可编译 .mq5 源码（v1.82）**，无账号限制：你可以审阅神经网络调用与订单管理代码、按自己的经纪商微调参数、在多个账户与 VPS 上无限制部署，也便于二次开发与长期维护。

安装步骤：将 .mq5 放入 MQL5/Experts 目录 → MetaEditor 编译 → 挂载到 XAUUSD H1 图表 → 允许算法交易 → 选择风险等级 → 确认日志无报错。首次运行建议先在模拟盘观察 2–4 周，核对下单手数、止损距离与滑点表现，再切换到实盘。

## 3. Strategy Tester Charts & Live Execution Snapshots

![My AI Gold Backtest & Signal Chart #1](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-194000-1-5396e372.png)

![My AI Gold Backtest & Signal Chart #2](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-194000-2-fd5477ed.png)

![My AI Gold Backtest & Signal Chart #3](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-194000-3-e256f54d.png)

![My AI Gold Backtest & Signal Chart #4](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-194000-4-b7c58daa.png)

## 4. Technical FAQ (English)

**Q: What is the difference between MQL5 Market ($899.95) and UNEX45 My AI Gold full source code (UNEX45 source edition)?**  
MQL5 Market sells a locked compiled .ex5 binary limited to fixed activations. UNEX45 delivers the complete, readable, compilable 1:1 .mq5 source code with zero account locks and full freedom to customize or compile in MetaEditor.

**Q: Can I run My AI Gold on unlimited live accounts and Prop Firm challenges?**  
Yes. Because you own the unrestricted .mq5 source code, there are no account number limits, DLL dependencies, or expiration locks—suitable for personal live accounts and Prop Firm evaluations.

**Q: What symbols, timeframe, and account type are recommended for My AI Gold?**  
Recommended trading symbol is XAUUSD on H1 with a low-spread Raw/ECN broker and continuous VPS uptime.

**Q: How do I receive future version updates after buying?**  
Every purchase is permanently bound to your UNEX45 account. Whenever we upload an updated version of My AI Gold, download the latest source package free inside Account → My Orders.

---

## 5. 中文策略架构深度解析（My AI Gold v1.82）

### 核心策略与算法拆解

My AI Gold 的核心不是传统的指标组合，而是一套**定制神经网络模式识别引擎**。作者基于 GitHub 上成熟的开源机器学习框架进行二次架构改造，把黄金 H1 周期上的价格序列、波动率结构与阶段性趋势特征输入模型，由模型输出方向性信号，再由独立的执行层把信号翻译成带固定止损/止盈的挂单或市价单。

需要特别澄清的是它的定位：**这不是剥头皮系统**。SL 与 TP 的距离相对较宽，目标是捕捉 H1 级别的一段趋势，因此单笔盈利期望来自 1:2 的风险回报结构，而不是靠超高胜率堆砌。这一点对实盘极其重要——它意味着系统允许连续亏损，也意味着它**不会每个月都盈利**，评估窗口应以 3–4 个月为合理单位。

- 信号层：神经网络对 XAUUSD H1 特征做模式分类，输出方向与置信度。

- 执行层：每笔交易强制附带 Stop Loss 与 Take Profit，无补仓、无加仓摊平。

- 仓位层：按用户选择的风险等级换算手数，与账户净值挂钩。

### 实盘运行条件与参数建议

官方设计周期为 **H1**，品种锁定 **XAUUSD**。参数已内嵌默认值，加载后只需选择风险档位即可运行，属于即装即用型。资金门槛方面：

- 正常风险：建议最低 **1,000 美元**；

- 低风险保守运行：建议 **2,000 美元**以上；

- 500 美元级别：已属高风险；

- 200–300 美元：属于极度激进，接近投机，不建议作为长期配置。

点差方面，由于 SL/TP 距离较大，系统对点差并不敏感，但更低的点差仍能提升净收益，因此 **RAW Spread / ECN 账户**更优。执行速度与经纪商类型不构成硬性依赖，普通账户也能稳定运行。建议使用 VPS，避免 H1 信号在关键收盘时段因断线漏单。

### 风控机制与 Prop Firm 适配评估

风控是这个产品最值得强调的部分：**无马丁、无网格、无均价摊平**。每一笔订单都有硬止损，最大单笔亏损在开仓瞬间即被锁定，这对自营交易公司（Prop Firm）的日内与总回撤规则极为友好。系统本身就是按 FTMO 及同类公司的挑战规则与账户扩展逻辑设计，1:2 的风险回报比让它在不依赖极高胜率的前提下具备长期正期望的可能。

但必须客观提示：硬止损不等于低回撤。连续多笔止损叠加时，账户仍会出现明显回撤，这也是为什么官方反复强调不要用 200–300 美元去跑“正常风险”。对于 FTMO 类挑战，建议把风险档位调低一档，把单笔风险控制在账户的 0.5%–1%，为连亏段留出缓冲。

### 版本交付优势与安装指引

MQL5 市场版本是编译后的 **.ex5**，无法查看逻辑、无法调整内部参数，且绑定账号激活数量。本站交付的是 **1:1 完整可读可编译 .mq5 源码（v1.82）**，无账号限制：你可以审阅神经网络调用与订单管理代码、按自己的经纪商微调参数、在多个账户与 VPS 上无限制部署，也便于二次开发与长期维护。

安装步骤：将 .mq5 放入 MQL5/Experts 目录 → MetaEditor 编译 → 挂载到 XAUUSD H1 图表 → 允许算法交易 → 选择风险等级 → 确认日志无报错。首次运行建议先在模拟盘观察 2–4 周，核对下单手数、止损距离与滑点表现，再切换到实盘。

### 常见问题解答（FAQ）

**问：My AI Gold 是马丁格尔或网格策略吗？**  
答：不是。系统明确不使用马丁、网格与均价摊平，每笔订单开仓即附带硬 Stop Loss 和 Take Profit，单笔最大亏损在开仓瞬间锁定，风险结构透明。

**问：My AI Gold 适合 FTMO 等 Prop Firm 挑战吗？**  
答：系统按 FTMO 及同类自营公司规则设计，1:2 风险回报比、无加仓摊平，对回撤规则友好。建议挑战时把风险档调低，单笔风险控制在 0.5%–1%，为连亏段留缓冲。

**问：最低入金多少才能正常跑 My AI Gold？**  
答：官方建议正常风险最低 1,000 美元，保守低风险建议 2,000 美元以上。500 美元已属高风险，200–300 美元为极度激进，接近投机，不建议长期使用。

**问：My AI Gold 对经纪商点差和执行速度敏感吗？**  
答：不高度敏感。因 SL/TP 距离较宽且非剥头皮，普通账户可稳定运行；但更低点差能提升净收益，推荐 RAW Spread 或 ECN 账户，并配合 VPS 防止漏单。

**问：为什么 My AI Gold 不能保证每月盈利？**  
答：它靠 1:2 风险回报比获取长期期望，而非超高胜率，因此必然存在连续止损月份。官方建议以 3–4 个月为评估周期，短期单月亏损属正常波动范围。

**问：本站源码版和 MQL5 市场编译版有什么区别？**  
答：市场版是 .ex5 编译文件，无法查看逻辑、参数受限且绑定激活账号；本站交付 1:1 可编译 .mq5 源码，无账号限制，可审阅代码、自行调参、多账户部署。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/MyAIGoldMT5EARiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/My-AI-Gold-MT5-EA_RawSpread_H1.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
3. **Full 1:1 Compilable `.MQ5` Source Code & Updates**: [https://unex45.com/en/mql5/170-my-ai-gold-mt5-source-code/](https://unex45.com/en/mql5/170-my-ai-gold-mt5-source-code/) · [中文通道](https://unex45.com/mql5/170-my-ai-gold-mt5-source-code/)
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/78/](https://unex45.com/en/resource/78/) · [中文免费下载](https://unex45.com/resource/78/)

## 7. Related MetaTrader 5 Quant Repositories

- [Scraper Gold (MT5 v3.80)](https://github.com/Xiaoniao1337/Scraper-Gold-MT5-EA)
- [Quantum Titan MT5 (MT5 v3.4)](https://github.com/Xiaoniao1337/Quantum-Titan-MT5-EA)
- [The Range Reaper (MT5 v1.2)](https://github.com/Xiaoniao1337/The-Range-Reaper-MT5-EA)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
