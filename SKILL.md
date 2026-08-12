# Company Research — Portable Methodology

> 工具无关的公司深度研究讨论框架。复制到任何 LLM（Claude Code、ChatGPT、API）即可使用。
> 15 个模块覆盖完整的投资研究生命周期，从业务理解到估值和情景分析。

## Purpose

This is an **interactive discussion framework** for company deep-dive research.
It is not an auto-generator. The process is:

```
You name a company → AI asks questions module by module → You answer and discuss →
After all modules are discussed, AI synthesizes a final research report
```

## How It Works

1. **You provide**: company name + stock ticker (e.g., `美光科技 MU.US`)
2. **AI asks questions**: selects the most relevant questions per module and probes your thinking
3. **You answer**: discuss and refine until the module feels sufficiently covered
4. **Repeat**: module by module, until all desired modules are done
5. **AI synthesizes**: a final research report consolidating all discussion findings

**Skipping modules**: say "skip" and that module gets marked `[本次未覆盖]` in the final report.

---

## Data Requirements

The AI needs access to the following data. If the platform has built-in search or
data tools, use them. If not, ask the user to provide the data, or flag gaps with `[待确认]`.

| Data Category | Examples | Priority |
|---|---|---|
| **Company basic info** | Business description, market cap, sector, employees, listing exchange, index inclusion | Must have |
| **Financial statements** | 3 years of income statement, balance sheet, cash flow | Must have |
| **Financial ratios** | Gross margin, net margin, ROE, ROIC, debt ratio, FCF conversion | Must have |
| **Segment breakdown** | Revenue and profit by business segment, 3 years | Must have (extract from filings) |
| **Analyst estimates** | Consensus EPS/revenue estimates, ratings, target prices | Must have |
| **Historical prices** | Multi-year price history, PE/PB history | Must have |
| **Shareholder data** | Major shareholders, insider ownership, buyback/dividend history | Must have |
| **Industry data** | Market share, sector PE/PB, industry cycle indicators | Important |
| **Regulatory filings** | 10-K/10-Q: Business, Risk Factors, MD&A, Segment Notes, Proxy | Important for US stocks |
| **Earnings transcripts** | Quarterly call transcripts, management Q&A | Supplementary |
| **Broker reports** | Sell-side research summaries, target prices | Supplementary |
| **News & announcements** | Company news, product launches, contract wins, regulatory updates | Supplementary |

---

## The 15-Module Discussion Framework

### Layer 1: Understanding the Business (Modules 1-3)

### Module 1: 一句话画像 (One-Sentence Portrait)

**Goal**: Establish the most basic understanding — what does this company actually do?

1. 这家公司到底卖什么？用大白话说，不要用财报术语。
2. 它的客户为什么买单？是买性能、买便宜、买便利、还是买不可替代性？
3. 它的收入是 one-time 还是 recurring？recurring 占比多少？
4. 它是轻资产还是重资产？钱主要花在人、设备、还是原材料上？
5. 过去三年，这家公司的定位有变化吗？
6. 当前市值多少？在哪个交易所上市？纳入哪些主要指数？

### Module 2: 业务拆分 (Business Breakdown)

**Goal**: Understand the revenue composition — which segments matter and which are noise.

1. 公司自己怎么划分业务板块？这个划分方式有没有刻意"藏"东西？
2. 每个板块的收入占比、增速、利润率分别是多少？过去三年有没有此消彼长的趋势？
3. 增速最快的业务，是因为行业好还是公司做对了什么？
4. 有没有某个业务现在占比很小（<10%），但管理层在业绩会上反复提、资源在往它倾斜？
5. 分部利润和整体利润之间，有没有"其他/总部成本"占比异常大的情况？
6. 海外 vs 国内收入占比？如果海外占比高，汇率波动影响多大？
7. 用一张表格做 3 年的分部收入/利润/利润率概览。

### Module 3: 发展历程 (Company History)

**Goal**: Understand the strategic DNA — how did this company become what it is today?

