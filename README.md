<div align="center">

# 🛒 Costco Cost of Capital (WACC)

### ✨ What return does Costco need to earn to keep its investors happy?

![Excel](https://img.shields.io/badge/Excel-DDEDF5?style=for-the-badge&logo=microsoftexcel&logoColor=32536B)
![Corporate Finance](https://img.shields.io/badge/Corporate%20Finance-E4F1DF?style=for-the-badge)
![CAPM](https://img.shields.io/badge/CAPM-F7E6D5?style=for-the-badge)
![Goal Seek](https://img.shields.io/badge/Goal%20Seek-EAE2F5?style=for-the-badge)

**Gonzaga University**

[📊 See the result](#-a-look-at-the-result) · [📝 Report (PDF)](Costco-WACC-Report.pdf) · [📗 Excel model](Costco-WACC-Model.xlsx) · [📂 WACC inputs](data/wacc_inputs.csv) · [🌐 Case study](https://vuanhthule.com/project-costco-wacc.html)

</div>

---

## 🌿 A little about the project

**WACC (weighted average cost of capital)** is the minimum return a company must earn on new investments to satisfy both its lenders and its shareholders. It is the discount rate behind capital budgeting and valuation.

Our team estimated Costco's WACC from its **2024 10-K**, **bond prices**, and **market data as of April 18, 2025**.

```
WACC = weight of equity × cost of equity + weight of debt × cost of debt × (1 − tax rate)
Cost of equity (CAPM) = risk-free rate + beta × market risk premium
```

## ✨ Project at a glance

| 🎯 WACC | 🏦 Equity share of capital | 📉 Adjusted beta | 💵 Market value of equity |
| :---: | :---: | :---: | :---: |
| **6.65%** | **98.7%** | **0.754** | **$442.4B** |

## 📊 A look at the result

<div align="center">

<img src="assets/costco-wacc.svg" alt="Waterfall chart showing how Costco's 6.65 percent WACC is built" width="750">

*Because debt is only 1.3% of capital, Costco's WACC is almost the same as its cost of equity.*

</div>

| Input | Value | How we got it |
| --- | :---: | --- |
| 🏦 Market value of debt | $5,638.4M | 4 public bonds at market price + $1,126M private & Japan notes |
| 📈 Market value of equity | $442.4B | $994.50 × 444.89M diluted shares |
| ⚖️ Weights | 1.3% debt / 98.7% equity | Market value of debt ÷ total capital |
| 🇺🇸 Risk-free rate | 4.33% | 10-year U.S. Treasury yield |
| 📉 Beta | 0.754 | Bottom-up beta, adjusted (⅔ × β + ⅓) |
| 🌍 Market risk premium | 3.09% | Implied from S&P 500 cash-flow forecasts |
| 💗 Cost of equity | **6.66%** | 4.33% + 0.754 × 3.09% |
| 🧾 Tax rate | 26% | Between Costco's 27.2% average and the 21% federal rate |
| 🎯 **WACC** | **6.65%** | |

### 🏦 Costco's public bonds

| Maturity | Coupon | Price | Market value | Yield to worst |
| --- | :---: | :---: | :---: | :---: |
| May 2027 | 3.000% | 97.76 | $977.6M | 4.11% |
| Jun 2027 | 1.375% | 94.23 | $1,177.9M | 4.14% |
| Apr 2030 | 1.600% | 87.33 | $1,528.3M | 4.43% |
| Apr 2032 | 1.750% | 82.86 | $828.6M | 4.63% |

<sub>Market value = face value × price ÷ 100. Costco has no bonds longer than 20 years, so we used all four public notes. Source: FactSet, April 2025.</sub>

### 📉 Bottom-up beta, weighted by what Costco sells

| Industry (Damodaran) | Share of 2024 sales | Unlevered beta |
| --- | :---: | :---: |
| 🥦 Grocery & food retail | 54.4% | 0.42 |
| 🛍️ General retail | 33.7% | 0.99 |
| ⛽ Oil/gas distribution | 12.0% | 0.54 |
| **Costco** | | **0.626** |

Relevered to 0.632, then adjusted: 0.632 × ⅔ + 1 × ⅓ = **0.754**

### 🌍 Choosing the market risk premium

We used Goal Seek to find the premium that makes forecast S&P 500 values match today's index level. We picked **cash flow per share (3.09%)** because it is less affected by accounting choices than earnings.

| Method | Implied MRP |
| --- | :---: |
| EPS | 1.27% |
| **Cash flow per share** ✅ | **3.09%** |
| Free cash flow per share | 0.38% |

## 🪄 How it works

| Step | What happens |
| --- | --- |
| 🏦 **Value the debt** | Mark public bonds to market and add private notes at book value |
| 📈 **Value the equity** | Share price × diluted shares outstanding |
| ⚖️ **Weight them** | Find each source's share of total capital |
| 💗 **Cost of equity** | CAPM with the 10-year Treasury, a bottom-up beta, and an implied MRP |
| 🧾 **Cost of debt & tax** | Use bond yields and pick a long-term tax rate |
| 🎯 **Combine** | Weight both costs to get WACC |

## 📁 Explore the materials

| File | What's inside |
| --- | --- |
| [📝 Written report (PDF)](Costco-WACC-Report.pdf) | Our full write-up with each step explained |
| [📗 Excel model](Costco-WACC-Model.xlsx) | Debt, MRP (Goal Seek), tax, beta, segment weights, and WACC tabs |
| [📂 WACC inputs](data/wacc_inputs.csv) | Every input and result in one table |
| [🏦 Public bonds](data/public_bonds.csv) | Coupon, maturity, price, market value, and yield for each bond |
| [📉 Beta build](data/beta_build.csv) | Sales weights and sector betas |
| [🖼️ Chart](assets/costco-wacc.svg) | The WACC build-up chart above |

## 🌱 What I learned

This case showed me how much judgment goes into a "simple" number: which bonds count, which beta to trust, and which premium to use. Documenting each choice made our estimate easy to explain and defend.

## 🔍 A note on sensitivity

Because debt is only 1.3% of Costco's capital, the cost of debt barely moves the answer. Our model used a 7.42% pre-tax rate. Using the bonds' 4.33% average yield instead gives a WACC of **6.62%**.

---

<div align="center">

**Built with curiosity, spreadsheets, and a love for finance. 💗**

*Team project with three classmates · BFIN 423 Financial Management Cases*
*Sources: Costco Form 10-K (2024), FactSet, Damodaran's Betas by Sector (NYU Stern)*

[Personal Finance Health Checker](https://github.com/thule3002/personal-finance-health-checker) · [Spokane Housing Market Analysis](https://github.com/thule3002/spokane-housing-market-analysis) · [Enigma 2.0 Portfolio](https://github.com/thule3002/enigma-portfolio-optimization) · [Coffee Shop Customer Analysis](https://github.com/thule3002/coffee-shop-customer-analysis) · [Charles Book Club](https://github.com/thule3002/charles-book-club-classification) · [Back to my GitHub](https://github.com/thule3002)

</div>
