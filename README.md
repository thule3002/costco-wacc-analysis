# Costco Cost of Capital (WACC)

**Excel · Corporate finance · Gonzaga University team project (Spring 2025)**

📖 **Case study:** [vuanhthule.com/project-costco-wacc.html](https://vuanhthule.com/project-costco-wacc.html) · 📄 [Full report (PDF)](Costco-WACC-Report.pdf)

## Question
What is the minimum return Costco must earn on new investments to satisfy its lenders and shareholders? We estimated Costco's **weighted average cost of capital** from its 2024 10-K, bond prices, and market data as of **April 18, 2025**.

```
WACC = wE × rE + wD × rD × (1 − t)
rE (CAPM) = rf + β × MRP
```

![WACC build-up](images/costco-wacc.svg)

## Inputs

| Input | Value | How we got it |
|---|---:|---|
| Market value of debt | $5,638.4M | Four public bonds marked to market ($4,512.4M) plus private and Japan notes at book value ($1,126M) |
| Market value of equity | $442,443M | $994.50 share price × 444.89M diluted shares |
| Weights | 1.26% debt / 98.74% equity | MVD ÷ (MVD + MVE) |
| Risk-free rate | 4.33% | 10-year U.S. Treasury yield |
| Beta | 0.754 | Bottom-up from Damodaran sector betas weighted by 2024 sales: unlevered 0.626, relevered 0.632, adjusted (⅔ × β + ⅓) |
| Market risk premium | 3.09% | Implied from S&P 500 cash-flow-per-share forecasts with Goal Seek (EPS gave 1.27%, FCF 0.38%) |
| Cost of equity | 6.66% | 4.33% + 0.754 × 3.09% |
| Tax rate | 26% | Between Costco's 27.2% average effective rate and the 21% federal rate |
| **WACC** | **6.65%** | |

### Public bonds

| Maturity | Coupon | Price | Market value | Yield to worst |
|---|---:|---:|---:|---:|
| May 2027 | 3.000% | 97.76 | $977.6M | 4.11% |
| Jun 2027 | 1.375% | 94.23 | $1,177.9M | 4.14% |
| Apr 2030 | 1.600% | 87.33 | $1,528.3M | 4.43% |
| Apr 2032 | 1.750% | 82.86 | $828.6M | 4.63% |

Costco has no bonds longer than 20 years, so we used all four public notes.

## Takeaway
- Costco is financed almost entirely with equity, so its WACC is essentially its cost of equity.
- The low beta reflects steady demand for groceries and essentials.
- **Sensitivity:** with only 1.3% debt, the cost of debt barely moves the result.
  - Our model used a 7.42% pre-tax rate.
  - Using the bonds' 4.33% average yield instead gives 6.62%.

## Files
| File | What it is |
|---|---|
| `Costco-WACC-Model.xlsx` | Excel model: debt, MRP (Goal Seek), tax, beta, segment weights, and WACC tabs |
| `Costco-WACC-Report.pdf` | Written report |
| `images/` | Chart used on the portfolio site |

*Team project with three classmates for BFIN 423, Financial Management Cases. Sources: Costco Form 10-K (2024), FactSet, and Damodaran's Betas by Sector (NYU Stern).*