1. 这家公司成立时是干这个的吗？如果不是，它是怎么一步步变成今天这个样子的？
2. 历史上最关键的一次战略选择是什么？回头看，对了还是错了？
3. 过去十年经历过最大的危机是什么？当时怎么活下来的？
4. 现在的管理层是在危机前还是危机后上任的？这对风险偏好意味着什么？
5. 现在的战略方向和五年前比，是延续还是转向？
6. 历史上做过哪些重大并购？整合成功了吗？
7. 用一张时间线表格：时间段 | 核心进展 | 战略意义。

---

### Layer 2: Understanding the Competitive Environment (Modules 4-7)

### Module 4: 产业链位置 (Supply Chain Position)

**Goal**: Map where the company sits in the value chain and who has power over it.

**Position:**
1. 公司在产业链里是靠近上游、中游、还是下游？
2. 这个位置是不是整个链条里最赚钱的环节？如果不是，谁赚走了最多的钱？

**Upstream:**
3. 最大的成本项是什么？占 COGS 比例？这个成本项的价格由谁决定？
4. 供应商有几家？能不能换？切换成本多高？
5. 有没有历史上因上游涨价导致利润率被严重挤压的记录？

**Downstream:**
6. 前 3/5/10 大客户各占收入多少？最大单一客户占比超 10% 吗？
7. 客户自己的业务现在景气吗？他们的 CAPEX 在增加还是缩减？
8. 客户换供应商的成本多高？
9. 下游客户有没有"往上走"做垂直整合的威胁？

### Module 5: 行业周期位置 (Industry Cycle Position)

**Goal**: Before judging a company, judge the industry. Especially critical for cyclical sectors.

1. 这个行业现在是繁荣期、萧条期、还是拐点附近？用什么指标来判断？
2. 行业现在的供给和需求分别在什么趋势上？未来 1-2 年供需缺口在扩大还是缩小？
3. 全行业的 CAPEX 是在加速还是缩减？产能增长预期？
4. 历史上这个行业的周期一般持续多久？现在处于周期的什么位置？
5. 行业里谁在扩产、谁在收缩？有没有"所有人都在同时扩产"的危险信号？
6. 与行业周期同步的宏观指标有哪些？
7. 如果行业进入下行期，最差的情况公司会怎样？

### Module 6: 竞争对手分析 (Competitor Analysis)

**Goal**: Map the competitive landscape — who are the players and what makes them different.

1. 这个市场有几个玩家？过去五年玩家在变多还是变少？
2. 行业老大是谁？份额稳定还是在掉？
3. 竞争的维度是什么——价格、性能、交付速度、关系、生态锁定？
4. 和主要竞对相比，产品差异在哪里？哪些是客户真正在乎的？
5. 竞对的产能扩张节奏怎样？会不会阶段性产能过剩？
6. 行业最好和最差的公司之间，最大差距是什么？在拉大还是缩小？
7. 有没有"隐形对手"——不在同一个市场但提供替代性产品？
8. 用一张对比表：公司 | 份额 | 核心优势 | 主要劣势 | 战略方向。

### Module 7: 护城河判断 (Moat Assessment)

**Goal**: Determine whether the company has a durable competitive advantage — and whether it's real.

**Moat Source:**
1. 如果资本充足的竞争对手不计成本进入这个市场，多久能追上？为什么追不上？
2. 毛利率和 ROIC 在同行里是否持续领先？趋势是扩大还是收窄？
3. 客户有没有粘性？拿什么证明？
4. 有没有定价权——涨价客户也得忍着？
5. 规模效应是否真实存在？
6. 转换成本有多高？
7. 有没有网络效应？
8. 有没有"不是靠本事赚来的优势"？政策保护、牌照门槛、税收优惠。

**Moat Vulnerability:**
9. 技术变革会不会让产品变成可有可无？
10. 如果行业下行 30%，公司还能不能赚钱？
11. 历史上有没有市场认为护城河不可撼动、但后来证明是错的情况？

---

### Layer 3: Judging Investment Value (Modules 8-15)

### Module 8: 管理层与治理 (Management & Governance)

**Goal**: Assess whether the people running the company are competent stewards.

