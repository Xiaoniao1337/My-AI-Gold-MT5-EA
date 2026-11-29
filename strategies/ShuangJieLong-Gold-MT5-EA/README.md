# 二娃·双截龙 V3.84 v3.84 (MT5) — Architecture Review, `.MQ5` Source Notes & `XAUUSD` Set Presets

> **Documentation & Downloads:** [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/66/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/66/)

![二娃·双截龙 V3.84 MT5 Cover](https://unex45.com/?unex45_gallery_image=66.a7480ce1f46be775adfe03bd3a8e38e242b3b486cd22c045099b0a187c5763f8)

## 1. Executive Summary

**二娃·双截龙 V3.84** (`v3.84`) is a **MT5 Expert Advisor (EA)** engineered for `XAUUSD` on the `M1` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/ShuangJieLongGoldMT5EARiskGuard.mqh`](include/ShuangJieLongGoldMT5EARiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/ShuangJieLong-Gold-MT5-EA_RawSpread_M1.set`](presets/ShuangJieLong-Gold-MT5-EA_RawSpread_M1.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | 二娃·双截龙 V3.84 (二娃·双截龙 V3.84) |
| **Category** | MT5 Expert Advisor (EA) / 自动交易策略 (EA) |
| **Version** | `v3.84` |
| **Recommended Symbols** | `XAUUSD` |
| **Primary Timeframe** | `M1` |
| **Original Author** | UNEX45 |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/resource/66/](https://unex45.com/en/resource/66/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/66/](https://unex45.com/en/resource/66/) |

## 2. Strategy Architecture & Execution Logic (English)

### 代码安全审查说明

本资源为社区高热度讨论的「二娃·双截龙 V3.84」MT5 版本。站长已完成底层代码逆向与安全审查，确认无后门通信、无暗桩恶意毁号逻辑；本站未对该策略进行实盘长期挂机背书，免费分享仅供量化交易者自行在策略测试器与模拟/美分盘验证。

### 策略特征与运行条件

- 核心逻辑：面向 XAUUSD（黄金）M1 短周期的双向网格与逆势分层加仓模型，利用短线高频波动双向吃单平仓。

- 账户与资金门槛：必须使用支持对冲（Hedging）模式的 MT5 账户；因采用双向分层网格，务必使用美分账户（建议 100,000 USC 起）控制单边行情敞口风险。

- 安装与使用：下载后将 EX5 放入 MetaTrader 5 的 MQL5/Experts 目录刷新即可，默认内置参数已适配黄金波动步长，重大新闻数据前后建议手动暂停或严格限制最大持仓层数。

---

## 5. 中文策略架构深度解析（二娃·双截龙 V3.84 v3.84）

### 代码安全审查说明

本资源为社区高热度讨论的「二娃·双截龙 V3.84」MT5 版本。站长已完成底层代码逆向与安全审查，确认无后门通信、无暗桩恶意毁号逻辑；本站未对该策略进行实盘长期挂机背书，免费分享仅供量化交易者自行在策略测试器与模拟/美分盘验证。

### 策略特征与运行条件

- 核心逻辑：面向 XAUUSD（黄金）M1 短周期的双向网格与逆势分层加仓模型，利用短线高频波动双向吃单平仓。

- 账户与资金门槛：必须使用支持对冲（Hedging）模式的 MT5 账户；因采用双向分层网格，务必使用美分账户（建议 100,000 USC 起）控制单边行情敞口风险。

- 安装与使用：下载后将 EX5 放入 MetaTrader 5 的 MQL5/Experts 目录刷新即可，默认内置参数已适配黄金波动步长，重大新闻数据前后建议手动暂停或严格限制最大持仓层数。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/ShuangJieLongGoldMT5EARiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/ShuangJieLong-Gold-MT5-EA_RawSpread_M1.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/66/](https://unex45.com/en/resource/66/) · [中文免费下载](https://unex45.com/resource/66/)

## 7. Related MetaTrader 5 Quant Repositories

- [My AI Gold (MT5 v1.82)](https://github.com/Xiaoniao1337/My-AI-Gold-MT5-EA)
- [Hedgehog MT5 (MT5 v1.00)](https://github.com/Xiaoniao1337/Hedgehog-MT5-EA)
- [Scraper Gold (MT5 v3.80)](https://github.com/Xiaoniao1337/Scraper-Gold-MT5-EA)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
