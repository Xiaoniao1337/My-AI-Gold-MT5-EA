# EA Overfitter v1.26 (MT5) — Architecture Review, `.MQ5` Source Notes & `全品种单图表压测` Set Presets

> **Documentation & Downloads:** [Full .MQ5 Source Architecture & Specs (EN)](https://unex45.com/en/mql5/193-ea-overfitter-mt5-source-code/) · [中文完整 .MQ5 源码解析与文档](https://unex45.com/mql5/193-ea-overfitter-mt5-source-code/) · [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/192/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/192/)

![EA Overfitter MT5 Cover](https://unex45.com/wp-content/uploads/2026/11/unex45-hd-cover-193740.jpg)

## 1. Executive Summary

**EA Overfitter** (`v1.26`) is a **MT5 Strategy Stress-Testing Utility** engineered for `全品种单图表压测` on the `全周期` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/EAOverfitterMT5ToolRiskGuard.mqh`](include/EAOverfitterMT5ToolRiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/EA-Overfitter-MT5-Tool_RawSpread_全周期.set`](presets/EA-Overfitter-MT5-Tool_RawSpread_全周期.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | EA Overfitter (EA Overfitter) |
| **Category** | MT5 Strategy Stress-Testing Utility / 量化回测稳健性检验工具 |
| **Version** | `v1.26` |
| **Recommended Symbols** | `全品种单图表压测` |
| **Primary Timeframe** | `全周期` |
| **Original Author** | Stephen J Martret (Rating ★ 5) |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/mql5/193-ea-overfitter-mt5-source-code/](https://unex45.com/en/mql5/193-ea-overfitter-mt5-source-code/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/192/](https://unex45.com/en/resource/192/) |

## 2. Strategy Architecture & Execution Logic (English)

### 核心策略与算法拆解

EA Overfitter 本质上是一款策略验证工具，它通过构建多达100段与真实市场波动率相同但价格路径完全陌生的合成历史，将目标EA置于这些“平行世界”中重新运行，从而判断其盈利是源于真实优势还是仅因拟合了特定历史路径。核心输出为一个0-100的分数，由Edge（盈利且回撤可控的世界比例）和Replication（典型世界复现回测的程度）相乘得出，确保分数只反映策略在陌生数据上的稳健性。

### 实盘运行条件与参数建议

该工具仅适用于单品种EA，需在MT5平台运行，要求图表M1历史数据充足，并预留几分钟时间及数百MB磁盘空间用于构建合成世界。使用时，先在目标图表上选择时间区间和世界数量，点击Build生成合成品种；随后在策略测试器中针对这些合成品种运行优化，导出XML结果；最后点击Analyze Results自动分析。建议每次测试前清空历史缓存，避免残留世界干扰结果。

### 风控机制与Prop Firm适配评估

EA Overfitter 在评估时内置严格风控标准：只有既盈利且权益回撤不超过50%的世界才计入Edge分数，同时合成数据不含漂移，杜绝了单纯依赖市场上涨趋势的EA蒙混过关。对于自营交易公司（Prop Firm）交易者，该工具能有效识别在未知行情下可能触发最大回撤限制的策略，帮助筛选出真正适应风控规则的EA，降低挑战失败风险。

### 版本交付优势与安装指引

UNEX45 提供的是1:1完整可读可编译的.mq5源码，无账号限制，您可自由修改和复用，而MQL5官方版本仅提供编译后的执行文件。购买后，在MT5中打开“文件”->“打开数据文件夹”，将.mq5文件放入MQL5/Experts目录，重启MT5或刷新导航器即可。建议首次使用时阅读内置指引，确保正确配置测试器参数，避免因设置错误导致测试瞬间结束。

## 3. Strategy Tester Charts & Live Execution Snapshots

![EA Overfitter Backtest & Signal Chart #1](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-193740-1-d7d4a00e.jpg)

![EA Overfitter Backtest & Signal Chart #2](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-193740-2-9c5dce61.png)

![EA Overfitter Backtest & Signal Chart #3](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-193740-3-13e4e237.png)

![EA Overfitter Backtest & Signal Chart #4](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-193740-4-9bf6712e.png)

## 4. Technical FAQ (English)

**Q: What is the difference between MQL5 Market ($149) and UNEX45 EA Overfitter full source code (UNEX45 source edition)?**  
MQL5 Market sells a locked compiled .ex5 binary limited to fixed activations. UNEX45 delivers the complete, readable, compilable 1:1 .mq5 source code with zero account locks and full freedom to customize or compile in MetaEditor.

**Q: Can I run EA Overfitter on unlimited live accounts and Prop Firm challenges?**  
Yes. Because you own the unrestricted .mq5 source code, there are no account number limits, DLL dependencies, or expiration locks—suitable for personal live accounts and Prop Firm evaluations.

**Q: What symbols, timeframe, and account type are recommended for EA Overfitter?**  
Recommended trading symbol is 全品种单图表压测 on 全周期 with a low-spread Raw/ECN broker and continuous VPS uptime.

**Q: How do I receive future version updates after buying?**  
Every purchase is permanently bound to your UNEX45 account. Whenever we upload an updated version of EA Overfitter, download the latest source package free inside Account → My Orders.

---

## 5. 中文策略架构深度解析（EA Overfitter v1.26）

### 核心策略与算法拆解

EA Overfitter 本质上是一款策略验证工具，它通过构建多达100段与真实市场波动率相同但价格路径完全陌生的合成历史，将目标EA置于这些“平行世界”中重新运行，从而判断其盈利是源于真实优势还是仅因拟合了特定历史路径。核心输出为一个0-100的分数，由Edge（盈利且回撤可控的世界比例）和Replication（典型世界复现回测的程度）相乘得出，确保分数只反映策略在陌生数据上的稳健性。

### 实盘运行条件与参数建议

该工具仅适用于单品种EA，需在MT5平台运行，要求图表M1历史数据充足，并预留几分钟时间及数百MB磁盘空间用于构建合成世界。使用时，先在目标图表上选择时间区间和世界数量，点击Build生成合成品种；随后在策略测试器中针对这些合成品种运行优化，导出XML结果；最后点击Analyze Results自动分析。建议每次测试前清空历史缓存，避免残留世界干扰结果。

### 风控机制与Prop Firm适配评估

EA Overfitter 在评估时内置严格风控标准：只有既盈利且权益回撤不超过50%的世界才计入Edge分数，同时合成数据不含漂移，杜绝了单纯依赖市场上涨趋势的EA蒙混过关。对于自营交易公司（Prop Firm）交易者，该工具能有效识别在未知行情下可能触发最大回撤限制的策略，帮助筛选出真正适应风控规则的EA，降低挑战失败风险。

### 版本交付优势与安装指引

UNEX45 提供的是1:1完整可读可编译的.mq5源码，无账号限制，您可自由修改和复用，而MQL5官方版本仅提供编译后的执行文件。购买后，在MT5中打开“文件”->“打开数据文件夹”，将.mq5文件放入MQL5/Experts目录，重启MT5或刷新导航器即可。建议首次使用时阅读内置指引，确保正确配置测试器参数，避免因设置错误导致测试瞬间结束。

### 常见问题解答（FAQ）

**问：EA Overfitter 是交易EA吗？**  
答：不是，它是一款策略验证工具，不执行任何交易，专门用于评估其他EA在陌生价格路径上的稳健性。

**问：它支持多品种EA吗？**  
答：不支持，MT5测试器每次只能测试一个品种，多品种EA在合成世界上会混入真实数据，工具会检测并拒绝评分。

**问：分数多少算合格？**  
答：分数越高越好，但需结合Edge和Replication两项。通常Edge>60%且Replication>50%表示策略有一定稳健性，但建议综合情景图判断。

**问：构建合成世界需要多久？**  
答：视世界数量和数据量而定，通常几分钟内完成，面板会提前显示所需磁盘空间，建议预留500MB以上。

**问：它和EA Auditor有什么区别？**  
答：Auditor检查回测报告中的可疑迹象，Overfitter则通过重新运行EA在合成数据上检验优势是否真实，两者互补，建议都使用。

**问：UNEX45提供的源码和官方版有何不同？**  
答：官方版仅提供编译文件，UNEX45提供完整.mq5源码，可自由修改、学习或集成，且无账号限制，价格仅为官方一半。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/EAOverfitterMT5ToolRiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/EA-Overfitter-MT5-Tool_RawSpread_全周期.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
3. **Full 1:1 Compilable `.MQ5` Source Code & Updates**: [https://unex45.com/en/mql5/193-ea-overfitter-mt5-source-code/](https://unex45.com/en/mql5/193-ea-overfitter-mt5-source-code/) · [中文通道](https://unex45.com/mql5/193-ea-overfitter-mt5-source-code/)
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/192/](https://unex45.com/en/resource/192/) · [中文免费下载](https://unex45.com/resource/192/)

## 7. Related MetaTrader 5 Quant Repositories

- [My AI Gold (MT5 v1.82)](https://github.com/Xiaoniao1337/My-AI-Gold-MT5-EA)
- [Hedgehog MT5 (MT5 v1.00)](https://github.com/Xiaoniao1337/Hedgehog-MT5-EA)
- [Scraper Gold (MT5 v3.80)](https://github.com/Xiaoniao1337/Scraper-Gold-MT5-EA)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