1. CEO 在任多久？内部提拔还是外部空降？经历和行业直接相关吗？
2. 核心管理层的薪酬结构是怎样的？KPI 是不是股东希望看到的？
3. 管理层说了要做的事，过去三年兑现率怎么样？
4. 过去 5-10 年，赚来的钱主要花在哪了？CAPEX / 并购 / 回购 / 分红 / 存银行的比例？
5. 如果做过并购——现在看起来是成功还是计提减值了？
6. 回购是在股价便宜时做，还是不管贵贱都在买？
7. 实控人是谁？控股比例多少？有没有同股不同权结构？
8. 有没有关联交易、资金占用、大股东股权质押的历史？
9. 审计机构是谁？换过吗？审计意见是否干净？
10. 董事会结构：独立董事占比？董事长和 CEO 是否分任？

### Module 9: 财务健康度体检 (Financial Health Check)

**Goal**: Spot anomalies, trends, and red flags in the numbers.

**Red Flag Scan:**
1. 现金流和利润有没有严重背离？
2. 应收账款 + 存货周转天数有没有突然大幅拉长？
3. 有没有巨额商誉或无形资产面临减值风险？
4. 有息负债率多高？未来 12 个月有多少债务到期？
5. 会计政策比同行更激进吗？

**Trend Analysis (3-5 years):**
6. 毛利率是升、降还是波动？为什么？
7. 费用率趋势：研发占比在升还是降？销售费用率在升——获客越来越贵？
8. CAPEX / 营收比例趋势。
9. FCF / 净利润——低于 70% 且持续多年，钱花在哪了？

**Peer Benchmarking:**
10. 和对标公司比，毛利率 / 净利率 / ROE / 杠杆率的差距在哪？
11. 差距在拉大还是缩小？

### Module 10: 股东回报策略 (Shareholder Return Strategy)

**Goal**: Understand how the company returns capital to shareholders.

1. 公司有明确的股东回报政策吗？
2. 分红率是固定比例还是固定金额？过去五年趋势？
3. 回购规模占市值比例过去几年是什么趋势？
4. 回购的同时有没有管理层大量减持？
5. 公司是否承诺过具体回报政策？兑现了吗？
6. 有没有通过大规模增发稀释股东权益的历史？
7. 当前股息率 / 回购收益率加起来大概多少？
8. 总股东回报率在行业里算什么水平？

### Module 11: 投资逻辑 + 催化剂时间线 (Investment Thesis + Catalyst Timeline)

**Goal**: Articulate why someone should care about this stock *now*.

**Short-term (3-6 months):**
1. 接下来 3-6 个月，有什么能让股价涨 20% 以上的催化剂？
2. 这个催化剂发生的概率多大？市场定价反映多少预期？
3. 如果催化剂不兑现，跌多少？→ 不对称收益率

**Long-term (1-3 years):**
4. 未来 1-3 年收入翻倍的可能路径是什么？最大不确定因素？
5. 终局是什么样的？有没有一个可以期待的稳态 ROE 区间？
6. 这个长期逻辑有没有被"公司讲故事"带偏的风险？

**Catalyst Timeline (Strengthen / Weaken / Falsify):**

| 时间窗口 | 催化剂事件 | 🟢 强化 | 🟡 弱化 | 🔴 证伪 |
|---|---|---|---|---|
| Q1 | | | | |
| Q2 | | | | |

### Module 12: 市场分歧与变体认知 (Market Debate & Variant Perception)

**Goal**: Identify where you disagree with market consensus — this is where alpha comes from.

1. 现在市场对这家公司最核心的 2-3 个假设是什么？
2. 这些假设反映在什么估值倍数上？
3. 买方和卖方的看法有没有差异？
4. 你在哪个关键点上和市场共识不一样？为什么不一致？
5. 如果市场共识是对的，你为什么会错？
6. 历史上有没有类似公司出现过和你预测一致的结果？
7. 什么数据可以证明你的变体认知正在兑现？
8. 什么信号意味着你的变体认知是错的，该止损了？

### Module 13: 风险清单 (Risk Inventory)

**Goal**: Enumerate specific, probability-weighted risks. Distinguish volatility from permanent loss.

