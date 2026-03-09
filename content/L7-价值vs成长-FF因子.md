#AEM4280 #FamaFrench #价值溢价 #Prelim1

# L7: 价值 vs 成长 & Fama-French 因子

---

## 安全边际 (Margin of Safety)

### 核心理念

> [!info] 📖 定义：安全边际 (Margin of Safety)
> 安全边际取决于==价格 (Price)== 与==内在价值 (Value)== 之间的差距。你想买的是价值远高于价格的股票。

> [!quote] 🎓 教授原话 — Benjamin Graham
> "The margin of safety is dependent on the price paid for any security — it will be larger at one price, smaller at some higher price, and non-existent at some still higher price."

- Graham 的做法：寻找不受欢迎的股票，低 ==P/E==、低 ==P/B==，然后深入分析财务报表和脚注，寻找**隐藏资产** (hidden assets)，例如被市场忽视的对其他公司的投资
- Graham 时代主要看**资产**：如果资产很多但交易价格很低，就可能被低估

> [!quote] 🎓 教授原话 — Warren Buffett
> "Rule #1: Don't lose money. Rule #2: Don't forget Rule #1."

- 现代[[L6-价值投资|价值投资]]更多关注公司的**盈利能力** (profit generating ability)，而非仅仅看资产
- 但核心逻辑不变：买入盈利能力强但价格便宜的公司

---

### Seth Klarman — 经典价值投资者

> [!example] 📌 案例：Seth Klarman 与 Baupost Group
> - **Cornell 校友**，亿万富翁，endowed Cornell 的 Common Hall（每天路过的那栋楼）
> - 创立 **Baupost Group**（波士顿私人投资合伙基金，本质是对冲基金）
> - 他的投资哲学本质上是 Benjamin Graham 价值投资的现代升级版

**著作："Margin of Safety: Risk-Averse Value Investing Strategies for the Thoughtful Investor"**
- 已绝版，eBay 上二手书售价约 ==$5,000==（网上可能找到高清 PDF）

> [!quote] 🎓 教授的 Seth Klarman 趣闻
> Klarman 曾来 Dyson 做客座讲座，带了一本自己的书作为纪念品送给 Cornell。校友事务官员收到后非常感谢，但 Klarman 离开后，他不知道该怎么处理这本书。最终他把书放进了图书馆流通。后来有人意识到这本书价值 $5,000，于是书被"报告遗失"，"遗失"者支付了 $20 的替换费用，剩下的差价就不言自明了。

---

### 催化剂 (Catalysts) — 避免 Value Trap 的关键

> [!quote] 🎓 教授原话 — Seth Klarman
> "Value investors are always on the lookout for catalysts. When buying assets at a discount from underlying value — that's the hallmark of value investing — but the partial or total realization of underlying value through a catalyst is an important means of generating profit. The presence of catalysts also serves to reduce risk."

> [!danger] 🔥 必考点：催化剂与价值陷阱
> - 仅仅买便宜股票不够 → 你还需要==催化剂==让价格向价值收敛
> - 催化剂 = 某些事件让市场重新认识到公司的真实价值
> - **没有催化剂** → 股票可能长期维持低估 → ==价值陷阱 (Value Trap)==
> - **有催化剂** → 价值更快收敛到价格 → 降低风险、加速获利

---

## Fama-French 三因子模型 ([[Prelim1-样题解析|样题 Q5]])

### 背景

> [!info] 📖 定义：Fama-French 三因子模型
> Fama-French 三因子模型是行业中最广泛使用的==风险调整模型==，用于评估股票是否产生了 ==alpha==。它总结了文献中能够解释股票收益差异的三个关键特征。

> [!tip] ⭐ 考试提示
> 教授强调：这个模型在行业中被广泛应用，所以需要深入理解其构建过程。

### 三个因子

| 因子 | 名称 | 含义 | 直觉 |
|------|------|------|------|
| **MKT-RF** | Market Risk Premium | 市场收益 - 无风险利率 | 市场整体波动了多少 |
| **SMB** | Small Minus Big | 小盘股收益 - 大盘股收益 | 小盘股在这段时期是否跑赢大盘股 |
| **HML** | High Minus Low | 高 B/M 收益 - 低 B/M 收益 (价值因子) | 价值股是否跑赢成长股 |

> [!warning] ⚠️ 注意：B/M 与 P/B 的关系
> - 高 ==Book-to-Market== = 低 ==Price-to-Book== → **价值股**
> - 低 ==Book-to-Market== = 高 ==Price-to-Book== → **成长股**

