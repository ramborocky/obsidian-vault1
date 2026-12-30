---
tags: [maf, module]
cssclasses: [maf]
area: maf
semester: 1
nbaa: "B1, C3"
lecturer: ""
confidence: 1
next_due: ""
author: Claude — study note, made-up numbers only
---

# Financial Management

**Lecturer:** · **Assessment split:** · **Exam date:** not confirmed (the hub says about 15 Feb 2027, the study plan says March 2027)

## Class pages
One line per class: the date and the 3-line summary from the bottom of that night's Cornell page.

- 

---

## Capital budgeting: should we spend this money?

You pay once now and money comes back over several years. Four methods test whether that is worth it.

| Method | The question it asks | Formula | Say yes when |
|---|---|---|---|
| **Payback** | When does my money come back? | Investment ÷ yearly cash flow | It is shorter than the limit you set |
| **ARR** | What % profit do I make a year? | Average profit ÷ average investment × 100 | It is above the target % |
| **NPV** | How much richer am I, in today's money? | Sum of (cash flow × discount factor) − investment | It is above 0 |
| **IRR** | What % does the project really earn? | The rate that makes NPV = 0 | It is above the required rate |

**The small formulas you need first**

| Item | Formula |
|---|---|
| Depreciation (straight line) | (Cost − sale value) ÷ years |
| Average profit | Yearly cash flow − depreciation |
| Average investment | (Cost + sale value) ÷ 2 |
| Discount factor | 1 ÷ (1 + r)^year |

> [!important] Cash or profit?
> Payback, NPV and IRR use **cash**. Only ARR uses **profit**, so only ARR takes off depreciation.

---

## Worked example: a juice stall

All amounts are in TZS '000. The stall costs **5,000** and brings in **2,000** cash a year for **4 years**. At the end of Year 4 it is sold for **1,000**. The required rate is **20%**.

**1 · Payback**

5,000 ÷ 2,000 = **2.5 years**

**2 · ARR**

- Depreciation: (5,000 − 1,000) ÷ 4 = 1,000
- Average profit: 2,000 − 1,000 = 1,000
- Average investment: (5,000 + 1,000) ÷ 2 = 3,000
- ARR: 1,000 ÷ 3,000 = **33.33%**

Some books divide by the original investment: 1,000 ÷ 5,000 = **20%**. Always write which one you used.

**3 · NPV at 20%**

| Year | Cash flow | Factor | Present value |
|---|---|---|---|
| 0 | (5,000) | 1.0000 | (5,000) |
| 1 | 2,000 | 0.8333 | 1,667 |
| 2 | 2,000 | 0.6944 | 1,389 |
| 3 | 2,000 | 0.5787 | 1,157 |
| 4 | 2,000 + 1,000 = 3,000 | 0.4823 | 1,447 |
| | | **NPV** | **660** |

NPV is above 0, so say yes.

**4 · IRR**

Try two rates, one with a positive NPV and one with a negative NPV:

- At 25%, NPV = 133
- At 30%, NPV = (317)

IRR ≈ 25% + 5% × 133 ÷ (133 + 317) = **26.5%**. Excel gives 26.4%, because the hand method is an estimate. Both are above 20%, so say yes.

**In Excel**, with Year 0 in B3 and Years 1 to 4 in C3 to F3:

```text
=NPV(20%,C3:F3)+B3
=IRR(B3:F3)
```

---

## Mistakes that lose marks

| Mistake | What goes wrong | Do this |
|---|---|---|
| Using the **average** cash flow for payback | The average includes the sale money from the last year. The stall gives 2,250 a year and 2.22 years, but the answer is 2.5 | Use the yearly cash. If the years are not equal, keep a running total |
| Using cash flow in ARR | ARR comes out too high | Take off depreciation first |
| Forgetting the sale value | The last year's cash is too low | Add it to the final year |
| Putting Year 0 inside Excel's NPV | Excel discounts it by one year. The stall gives 550, not 660 | Leave Year 0 outside and add it after |
| Choosing the highest IRR | A high % on a small amount can be less money | If only one project can be chosen, trust NPV |

**When the yearly cash is not equal** (investment 5,000):

| Year | Cash in | Still to recover |
|---|---|---|
| 1 | 1,500 | 3,500 |
| 2 | 2,500 | 1,000 |
| 3 | 2,000 | Recovered during this year |

Payback = 2 + (1,000 ÷ 2,000) = **2.5 years**

---

## What each method hides

- **Payback** ignores everything after the money is back, and treats a shilling in Year 3 like a shilling today.
- **ARR** uses profit instead of cash, ignores time, and has more than one formula.
- **NPV** is only as good as the discount rate and the cash forecasts.
- **IRR** is only a %, so it hides size. It can also give more than one answer if cash flows change sign more than once.

**Assumptions to state in any answer:** cash comes at the end of each year, the rate stays the same, the forecasts are right, and the sale value is received at the end of the last year.

---

## Practice

A machine costs **8,000** and brings in **3,000** cash a year for **4 years**. It is then sold for **2,000**. The required rate is **15%**. Find payback, ARR (average investment), NPV and IRR.

> [!question]- Answer (try it on paper first)
> - **Payback:** 8,000 ÷ 3,000 = **2.67 years**
> - **ARR:** depreciation 1,500, profit 1,500, average investment 5,000, so **30%**
> - **NPV:** 2,609 + 2,268 + 1,973 + 2,859 − 8,000 = **about 1,709**
> - **IRR:** NPV is 731 at 20% and (96) at 25%, so **about 24.4%**
> - **Decision:** yes. NPV is above 0 and IRR is above 15%.
>
> Done against a clock? Add 1 to `exam_q` in today's note.

---

## What I can't answer yet
Questions to take to the lecturer (Protocol rule 8).

- 

## Past-paper questions done
- 

## Links
[[MAF]] · [[Money and Motive]]
