# Prelim 1 样题解析 (Sample Prelim with Solutions)

---

## 选择题 (6题 × 5分 = 30分)

### MC1: 事件研究 — 收购公告后CAR为零
- 答案: 与半强式有效性一致 (信息立即反映在价格中)

### MC2: 强式有效 + CEO死亡
- 如果只有董事知道 + 价格立即下跌 → 与强式一致
- 如果 WSJ 报道后才跌 → 半强式一致

### MC3: 会计公告在强式有效市场
- 强式: 所有信息都已反映 → 会计公告不应影响价格

### MC4: Royal Dutch/Shell Switch Trade
- RD/Shell 比例偏离 60/40 → 做空高估的, 买入低估的

### MC5: 空头被迫平仓的风险
- 出借方有权随时召回股票 (3天归还)
- 这是做空的 horizon risk

### MC6: Insider Silence
- 沉默比卖出更负面 → 诉讼风险使内部人不敢在坏消息前卖出

---

## Q1: 简答题 (20分)

### (a) Price-to-Book 与市场有效性
- P/B 高不代表股票高估; 可能反映公司真实的高增长/低风险
- 在有效市场中, P/B 高仅反映基本面的合理估值

### (b) 内幕交易与效率
- 内幕交易违反强式有效性 (内部信息尚未反映在价格中)

### (c) 一价定律为什么是 model-free
- LOOP 只要求相同证券有相同价格
- 不需要任何定价模型 (不需要 CAPM, 不需要 DDM)

### (d) Short Interest vs Days-to-Cover
- Short Interest = 做空股数 / 流通股
- Days-to-Cover = 做空股数 / 日均成交量 → 衡量平仓所需天数

---

## Q2: DDM 估值 — Walmart (20分)

### (a) Equity Cost of Capital
$$r = r_f + \beta(r_m - r_f) = 4\% + 0.8 \times 10\% = \mathbf{12\%}$$

### (b) DDM Share Value (5% growth)
$$P = \frac{D_1}{r - g} = \frac{D_0(1+g)}{r-g}$$
- 答案: **$1.39**

### (c) Growth = 10%
$$P = \frac{D_1}{0.12 - 0.10} = \mathbf{\$4.52}$$
> 注意: 对增长率假设非常敏感!

### (d) 如果 P = $6, implied growth rate?
$$6 = \frac{D_1}{0.12 - g} \Rightarrow g = \mathbf{11\%}$$

---

## Q3: 卖空计算 (25分) ★★★

### 做空 200 股 @ $100

### (a) 所需抵押
- Cash collateral = 200 × $100 × 102% = **$20,400**
- Additional margin = 200 × $100 × 50% = **$10,000**
- **总计 = $30,400**

### (b) 股价跌到 $80 时的 equity
- Equity = $30,400 - 200×$80 = **$14,400**
- Equity% = 14,400/16,000 = **90%** ✓

### (c) 股价涨到 $120 时的 equity
- Equity = $30,400 - 200×$120 = **$6,400**
- Equity% = 6,400/24,000 = **26.7%** → Maintenance Call!

### (d) Maintenance Margin Call 分析
- 26.7% < 30% → 触发 Maintenance Call
- 48小时内必须补至 52%

### (e) 机构投资者的 P&L (有 rebate/dividend)
- Short @ $100, cover @ $82 → 价格收益 = 200 × $18 = $3,600
- Rebate 收入
- 减去: 费用 + 股息支付
- **净利润 = $3,612**, 费用 = $408

---

## Q4: Double Sort 表格解读 — Frankel & Lee (20分) ★★★

### 题目: 36个月 buy-and-hold returns, 按 B/P 和 Vf/P 双重排序

### (a) Quintile 定义
- Q5 = 最高 B/P 或 V/P (最便宜/最被低估)
- Q1 = 最低 (最贵/最被高估)

### (b) 最低 V/P 组的 B/M Q5-Q1 差
- **-0.053** (不显著)

### (c) 为什么做 Double Sort?
- 控制一个变量, 看另一个变量的独立效果
- 类似于身高vs体重对投篮的影响分析

### (d) 结论
- 在每个 B/P 组内: V/P Q5-Q1 **显著** (都有星号)
- 在每个 V/P 组内: B/P Q5-Q1 **不显著**
- → **V/P 是真正驱动36个月收益的因子, 不是 B/M**

---

## Q5: Fama-French 因子构建 (20分) ★★★

### 给定6个组合的月收益率

### (a) SMB 计算
$$SMB = \frac{R_{SH} + R_{SM} + R_{SL}}{3} - \frac{R_{BH} + R_{BM} + R_{BL}}{3}$$
- 答案: **0.633%**

### (b) HML 计算
$$HML = \frac{R_{SH} + R_{BH}}{2} - \frac{R_{SL} + R_{BL}}{2}$$

### (c) Value Spread 计算
$$\text{Value Spread} = B/M_H - B/M_L$$
- 答案: **0.80**

### (d) HML 为什么对 S 和 B 等权
- 避免 size contamination: 如果小盘股多, HML 会混入规模效应
- 等权确保 HML 只反映价值因子

### (e) 为什么成长可以长期跑赢价值
- 价值溢价有较高标准差, 数年内可能为负
- 低利率环境有利于高增长公司估值扩张
- Value spread 低时, 价值相对成长没有明显估值优势