---

### HML 因子构建 (Double Sort — 必考)

#### 为什么不用简单方法？

> [!question] 💬 课堂讨论
> 简单方法：直接把高 B/M 股票收益减去低 B/M 股票收益。但 Fama-French 选择做 ==double sort==，原因是要**控制 size 的影响**。

#### Double Sort 详细步骤

```mermaid
flowchart TD
    A["🏦 全部股票"] --> B["Step 1: 按规模排序<br/>用 NYSE 中位数市值"]
    B --> S["Small (S)<br/>低于中位数"]
    B --> Big["Big (B)<br/>高于中位数"]

    S --> S1["Step 2: 按 B/M 排序"]
    Big --> B1["Step 2: 按 B/M 排序"]

    S1 --> SL["S/L<br/>底部 30%"]
    S1 --> SM["S/M<br/>中间 40%"]
    S1 --> SH["S/H<br/>顶部 30%"]

    B1 --> BL["B/L<br/>底部 30%"]
    B1 --> BM["B/M<br/>中间 40%"]
    B1 --> BH["B/H<br/>顶部 30%"]

    SH & BH --> HML_H["High 组平均"]
    SL & BL --> HML_L["Low 组平均"]
    HML_H --> HML["HML = High - Low"]
    HML_L --> HML
```

> [!danger] 🔥 必考点：Double Sort 构建流程

**Step 1: 按规模排序**
- 用 **NYSE 中位数市值** → 分为 ==Small (S)== 和 ==Big (B)==

**Step 2: 按 Book-to-Market 排序**
- 底部 ==30%== = Low (L), 中间 ==40%== = Medium (M), 顶部 ==30%== = High (H)

**Step 3: 构成 6 个组合**

|  | **Low B/M (L)** | **Medium B/M (M)** | **High B/M (H)** |
|--|-------------|-----------------|---------------|
| **Small (S)** | S/L | S/M | S/H |
| **Big (B)** | B/L | B/M | B/H |

**Step 4: 计算因子**

$$\text{SMB} = \frac{(S/H + S/M + S/L)}{3} - \frac{(B/H + B/M + B/L)}{3}$$

- SMB = 所有小盘组合的**平均收益** - 所有大盘组合的**平均收益**
- 对 H、M、L 三组等权平均 → ==消除 value 对 size 因子的污染==

$$\text{HML} = \frac{(S/H + B/H)}{2} - \frac{(S/L + B/L)}{2}$$

- HML = 高 B/M 组的**平均收益** - 低 B/M 组的**平均收益**
- 对 Small 和 Big ==等权重== (各占 50%) → ==避免 size contamination==

#### 为什么 HML 对 Small 和 Big 等权重？

> [!quote] 🎓 教授原话
> 我们不希望所有的 value premium 都来自大盘股或者小盘股。我们想要给小盘和大盘各一半权重，这样 value 因子就不会被 size 效应污染。同理，SMB 也对 H、M、L 等权重，以避免 value 效应污染 size 因子。

| 问题 | 解决方案 |
|------|----------|
| 如果 HML 只用大盘股构建 | 价值溢价可能只反映大盘股的特征 |
| 如果 HML 只用小盘股构建 | 价值溢价可能只反映小盘股的特征 |
| **Double sort 等权平均** | **确保 HML 纯粹反映价值因子，不受 size 污染** |

> [!abstract] 📋 本节要点
> - ==Double Sort== 的目的是消除 size 与 value 之间的交叉污染
> - HML 对 S 和 B 等权 → 纯粹的价值因子
> - SMB 对 H、M、L 等权 → 纯粹的规模因子
> - 6 个组合由 2×3 排序构成（size 用中位数，B/M 用 30/40/30 分位）

---

### [[Prelim1-样题解析|样题 Q5]] 计算示例

> [!tip] ⭐ 考试提示
> 给定 6 个组合的收益率：
> - **SMB** = Average(S 组) - Average(B 组)
> - **HML** = Average(H 组) - Average(L 组)

---

### 数据来源

- Fama-French 因子数据可以从 **Ken French 网站**（Dartmouth 教授）下载
- 提供每周、每月的因子收益率数据，跨越多年
- 目前已有**五因子模型**（在原始三因子基础上增加了因子）
- 可用于风险调整和[[L6-价值投资|价值策略]]表现评估

---

## Dimensional Fund Advisors (DFA)

