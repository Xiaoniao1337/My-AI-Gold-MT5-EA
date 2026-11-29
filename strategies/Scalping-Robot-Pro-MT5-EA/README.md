# Scalping Robot Pro MT5 v7.2 (MT5) — Architecture Review, `.MQ5` Source Notes & `XAUUSD` Set Presets

> **Documentation & Downloads:** [Full .MQ5 Source Architecture & Specs (EN)](https://unex45.com/en/mql5/196-scalping-robot-pro-mt5-source-code/) · [中文完整 .MQ5 源码解析与文档](https://unex45.com/mql5/196-scalping-robot-pro-mt5-source-code/) · [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/195/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/195/)

![Scalping Robot Pro MT5 MT5 Cover](https://unex45.com/wp-content/uploads/2026/11/unex45-hd-cover-149463.jpg)

## 1. Executive Summary

**Scalping Robot Pro MT5** (`v7.2`) is a **MT5 Expert Advisor (EA)** engineered for `XAUUSD` on the `M1` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/ScalpingRobotProMT5EARiskGuard.mqh`](include/ScalpingRobotProMT5EARiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/Scalping-Robot-Pro-MT5-EA_RawSpread_M1.set`](presets/Scalping-Robot-Pro-MT5-EA_RawSpread_M1.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | Scalping Robot Pro MT5 (Scalping Robot Pro MT5) |
| **Category** | MT5 Expert Advisor (EA) / 自动交易策略 (EA) |
| **Version** | `v7.2` |
| **Recommended Symbols** | `XAUUSD` |
| **Primary Timeframe** | `M1` |
| **Original Author** | MQL TOOLS SL (Rating ★ 4.41) |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/mql5/196-scalping-robot-pro-mt5-source-code/](https://unex45.com/en/mql5/196-scalping-robot-pro-mt5-source-code/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/195/](https://unex45.com/en/resource/195/) |

## 2. Strategy Architecture & Execution Logic (English)

### 核心策略与算法拆解

Scalping Robot Pro 的定位非常明确：只做 XAUUSD、只跑 M1。它不是靠固定间距挂单的网格系统，也不是靠逆势加仓摊平成本的马丁策略——源码逻辑围绕**实时价格行为（Price Action）与动量突变**展开。算法在每根 M1 K 线内持续采样买卖压力、短周期波动率与趋势速度，只有当多个过滤条件同时成立时才生成一次入场信号，因此交易频率明显低于常见的高频剥头皮 EA，单笔持仓时间通常较短，属于“快进快出 + 选择性出手”的类型。

其技术骨架可归纳为三层：**信号层**负责识别动量拐点与短线脉冲；**过滤层**在信号成立后二次校验点差、波动幅度与时段时间窗口；**管理层**接管止损、止盈与移动保护逻辑。值得注意的是它内置的“AI 地缘政治过滤”模块，本质上是读取外部高风险事件标记并在异常时段**暂停开新仓**，而不是由 EA 自行预测行情方向，这一点在评估其实际作用时需要保持清醒。

### 实盘运行条件与参数建议

- **品种与周期**：仅建议 XAUUSD（黄金），运行周期 M1，不建议移植到外汇直盘或指数 CFD。

- **点差与执行**：M1 剥头皮对交易成本极度敏感，建议使用原始点差账户，黄金点差尽量控制在 15 点以内，并确保服务器延迟低、滑点小。

- **最低资金**：小额实盘建议 500–1000 美元起步，以便在单笔风险百分比的设定下仍能留出足够的保证金缓冲。

- **参数调优**：先在策略测试器中按真实点差与佣金做多年度回测，确认最大回撤与连续亏损段；实盘初期降低风险系数，观察 1–2 周实际成交质量后再逐步放开。

- **运行环境**：需保持终端与网络稳定，避免在 VPS 抖动或平台维护时段运行。

### 风控机制与 Prop Firm 适配评估

该 EA 宣传的“三层防护”分别是：新闻过滤，规避高影响经济数据发布窗口；波动过滤，在行情异常放大时降低暴露；地缘政治过滤，在重大突发事件时自动停手。对 Prop Firm（FTMO 等资金挑战）而言，**新闻禁交易规则**与**单日回撤红线**是两大卡点，这套过滤逻辑在理论上与挑战账户规则方向一致，但是否真正合规，取决于你如何配置风险参数与过滤开关。

需要客观指出：剥头皮策略在挑战账户中常见的风险是**日内连续小亏累积触碰日回撤上限**，以及新闻窗口前后滑点放大。因此建议在挑战账户上使用更保守的每笔风险、开启全部三个过滤器，并把单日亏损警戒线设在平台限制的 60%–70% 以内。是否适合 FTMO 不能一概而论，应以你自己的回测与前瞻测试结果为准。

### 版本交付优势与安装指引

MQL5 市场原版售价 1599 美元，且编译版通常绑定账户数量、无法查看内部逻辑；本站交付的是**完整的 .mq5 可读源码**，无账号限制，可自由编译、回测、修改参数框架与添加自有风控模块。这带来的实际价值有三点：可审计（能确认没有隐藏的加仓或网格逻辑）、可改造（按 Prop Firm 规则定制停机条件）、可长期维护（不依赖作者账号授权）。

安装步骤：将 .mq5 文件放入 MT5 数据目录的 MQL5/Experts 下，在 MetaEditor 中按 F7 编译，重启终端后在导航器加载到 XAUUSD M1 图表，勾选允许算法交易，先以模拟账户验证 3–5 个交易日，再切换到真实账户。使用前请务必自行完成多年度历史回测与前后向测试。

## 3. Strategy Tester Charts & Live Execution Snapshots

![Scalping Robot Pro MT5 Backtest & Signal Chart #1](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-149463-1-5410a3d5.jpg)

![Scalping Robot Pro MT5 Backtest & Signal Chart #2](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-149463-2-a0686ff0.jpg)

![Scalping Robot Pro MT5 Backtest & Signal Chart #3](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-149463-3-20aac5d5.jpg)

![Scalping Robot Pro MT5 Backtest & Signal Chart #4](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-149463-4-806c13b6.jpg)

## 4. Technical FAQ (English)

**Q: What is the difference between MQL5 Market ($1599) and UNEX45 Scalping Robot Pro MT5 full source code (UNEX45 source edition)?**  
MQL5 Market sells a locked compiled .ex5 binary limited to fixed activations. UNEX45 delivers the complete, readable, compilable 1:1 .mq5 source code with zero account locks and full freedom to customize or compile in MetaEditor.

**Q: Can I run Scalping Robot Pro MT5 on unlimited live accounts and Prop Firm challenges?**  
Yes. Because you own the unrestricted .mq5 source code, there are no account number limits, DLL dependencies, or expiration locks—suitable for personal live accounts and Prop Firm evaluations.

**Q: What symbols, timeframe, and account type are recommended for Scalping Robot Pro MT5?**  
Recommended trading symbol is XAUUSD on M1 with a low-spread Raw/ECN broker and continuous VPS uptime.

**Q: How do I receive future version updates after buying?**  
Every purchase is permanently bound to your UNEX45 account. Whenever we upload an updated version of Scalping Robot Pro MT5, download the latest source package free inside Account → My Orders.

---

## 5. 中文策略架构深度解析（Scalping Robot Pro MT5 v7.2）

### 核心策略与算法拆解

Scalping Robot Pro 的定位非常明确：只做 XAUUSD、只跑 M1。它不是靠固定间距挂单的网格系统，也不是靠逆势加仓摊平成本的马丁策略——源码逻辑围绕**实时价格行为（Price Action）与动量突变**展开。算法在每根 M1 K 线内持续采样买卖压力、短周期波动率与趋势速度，只有当多个过滤条件同时成立时才生成一次入场信号，因此交易频率明显低于常见的高频剥头皮 EA，单笔持仓时间通常较短，属于“快进快出 + 选择性出手”的类型。

其技术骨架可归纳为三层：**信号层**负责识别动量拐点与短线脉冲；**过滤层**在信号成立后二次校验点差、波动幅度与时段时间窗口；**管理层**接管止损、止盈与移动保护逻辑。值得注意的是它内置的“AI 地缘政治过滤”模块，本质上是读取外部高风险事件标记并在异常时段**暂停开新仓**，而不是由 EA 自行预测行情方向，这一点在评估其实际作用时需要保持清醒。

### 实盘运行条件与参数建议

- **品种与周期**：仅建议 XAUUSD（黄金），运行周期 M1，不建议移植到外汇直盘或指数 CFD。

- **点差与执行**：M1 剥头皮对交易成本极度敏感，建议使用原始点差账户，黄金点差尽量控制在 15 点以内，并确保服务器延迟低、滑点小。

- **最低资金**：小额实盘建议 500–1000 美元起步，以便在单笔风险百分比的设定下仍能留出足够的保证金缓冲。

- **参数调优**：先在策略测试器中按真实点差与佣金做多年度回测，确认最大回撤与连续亏损段；实盘初期降低风险系数，观察 1–2 周实际成交质量后再逐步放开。

- **运行环境**：需保持终端与网络稳定，避免在 VPS 抖动或平台维护时段运行。

### 风控机制与 Prop Firm 适配评估

该 EA 宣传的“三层防护”分别是：新闻过滤，规避高影响经济数据发布窗口；波动过滤，在行情异常放大时降低暴露；地缘政治过滤，在重大突发事件时自动停手。对 Prop Firm（FTMO 等资金挑战）而言，**新闻禁交易规则**与**单日回撤红线**是两大卡点，这套过滤逻辑在理论上与挑战账户规则方向一致，但是否真正合规，取决于你如何配置风险参数与过滤开关。

需要客观指出：剥头皮策略在挑战账户中常见的风险是**日内连续小亏累积触碰日回撤上限**，以及新闻窗口前后滑点放大。因此建议在挑战账户上使用更保守的每笔风险、开启全部三个过滤器，并把单日亏损警戒线设在平台限制的 60%–70% 以内。是否适合 FTMO 不能一概而论，应以你自己的回测与前瞻测试结果为准。

### 版本交付优势与安装指引

MQL5 市场原版售价 1599 美元，且编译版通常绑定账户数量、无法查看内部逻辑；本站交付的是**完整的 .mq5 可读源码**，无账号限制，可自由编译、回测、修改参数框架与添加自有风控模块。这带来的实际价值有三点：可审计（能确认没有隐藏的加仓或网格逻辑）、可改造（按 Prop Firm 规则定制停机条件）、可长期维护（不依赖作者账号授权）。

安装步骤：将 .mq5 文件放入 MT5 数据目录的 MQL5/Experts 下，在 MetaEditor 中按 F7 编译，重启终端后在导航器加载到 XAUUSD M1 图表，勾选允许算法交易，先以模拟账户验证 3–5 个交易日，再切换到真实账户。使用前请务必自行完成多年度历史回测与前后向测试。

### 常见问题解答（FAQ）

**问：Scalping Robot Pro 是马丁格尔或网格策略吗？**  
答：不是。其逻辑基于动量与价格行为信号触发单笔进出，未采用逆势加仓摊平或固定间距挂单网格。由于交付完整源码，你可直接核查开仓与加仓逻辑，确认无隐藏加仓行为。

**问：这款 EA 适合 FTMO 等 Prop Firm 挑战吗？**  
答：方向上有适配性：新闻过滤与波动过滤可减少违规风险，但剥头皮策略的日内连续亏损仍可能触及日回撤红线。建议开启全部过滤器、降低单笔风险，并先做前瞻测试再上挑战账户。

**问：运行黄金剥头皮对点差和经纪商有什么要求？**  
答：M1 剥头皮对成本极敏感。建议选择原始点差账户，黄金点差尽量不超过 15 点，并确保低延迟服务器与较小滑点。点差过高的账户会显著侵蚀策略预期收益。

**问：最低需要多少资金才能实盘运行？**  
答：官方未强制门槛，但按单笔风险百分比管理，建议 500–1000 美元起步，以保证在连续亏损段仍有充足保证金缓冲。资金越小，越应下调风险系数。

**问：所谓 AI 地缘政治过滤具体做什么？**  
答：它监测高优先级政治与突发事件信息源，在检测到重大风险时自动暂停开新仓，属于外部事件熔断机制，并非由 EA 预测行情方向。建议将其理解为风险开关而非盈利信号。

**问：本站源码版和 MQL5 市场购买版有什么区别？**  
答：市场版为编译文件且通常绑定账户数量，无法查看内部逻辑；本站交付完整 .mq5 源码，无账号限制，可编译、回测、修改与二次开发。价格 79.99 USDT 一次买断，非订阅。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/ScalpingRobotProMT5EARiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/Scalping-Robot-Pro-MT5-EA_RawSpread_M1.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
3. **Full 1:1 Compilable `.MQ5` Source Code & Updates**: [https://unex45.com/en/mql5/196-scalping-robot-pro-mt5-source-code/](https://unex45.com/en/mql5/196-scalping-robot-pro-mt5-source-code/) · [中文通道](https://unex45.com/mql5/196-scalping-robot-pro-mt5-source-code/)
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/195/](https://unex45.com/en/resource/195/) · [中文免费下载](https://unex45.com/resource/195/)

## 7. Related MetaTrader 5 Quant Repositories

- [My AI Gold (MT5 v1.82)](https://github.com/Xiaoniao1337/My-AI-Gold-MT5-EA)
- [Hedgehog MT5 (MT5 v1.00)](https://github.com/Xiaoniao1337/Hedgehog-MT5-EA)
- [Scraper Gold (MT5 v3.80)](https://github.com/Xiaoniao1337/Scraper-Gold-MT5-EA)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
