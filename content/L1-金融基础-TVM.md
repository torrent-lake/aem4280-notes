# L1: 金融基础复习 — Time Value of Money

## 基本公式

| 公式 | 表达式 |
|------|--------|
| **Future Value** | $FV = PV \times (1+r)^t$ |
| **Present Value** | $PV = \frac{FV}{(1+r)^t}$ |
| **72法则** | 翻倍年数 ≈ 72 / 利率(%) |

## 年金 (Annuity)

### 有限期等额年金 (Finite, Constant)
$$PV = C_1 \times \frac{1 - \frac{1}{(1+r)^t}}{r}$$

$$FV = C_1 \times \frac{(1+r)^t - 1}{r}$$

### 有限期增长年金 (Finite, Growing)
$$PV = \frac{C_1}{r - g} \times \left[1 - \left(\frac{1+g}{1+r}\right)^t\right]$$

## 永续年金 (Perpetuity)

### 等额永续 (Infinite, Constant)
$$PV = \frac{C}{r}$$
> 注意: 价值在第一期支付的 **前一期**

### 增长永续 (Infinite, Growing) — Gordon Growth Model
$$PV = \frac{C_1}{r - g}$$

> 要求: $r > g$

## 年金公式推导 (考过)

**方法: 错位相减法**
1. 写出 $FV = C_1 + C_1(1+r) + C_1(1+r)^2 + \cdots + C_1(1+r)^{T-1}$
2. 乘以 $(1+r)$: $(1+r) \times FV = C_1(1+r) + C_1(1+r)^2 + \cdots + C_1(1+r)^T$
3. 相减: $r \times FV = C_1(1+r)^T - C_1$
4. 得: $FV = C_1 \times \frac{(1+r)^T - 1}{r}$

PV 推导类似: 除以 $(1+r)$ 再相减。

## 典型例题

### DDM (Dividend Discount Model)
- **Bank of North America**: Year 1 div=$7, Year 2=$10.50, Year 3=$13.50, then 1.5% growth forever, r=5%
  - 先用 Gordon Growth 算 $t=3$ 的终值: $P_3 = \frac{13.50 \times 1.015}{0.05 - 0.015} = \$391.5$
  - 再把所有现金流折现到 $t=0$

### 多阶段 DDM
- 前N年高增长 → 之后永续增长
- 用 CAPM 算折现率: $r = r_f + \beta \times (r_m - r_f)$
- 用 Gordon Growth 算终值 $P_N$, 再折现全部现金流到 $t=0$

### Walmart Live Case
- 几何平均收益率计算
- 杠杆收益率: 借 $500 (利率1%), 投 $1500
- 复利计算到未来年份