> [!example] 📌 案例：学术研究 → 投资实践
> - **David Booth**（Eugene Fama 和 Kenneth French 的学生）创立
> - 管理规模：==$600 Billion==
> - Booth 捐赠命名了 **Chicago Booth School of Business**（芝加哥大学商学院）
> - 直接将 Fama-French 研究应用于投资产品

### 投资逻辑

| 类型 | 风险 | 预期收益 |
|------|------|----------|
| **小盘价值股 (Small Cap Value)** | **高风险** | **高预期收益** |
| **大盘成长股 (Large Cap Growth)** | **低风险** | **低预期收益** |

- DFA 在网站上展示其投资风格：基于 value vs growth、small vs large 的维度
- Fama-French 三因子是他们最初的因子模型，后续增加了更多因子
- **行业意义**：学术研究直接转化为管理 ==$600B== 的投资实践

---

## 价值溢价 (Value Premium)

### 定义

> [!info] 📖 定义：价值溢价 (Value Premium)
> $$\text{Value Premium} = \text{HML} = R_{\text{高B/M}} - R_{\text{低B/M}}$$
> - ==HML > 0== → 价值股跑赢成长股 → 存在正的价值溢价
> - ==HML < 0== → 成长股跑赢价值股 → 价值溢价为负

---

### 长期: 价值跑赢成长

> [!success] ✅ 关键发现：长期价值溢价 (1927-2024)

| 统计量 | 数值 (1927-2024) |
|--------|------------------|
| **年化均值** | ==+4%== (价值跑赢成长) |
| **标准差** | ==15%== |
| **含义** | 长期来看价值溢价显著为正，但波动巨大 |

> [!tip] 🔬 教授论文
> 教授提到：我们实际上写了一篇论文研究这个问题。长期来看价值股是跑赢成长股的。

---

### 近期: 成长经常跑赢价值

- 价值溢价波动很大，可以持续数年为负
- 最近 ==10 年==价值溢价更偏负 → 价值股跑输成长股
- 短期内趋势不够清晰

---

## 价值-成长周期预测

### 方法 1: Value Spread (价值利差)

> [!info] 📖 定义：Value Spread
> $$\text{Value Spread} = \text{高B/M组的B/M} - \text{低B/M组的B/M}$$
> **直觉解释：** Value Spread 衡量的是价值股相对于成长股的"==便宜程度=="。

| Value Spread | 含义 | 未来价值溢价 |
|---|---|---|
| **高** | 价值股非常便宜 (相对成长股) | **高** → 买价值 |
| **低** | 价值股不那么便宜 | **低** → 价值优势不明显 |

---

### 方法 2: Implied Cost of Capital (隐含资本成本)

> [!tip] 🔬 教授论文：Implied Cost of Capital
> $$\text{Implied Value Premium} = IRR(\text{价值股}) - IRR(\text{成长股})$$
> 该方法==优于所有其他价值溢价预测指标==（包括 Value Spread）。

#### 核心思路

- 对每只股票：计算使 **价格 = 预测未来股息现值 + 终值** 的==内部收益率 (IRR)==
- 这个 IRR 就是 **Implied Cost of Capital**（隐含资本成本）

#### IRR 的直觉解释 — 类比债券 YTM

> [!info] 📖 定义：Implied Cost of Capital
> 就像债券的 ==Yield-to-Maturity (YTM)== 是让债券价格等于未来所有息票和面值现值的折现率，Implied Cost of Capital 是让**股票价格等于未来所有预期股息和终值现值的折现率**。

| 类比 | 债券 | 股票 |
|------|------|------|
| **价格** | 债券市场价格 | 股票市场价格 |
| **未来现金流** | 息票 + 面值 | 预期股息 + 终值 |
| **求解的折现率** | ==YTM== | ==Implied Cost of Capital (IRR)== |

#### 预测能力

> [!success] ✅ 关键发现
> - **当隐含价值溢价高** → 未来价值跑赢成长的幅度大
> - ==优于所有其他价值溢价预测指标==（包括 Value Spread）

```mermaid
flowchart LR
    subgraph 预测指标
        VS["Value Spread<br/>高B/M - 低B/M"]
        ICC["Implied Cost of Capital<br/>IRR(价值) - IRR(成长)"]
    end

    subgraph 预测结果
        VP["未来价值溢价<br/>HML"]
    end

    VS -->|"一般预测力"| VP
    ICC -->|"更强预测力 ✅"| VP
```

---

## 为什么成长可以长期跑赢价值? ([[Prelim1-样题解析|样题 Q5e]])

### 直接原因

