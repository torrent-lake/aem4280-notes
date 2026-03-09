# Prelim 1 公式速查表

> 建议打印此页作为 Cheat Sheet

---

## 1. Time Value of Money

| 公式 | 表达式 |
|------|--------|
| Future Value | $FV = PV(1+r)^t$ |
| Present Value | $PV = FV/(1+r)^t$ |
| 72法则 | 翻倍年数 ≈ 72/r(%) |

### 年金

$$PV_{\text{annuity}} = C_1 \cdot \frac{1 - (1+r)^{-t}}{r}$$

$$FV_{\text{annuity}} = C_1 \cdot \frac{(1+r)^t - 1}{r}$$

### 增长年金

$$PV = \frac{C_1}{r-g}\left[1 - \left(\frac{1+g}{1+r}\right)^t\right]$$

### 永续年金

$$PV = \frac{C}{r} \quad \text{(constant)} \qquad PV = \frac{C_1}{r-g} \quad \text{(growing, Gordon Growth)}$$

---

## 2. CAPM

$$E[r_i] = r_f + \beta_i \cdot (r_m - r_f)$$

$$\text{Abnormal Return} = r_{\text{actual}} - E[r_i]$$

$$\text{CAR} = \sum \text{Abnormal Returns}$$

---

## 3. Event Study

$$\text{BHAR} = \prod(1 + r_t) - \prod(1 + r_{\text{expected},t})$$

$$\text{Abnormal Return}_t = r_t - \beta \cdot r_{m,t}$$

---

## 4. Value Added (Dollar Alpha)

$$\text{Value Added (\$)} = \alpha(\%) \times AUM(\$)$$

---

## 5. 卖空 (Short Selling)

### 费用
$$\text{Fee} = \text{Fed Funds Rate} - \text{Rebate Rate}$$

### 所需资金
$$\text{Total} = \underbrace{P \times Q \times 102\%}_{\text{Cash Collateral}} + \underbrace{P \times Q \times 50\%}_{\text{Reg-T Margin}}$$

### Equity %
$$\text{Equity \%} = \frac{\text{Account Value} - \text{Market Value of Borrowed}}{{\text{Market Value of Borrowed}}}$$

### Margin Call 触发
- **Reg-T Call**: Equity% < 52% → 7天内补至52%
- **Maintenance Call**: Equity% < 30-35% → 48小时内补至52%

### Mark-to-Market (股价上涨时)
- 新的 Cash Collateral = 新市值 × 102%
- 需要额外缴纳差额

---

## 6. Noise Trader Model (Shiller)

$$P = (1-\lambda)V + \lambda Y$$

- λ = 0: EMH; λ → ∞: 噪音交易者定价

---

## 7. Fama-French 因子

### 6个组合 (2×3 Double Sort)

|  | Low (L) | Medium (M) | High (H) |
|--|---------|------------|----------|
| **Small (S)** | S/L | S/M | S/H |
| **Big (B)** | B/L | B/M | B/H |

$$\text{SMB} = \frac{S/H + S/M + S/L}{3} - \frac{B/H + B/M + B/L}{3}$$

$$\text{HML} = \frac{S/H + B/H}{2} - \frac{S/L + B/L}{2}$$

### Value Spread

$$\text{Value Spread} = B/M_{\text{High group}} - B/M_{\text{Low group}}$$

---

## 8. 内部人需求 (Insider Demand)

$$\text{Insider Demand} = \frac{\text{Shares Bought} - \text{Shares Sold}}{\text{Total Shares Outstanding}}$$

---

## 9. Country Rotation Measure

$$\text{Rotation} = \frac{\sum |Δw_i|}{2}$$

---

## 10. 动量策略

- 按过去6个月收益排序 → 10组
- 买 R10 (winners), 空 R1 (losers)
- **Skip 1 month** 避免短期反转
- 持有 ~3个月

### 动量生命周期象限

|  | Low Vol | High Vol |
|--|---------|----------|
| **Winners** | 买入 (早期) | 避免 (晚期) |
| **Losers** | 避免 (晚期) | 做空 (早期) |

---

## 11. 封闭式基金

$$\text{Discount} = \frac{NAV - Price}{NAV}$$

$$NAV/\text{share} = \frac{\text{Total Assets} - \text{Liabilities}}{\text{Shares Outstanding}}$$

---

## 12. Short Interest 指标

$$\text{Short Interest Ratio} = \frac{\text{Shares Short}}{\text{Shares Outstanding}}$$

$$\text{Days-to-Cover} = \frac{\text{Shares Short}}{\text{Avg Daily Volume}}$$

> **必须 Detrend** 才能用于预测!
