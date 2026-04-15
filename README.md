# BNPL Eligibility Simulator

**Group 2 · Fintech Academic Project**

A Buy Now Pay Later eligibility calculator built in React.

## Quick Start

```bash
cd bnpl-simulator
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000)

## Features

- ✅ Real-time eligibility decision (Approve / Reject)
- ✅ BNPL credit limit = 20–30% of monthly income (adjusted for risk)
- ✅ Risk multiplier based on recent defaults
- ✅ 4 tenure options: 3, 6, 9, 12 months
- ✅ EMI breakdown table with principal + interest split
- ✅ Affordability check (EMI ≤ 30% of income cap)
- ✅ No-cost EMI comparison tip
- ✅ Fully responsive

## Eligibility Rules

| Credit History | Limit % of Income | Interest Rate |
|---|---|---|
| Excellent (750+) | 30% | 0% |
| Good (650–749)   | 25% | 12% p.a. |
| Fair (550–649)   | 20% | 18% p.a. |
| Poor (<550)      | 15% | 18% p.a. |
| No History       | — | Not eligible |

- BNPL limit is further reduced by risk multiplier based on defaults
- Max EMI cap: 30% of monthly income
- 5+ defaults → automatic rejection

## Sample Input (from spec)

```json
{
  "monthly_income": 40000,
  "credit_history": "good",
  "defaults": 0,
  "product_price": 12000
}
```

## Tech Stack

- React 18
- Pure CSS (no UI library)
- Google Fonts: Syne + DM Mono