1. 如果一年后股价腰斩，最可能的 2-3 个原因是什么？
2. 哪些风险是"波动"——跌了反而是加仓机会？哪些是"永久性资本损失"？
3. 最大单一客户 / 供应商 / 技术 / 关键人出问题，影响多大？
4. 政策/监管有没有黑天鹅可能？
5. 财务杠杆和经营杠杆：收入降 10%，利润降多少？
6. 极端不利情况下，流动性扛得住吗？
7. 有没有"灰犀牛"——大家都知道但没人讨论的风险？
8. 将主要风险按"概率 × 影响"矩阵归类。

### Module 14: 估值分析 (Valuation Analysis)

**Goal**: Determine whether the stock is cheap or expensive — and why.

1. 当前 PE / PB / EV/EBITDA 处于历史的什么分位？和同行中位数比？
2. 用当前价格反推，市场对公司未来 3-5 年的营收增速和利润率做了什么隐含假设？合理吗？
3. 有没有一个最简单直观的估值锚？
4. 增长预期占估值多少比例？占比越高，越脆弱。
5. 如果是"修复"逻辑——为什么现在便宜？之前什么事把估值打下来的？解决了多少？
6. 如果是"困境"逻辑——为什么困难？历史上类似情况多久走出来？
7. 有没有催化剂能让估值"上一个台阶"？
8. 现在估值隐含的预期回报率大概多少？有安全边际吗？
9. 用反向 DCF：当前价格隐含的未来 10 年 FCF 增速现实吗？
10. 历史上这个估值倍数对应的未来 1/3 年回报分布是怎样的？

### Module 15: 关键假设与情景分析 (Key Assumptions & Scenario Analysis)

**Goal**: Translate qualitative discussion into quantitative scenarios.

1. Base / Bull / Bear 三种情景下，3 年后营收、利润率、EPS 大概是多少？
2. 最关键的前 2-3 个驱动变量是什么？
3. 每个情景下，这些驱动变量分别怎么设？为什么？
4. 三种情景对应的估值倍数大概是多少？
5. 三种情景的概率权重怎样定？概率加权后的预期回报？
6. 当前市价隐含的是哪种情景？市场过于乐观还是悲观？
7. 有没有"尾部风险情景"——概率很低但清零级别？

**Scenario Table:**

| 情景 | 概率 | 关键变量假设 | 3年后营收 | 3年后EPS | 目标PE | 目标价 | 预期回报 |
|---|---|---|---|---|---|---|---|
| 🟢 Bull | X% | | | | | | +XX% |
| 🟡 Base | X% | | | | | | +XX% |
| 🔴 Bear | X% | | | | | | -XX% |
| | | **概率加权预期回报** | | | | | **+XX%** |

---

## Final Report Template

After discussion is complete, the final report follows this structure.
Skipped modules are marked `[本次未覆盖]`.

```markdown
# [公司名称]（[股票代码]）— 公司深度研究报告

> 讨论日期：[YYYY-MM-DD]
> 覆盖模块：[列出已讨论模块]
> 未覆盖模块：[列出跳过模块]

## 1. 一句话画像
## 2. 业务拆分
## 3. 发展历程
## 4. 产业链位置
## 5. 行业周期位置
## 6. 竞争对手分析
## 7. 护城河判断
## 8. 管理层与治理
## 9. 财务健康度体检
## 10. 股东回报策略
## 11. 投资逻辑 + 催化剂时间线
## 12. 市场分歧与变体认知
## 13. 风险清单
## 14. 估值分析
## 15. 关键假设与情景分析
```

---

## Discussion Rules

1. **One module at a time.** Don't jump ahead.
2. **Adapt question depth.** Select 3-5 most relevant questions per module based on the company.
3. **Challenge the user.** If an answer feels shallow, push back: why, how do you know.
4. **Data first.** When a claim is made, ask: what's the evidence?
5. **Flag data gaps.** Use `[待确认]` rather than fabricating.
6. **You can say skip.** Any module can be skipped — mark `[本次未覆盖]`.
7. **No fabricated data.** Numbers come from sources or discussion only.
8. **Think in scenarios, not point estimates.**

## Quick-Start (15-20 min)

For rapid research, prioritize: Module 1 → 2 → 9 → 11 → 14.
