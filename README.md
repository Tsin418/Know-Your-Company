# Company Research — 公司深度研究框架

> 一个可移植的、AI 原生的公司深度研究**讨论**框架。
>
> 为 Equity Research 面试准备和投资研究设计。15 个模块覆盖完整投资研究生命周期，
> 从业务理解到竞争分析再到估值和情景分析。逐模块讨论，最终生成结构化研究报告。

## 快速开始

### 方式 1：复制 Prompt（适用于任何 LLM）

1. 打开 [`SKILL.md`](./SKILL.md)
2. 全文复制
3. 粘贴到 Claude Code / ChatGPT / API / 任何 LLM 的对话框
4. 输入你要研究的公司名称和股票代码
5. AI 会逐模块提问，你回答，最后生成报告

### 方式 2：作为 Claude Code Skill（推荐）

```bash
# 安装后直接在 Claude Code 中调用
/company-research 美光科技 MU.US
```

安装方式：将 `~/.claude/skills/company-research/SKILL.md` 配置为 skill（已预装金融数据源集成）。

### 方式 3：API 调用

将 `SKILL.md` 作为 system prompt 传入，在 user message 中指定公司。

## 15 模块框架

### Layer 1: 理解业务
1. **一句话画像** — 公司在做什么、为什么客户买单
2. **业务拆分** — 分部收入/利润/增速 3 年对比
3. **发展历程** — 关键里程碑和战略 DNA

### Layer 2: 理解竞争环境
4. **产业链位置** — 上下游议价力、集中度风险
5. **行业周期位置** — 供需趋势、周期阶段判断
6. **竞争对手分析** — 竞对对比表、差异化判断
7. **护城河判断** — ROIC/毛利率证据、脆弱性评估

### Layer 3: 判断投资价值
8. **管理层与治理** — 资本配置记录、薪酬结构、股权
9. **财务健康度体检** — 异常扫描、趋势分析、同行对标
10. **股东回报策略** — 回购/分红历史、总回报率
11. **投资逻辑 + 催化剂** — 短/长期逻辑、S/W/F 催化剂时间线
12. **市场分歧与变体认知** — 共识 vs. 你的判断、验证信号
13. **风险清单** — 概率×影响矩阵、永久性损失 vs. 波动
14. **估值分析** — 历史分位、隐含预期、反向 DCF
15. **关键假设与情景分析** — Base/Bull/Bear 情景 + 概率加权回报

## 输出

最终生成一份结构化的 **公司深度研究报告**，包含上述全部 15 个模块（跳过的模块标注 `[本次未覆盖]`）。

## 数据源

核心方法论在 [`SKILL.md`](./SKILL.md) 中提供了**工具无关**的数据需求描述。不同环境下的数据获取方式：

| 环境 | 推荐数据源 |
|---|---|
| **Claude Code** | Yahoo Finance MCP (美股财报) + Wind MCP (A股/港股/宏观) + stock-sdk MCP (实时行情/资金流向) + SEC EDGAR (美股监管文件) + WebSearch |
| **ChatGPT** | WebSearch (内置) |
| **API / 其他 Agent** | 任何可获取金融数据的工具 |

### Claude Code 数据源分层

| 市场 | 财务数据 | 实时行情 | 定性信息 |
|---|---|---|---|
| **美股** | Yahoo Finance → Wind | stock-sdk | SEC EDGAR → WebSearch |
| **A 股** | Wind | stock-sdk | Wind 公告 + WebSearch |
| **港股** | Wind | stock-sdk | WebSearch |

### 已知数据盲区（无免费来源）

- **分部 P&L 明细**：从 10-K 分部附注或业绩会 transcript 提取
- **市场份额数据**：搜 Counterpoint/IDC/TrendForce 公开摘要
- **完整卖方报告**：共识预期免费（Yahoo/Wind），全文付费

## 目录结构

```
company-one-pager/
├── README.md              # 本文件
├── SKILL.md               # 核心方法论 prompt（复制到任何 LLM 即可用）
├── LICENSE                # MIT License
├── templates/
│   ├── one-pager.md       # 一页纸空白模板（旧版 12 模块，保留参考）
│   └── key-drivers.md     # Key Drivers 空白模板（旧版，保留参考）
└── examples/
    ├── MU.US-one-pager.md       # 美光科技一页纸（旧版 12 模块示例）
    └── MU.US-key-drivers.md     # 美光科技 Key Drivers（旧版示例）
```

> **注意**：`templates/` 和 `examples/` 中的文件是旧版 12 模块框架的产物，保留作为参考。
> 新版 15 模块框架的模板在 Claude Code skill 目录：
> `~/.claude/skills/company-research/template.md`

## 设计原则

1. **讨论驱动** — 不是自动生成器，是 AI 引导的分析讨论框架
2. **工具无关** — 核心 prompt 只描述"需要什么数据"，不绑定工具
3. **模板统一** — 15 模块结构固定，输出可跨公司对比
4. **数据优先** — 所有结论必须有数据支撑，无法获取就标注而非编造
5. **可证伪** — 每个投资逻辑都有 Strengthen/Weaken/Falsify 信号，不是永远对的故事
6. **面试导向** — 重点覆盖护城河分析、市场分歧、竞争格局、估值框架、情景分析

## License

MIT — 欢迎 Fork、修改、贡献。
