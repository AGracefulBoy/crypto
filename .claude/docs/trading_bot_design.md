# LLM 裸K合约信号系统 — 技术设计文档 v1.1

> **技术栈**：Python · ccxt · Anthropic API · mplfinance · APScheduler  
> **版本**：v1.1 · 2026-03-01

---

## 目录

1. [项目概述](#1-项目概述)
2. [设计原则与边界](#2-设计原则与边界)
3. [系统架构](#3-系统架构)
4. [核心模块详细设计](#4-核心模块详细设计)
5. [命令行接口](#5-命令行接口)
6. [配置参数](#6-配置参数)
7. [可靠性与容错](#7-可靠性与容错)
8. [评估指标与验收标准](#8-评估指标与验收标准)
9. [开发路线](#9-开发路线)
10. [依赖与环境](#10-依赖与环境)

---

## 1. 项目概述

本系统用于 BTC USDT 永续合约（1h）交易辅助决策。系统每小时分析一次已收盘K线，输出结构化交易建议（方向、入场、止损、止盈、理由），并对人工录入的持仓进行复盘与告警。  
当前版本不自动下单，所有开平仓由人工执行。

### 1.1 核心目标

- 提供稳定、可解释、可追溯的交易建议
- 通过规则风控保障最低安全边界
- 通过复盘数据持续迭代 Prompt 与策略参数

### 1.2 非目标（v1.1）

- 不做全自动交易执行
- 不做跨交易所套利
- 不做高频/分钟级策略

---

## 2. 设计原则与边界

### 2.1 核心原则

- 人在回路：开仓、平仓由人工确认执行
- LLM 只做市场结构分析和解释，不做最终风控裁决
- 风控规则确定性优先，LLM建议不得覆盖硬性风控
- 任何输出必须可解析、可审计、可追踪

### 2.2 LLM 与风控职责边界

| 模块 | 职责 | 允许输出 | 最终生效方 |
|------|------|----------|------------|
| LLM 分析层 | 识别结构、形态、方向倾向 | signal/reason/confidence/候选价位 | 风控引擎二次校验后 |
| 风控引擎 | 硬性安全约束与一致性检查 | no_trade / close / 通过信号 | 风控规则 |
| CLI 层 | 展示与人工交互 | 建议与告警 | 人工执行 |

### 2.3 强制风控规则（示例）

- 若止损方向不合法则拒绝信号  
`long`: `stop_loss < entry_price`；`short`: `stop_loss > entry_price`
- 若风险收益比小于下限则拒绝信号  
`RR = |take_profit - entry| / |entry - stop_loss|`，默认 `RR >= 1.5`
- 若置信度低于阈值则强制 `no_trade`
- 若当前价格已触发止损/止盈条件，持仓复盘优先返回 `close`

---

## 3. 系统架构

### 3.1 整体流程

```
每小时整点 + 2 分钟触发（避免未收盘K线）
        │
        ├───【信号分析流程】
        │         │
        │    ccxt 拉取最近 101 根 1h K线
        │         │
        │    丢弃最后 1 根 forming candle，仅保留已收盘 100 根
        │         │
        │    生成K线图（80根可视窗口）并归档
        │         │
        │    LLM 分析 × 3（同输入）
        │         │
        │    多数投票 + 一致性校验 + 风控校验
        │         │
        │    输出最终建议（或 no_trade）
        │
        └───【持仓复盘流程】
                  │
             读取 positions.json（status=open）
                  │
             逐仓规则检查（SL/TP触发、回撤阈值）
                  │
             LLM 结构复盘（仅解释与辅助建议）
                  │
             合并结果输出告警等级与操作建议
```

### 3.2 目录结构

```
trading_bot/
├── main.py
├── config.py
├── data/
│   └── fetcher.py
├── chart/
│   └── generator.py
├── analysis/
│   ├── llm_client.py
│   ├── prompt_builder.py
│   └── signal_voter.py
├── risk/
│   └── engine.py              # 确定性风控与信号校验
├── position/
│   ├── manager.py
│   └── reviewer.py
├── storage/
│   └── positions.json
├── charts/
├── logs/
│   └── signal.log
└── pyproject.toml
```

---

## 4. 核心模块详细设计

### 4.1 数据采集层 `data/fetcher.py`

通过 ccxt 访问 Binance USDT 永续合约市场，默认参数：

- `exchange = binance`
- `defaultType = swap`（或 future，按实现固定一种）
- `symbol = BTC/USDT:USDT`
- `timeframe = 1h`
- `limit = 101`（最后一根可能未收盘）

数据处理约束：

- 时间统一使用 UTC
- 丢弃最后一根未收盘K线
- 返回标准 DataFrame：`timestamp, open, high, low, close, volume`

### 4.2 图表生成层 `chart/generator.py`

- 可视化区间：最近 80 根已收盘K线
- 叠加近 20 根高低点支撑阻力线
- 输出两份：内存字节流（给 LLM）+ 文件归档（`charts/`）
- 图片命名建议：`{symbol}_{timeframe}_{utc_ts}.png`

### 4.3 LLM 分析层 `analysis/`

#### 4.3.1 Prompt 设计

- System Prompt：策略定义、术语约束、禁止输出自由文本
- User Prompt：当前价格、波动、关键价位、持仓上下文
- 图片输入：K线图

要求：

- 强制 JSON 输出
- 明确“不确定时输出 no_trade”
- 理由限长，防止冗余

#### 4.3.2 信号输出 JSON（候选）

```json
{
  "market_structure": "uptrend/downtrend/range",
  "signal": "long/short/no_trade",
  "confidence": 0,
  "entry_price": null,
  "stop_loss": null,
  "take_profit": null,
  "reason": "short explanation"
}
```

#### 4.3.3 三次投票与一致性校验

流程：

- 对同一输入调用 3 次
- 先按 `signal` 多数投票
- 再做价格一致性校验：  
方向一致的候选中，`entry/sl/tp` 偏差需在配置阈值内
- 若一致性失败，输出 `no_trade`
- 最终结果仍需经过风控引擎校验

### 4.4 风控引擎 `risk/engine.py`

输入：候选信号 + 当前价格 + 配置参数  
输出：`accepted` 或 `rejected` + reason

核心检查：

- 方向与止损位置合法性
- 最小止损距离（防止过紧止损）
- 最小风险收益比
- 最低置信度门槛
- 价格偏离入场容忍度（避免追单过远）

### 4.5 持仓管理层 `position/`

#### 4.5.1 `positions.json` 结构（v1）

```json
[
  {
    "id": 1,
    "symbol": "BTC/USDT:USDT",
    "timeframe": "1h",
    "direction": "long",
    "entry_price": 67000.0,
    "stop_loss": 66000.0,
    "take_profit": 69000.0,
    "size": 0.01,
    "note": "manual entry",
    "open_time": "2026-03-01T08:02:00Z",
    "status": "open",
    "close_price": null,
    "close_time": null,
    "close_reason": null,
    "pnl_pct": null
  }
]
```

#### 4.5.2 持久化安全

- 写入采用“临时文件 + 原子替换”
- 读写时加文件锁，避免 `auto` 与手动命令并发冲突
- JSON 解析失败时保留损坏快照并回滚到最近备份

### 4.6 持仓复盘层 `position/reviewer.py`

复盘顺序：

1. 硬性规则先判定：是否触发 SL/TP、是否达到最大容忍回撤
2. 未触发硬规则时，调用 LLM 做结构健康度评估
3. 合并结果输出等级

告警等级：

- `ok`：结构正常，继续持有
- `watch`：结构不稳定，密切关注
- `danger`：结构受损，建议降低风险或收紧止损
- `close`：硬规则触发或结构明显失效，建议平仓

复盘输出 JSON：

```json
{
  "level": "ok/watch/danger/close",
  "structure_valid": true,
  "current_price_vs_sl_pct": 0.0,
  "action": "hold/move_sl/close",
  "move_sl_to": null,
  "reason": "short explanation"
}
```

---

## 5. 命令行接口

| 命令 | 说明 | 示例 |
|------|------|------|
| `uv run main.py signal` | 手动触发一次信号分析 | `uv run main.py signal` |
| `uv run main.py open` | 记录手动开仓 | `uv run main.py open long 67000 66000 69000 0.01` |
| `uv run main.py list` | 查看未平仓持仓 | `uv run main.py list` |
| `uv run main.py review` | 手动触发持仓复盘 | `uv run main.py review` |
| `uv run main.py close` | 记录手动平仓 | `uv run main.py close 1 67500` |
| `uv run main.py auto` | 启动定时任务 | `uv run main.py auto` |

---

## 6. 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `EXCHANGE_ID` | `binance` | 交易所 |
| `MARKET_TYPE` | `swap` | 合约类型 |
| `SYMBOL` | `BTC/USDT:USDT` | 交易对（USDT 永续） |
| `TIMEFRAME` | `1h` | K线周期 |
| `KLINE_LIMIT` | `101` | 原始拉取根数 |
| `USE_CLOSED_CANDLE_ONLY` | `true` | 仅使用已收盘K线 |
| `ANALYSIS_ROUNDS` | `3` | 投票轮数 |
| `MIN_CONFIDENCE` | `70` | 最低置信度 |
| `MIN_RR` | `1.5` | 最小风险收益比 |
| `MAX_ENTRY_DEVIATION_PCT` | `0.2` | 入场偏离容忍度 |
| `SCHEDULE_MINUTE_OFFSET` | `2` | 每小时触发偏移分钟 |
| `LLM_MODEL` | `claude-opus-4-1` | 模型名（可配置） |

环境变量：

```bash
export ANTHROPIC_API_KEY=xxx
export BINANCE_API_KEY=xxx
export BINANCE_API_SECRET=xxx
```

---

## 7. 可靠性与容错

### 7.1 API 异常处理

- 交易所/LLM 调用失败采用指数退避重试（如 3 次）
- 全部失败则输出降级结果：`no_trade`，并写入错误日志
- 超时配置显式化，避免阻塞调度线程

### 7.2 定时任务稳定性

- 使用 APScheduler，启用 `coalesce` 与 `max_instances=1`
- 防重复执行同一小时任务（幂等键：`symbol + timeframe + closed_candle_ts`）

### 7.3 日志与审计

- 结构化日志（JSON line）记录关键字段
- 每次信号保留：输入摘要、投票详情、风控拒绝原因、最终输出
- 每次复盘保留：持仓快照、规则判定、LLM判定、最终等级

---

## 8. 评估指标与验收标准

### 8.1 核心指标

- 信号覆盖率：`有效信号数 / 总分析次数`
- 胜率：`盈利单数 / 平仓总单数`
- 平均风险收益比（实际）
- 最大回撤（按资金曲线）
- 复盘告警准确率（`danger/close` 后续验证）

### 8.2 阶段验收门槛（示例）

- 样本量不少于 100 笔平仓交易
- 最大回撤不超过预设阈值（如 10%）
- `danger/close` 告警命中率达到目标（如 60%+）

---

## 9. 开发路线

| 阶段 | 目标 | 关键任务 |
|------|------|----------|
| 第一阶段 | 骨架可运行 | 模块搭建、配置加载、基础 CLI |
| 第二阶段 | 信号链路可用 | 数据拉取、图表生成、LLM 解析、投票与风控 |
| 第三阶段 | 持仓复盘闭环 | 持仓持久化、复盘告警、日志审计 |
| 第四阶段 | 策略迭代验证 | 评估报表、参数调优、Prompt 迭代 |
| 第五阶段 | 扩展与自动化 | 多币种、通知系统、半自动执行 |

---

## 10. 依赖与环境

使用 `uv` 管理依赖，不再维护 `requirements.txt`。

```bash
uv add ccxt anthropic mplfinance pandas apscheduler filelock pydantic
uv sync
```

建议依赖：

| 依赖 | 建议版本 | 用途 |
|------|----------|------|
| ccxt | >=4.0 | 交易所接口 |
| anthropic | >=0.25 | LLM SDK |
| mplfinance | >=0.12 | K线图绘制 |
| pandas | >=2.0 | 数据处理 |
| apscheduler | >=3.10 | 定时调度 |
| filelock | >=3.0 | 文件锁 |
| pydantic | >=2.0 | 输出结构校验 |

---

> **下一步建议**：先实现 `risk/engine.py` 与 `position/manager.py` 的原子写和锁，再接入 LLM 分析链路。这样可以在早期就保证数据与风控边界正确。