> [!danger] 🔥 必考点：成长跑赢价值的原因
> 1. 价值溢价不是确定的，有显著标准差（均值 ==4%==，标准差 ==15%==）
> 2. 几年时间内，成长股的==估值扩张 (valuation expansion)== 可以压倒价值
> 3. ==Value Spread== 较低时期，价值股没有明显的估值优势
> 4. 宏观环境（低利率）有时有利于成长股

### 教授课堂补充的深层原因

> [!quote] 🎓 教授原话
> - **价值投资需要超长期视角**：研究表明在 ==3-5 年==的长期视角下，价值投资更有效；但现实中很少有投资者真正能坚持 3-5 年
> - **短期情绪冲击**：如果市场情绪过度乐观，短期内可能出现大幅下跌；价值向价格的收敛需要时间
> - **现代公司价值更多来自未来**：过去（Graham/Buffett 早期时代）看的是当前 PE、当前资产；现在更多看 forward PE 和未来预期，不确定性更大
> - **中位数价值股表现不佳**：价值投资组合中，中位数个股其实表现很差，真正赚钱的是那些突出的少数股票 → 需要==深度研究 (deep research)==，而非简单地选高 B/M
> - **需要耐心 (patience)**：价值投资本质上是长期策略，短期无法看到效果
> - **做空风险**：如果你做空一家公司但它短期继续上涨，你面临 ==margin call== 的风险 → 价值投资更适合做多 (long)

---

## 价值投资的承诺与局限 (课堂讨论总结)

> [!abstract] 📋 本节要点：价值投资的承诺与局限

| 承诺 (Promises) | 局限 (Limits) |
|-----------------|---------------|
| 长期（1927-2024）价值跑赢成长约 ==4%/年== | 短期内成长可持续多年跑赢价值 |
| 有学术和实践支持（Fama-French, DFA） | 需要超长期视角（3-5年），多数投资者做不到 |
| Value Spread 和 Implied Cost of Capital 可预测周期 | 现代公司价值更多来自不确定的未来 |
| 催化剂可加速价值实现 | 没有催化剂可能陷入 ==Value Trap== |
| 深度研究可找到被低估的公司 | 中位数价值股表现很差，需要选股能力 |
| — | 做空面临 ==margin call== 风险 |
| — | **择时 (timing) 极其重要但极其困难** |

```mermaid
graph TD
    A["价值投资策略"] --> B{"是否有催化剂?"}
    B -->|"有"| C["价值实现<br/>价格 → 内在价值"]
    B -->|"没有"| D["⚠️ Value Trap<br/>长期低估"]

    C --> E{"投资期限?"}
    E -->|"3-5年+"| F["✅ 长期价值溢价 ~4%/年"]
    E -->|"< 3年"| G["❌ 短期成长可能跑赢"]

    D --> H["需要耐心等待<br/>或止损退出"]
```

---

## 附：投资者情绪与价值投资的关系

### Trading Volume 作为情绪指标 (Lee & Swaminathan)

> [!tip] 🔬 教授论文
> - **高交易量股票** → 更像成长股 / 热门股 → 后续收益较低
> - **低交易量股票** → 更像价值股 / 冷门股 → 后续收益较高
> - 将交易量整合进分析可以获得更好的投资表现
> - Lee & Wei 的研究表明该效应在全球范围内稳健

---

### Google 搜索作为情绪指标 (Da, Engelberg & Gao)

> [!example] 📌 案例：Google 搜索量预测市场走势
> - 当大量投资者搜索 "recession"、"unemployment"、"bankruptcy" 等关键词 → 人们特别悲观
> - 后续会出现==短期收益反转== (short-term return reversal)
> - Google 搜索与 University of Michigan Consumer Sentiment Index 相关，但 Google 数据更**实时**
> - 研究覆盖 ==40 个国家==，效应在全球范围内稳健

> [!success] ✅ 关键发现：情绪与收益的关系
> 同一周情绪高 → 收益高；但下一周 → 出现反转。==过度乐观预示未来回调，过度悲观预示未来反弹。==

---

### 对价值投资的启示

> [!warning] ⚠️ 注意：情绪指标的使用
> - Robinhood popularity score 应作为==反向指标 (contrarian indicator)== 使用
> - 零交易量的股票开始有交易量是好信号（开始获得关注）
> - 但如果太多人买入（==herding==）→ 后续收益为负

---

← [[L6-价值投资]] | [[AEM4280-Prelim1-总览]] | [[L8-动量策略]] →
