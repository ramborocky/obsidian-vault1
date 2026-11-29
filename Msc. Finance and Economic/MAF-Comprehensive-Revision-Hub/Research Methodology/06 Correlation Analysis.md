---
tags: [MAF, research-methodology, exam-revision]
---
# 06 Correlation Analysis

[[Research Revision Hub|← Dashboard]] · [[09 Mock Examination|Mock exam]]

> [!abstract] Learning outcomes
> By the end of this topic, you should be able to explain, calculate and interpret correlation coefficients.

## Q31 · Explain correlation analysis and its purpose.

- [ ] Attempted without notes · **5 marks** (practice)

> [!success]- Model answer
> Correlation measures the direction and strength of association. Pearson r measures linear association between paired numerical variables.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q32 · Identify and describe types of correlation using diagrams.

- [ ] Attempted without notes · **9 marks** (practice)

> [!success]- Model answer
> Positive: variables tend to increase together; negative: one tends to decrease as the other increases; zero Pearson correlation: no linear association. See diagrams below.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q33 · Explain the interpretation of the correlation coefficient.

- [ ] Attempted without notes · **6 marks** (practice)

> [!success]- Model answer
> Pearson r ranges from -1 to +1. Sign gives direction; absolute magnitude indicates linear strength; zero does not rule out nonlinear association.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q34 · Distinguish correlation and causation.

- [ ] Attempted without notes · **6 marks** (practice)

> [!success]- Model answer
> Correlation is association; causation means a change in one variable produces a change in another. Confounding and reverse causality can explain observed associations.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q35 · Explain applications in finance and accounting.

- [ ] Attempted without notes · **6 marks** (practice)

> [!success]- Model answer
> Assess associations between liquidity and profitability, advertising and sales, or asset returns for portfolio analysis. Association is not proof of impact.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q36 · Interpret +0.95, -0.85, +0.20 and 0.00.

- [ ] Attempted without notes · **8 marks** (practice)

> [!success]- Model answer
> Very strong positive; strong negative; weak positive; no linear association. Strength labels are illustrative, not universal thresholds.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q37 · Discuss limitations of correlation.

- [ ] Attempted without notes · **8 marks** (practice)

> [!success]- Model answer
> Does not establish causation; sensitive to outliers; Pearson may miss nonlinear relationships; restricted ranges and confounding may distort interpretation.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Q38 · Calculate and interpret Pearson correlation.

- [ ] Attempted without notes · **10 marks** (practice)

> [!success]- Model answer
> Use the worked exercise below; show sums, substitution, result, interpretation and causal limitation.
>
> **Answer technique:** Match the command word; develop each point and add a relevant example where appropriate.

## Correlation visual guide
```mermaid
flowchart TD
 A[Pearson correlation] --> B[Positive: rise together]
 A --> C[Negative: move oppositely]
 A --> D[Zero: no linear association]
 style B fill:#166534,color:#fff
 style C fill:#991b1b,color:#fff
 style D fill:#475569,color:#fff
```
```text
Positive       Negative       Near zero
|       •      | •            | •    •
|    •         |   •          |    •
|  •           |     •        | •     •
|•             |       •      |   •
+--------      +--------      +--------
```
## Pearson worked exercise

| X | Y | X² | Y² | XY |
|---:|---:|---:|---:|---:|
|2|4|4|16|8|
|4|5|16|25|20|
|6|7|36|49|42|
|8|10|64|100|80|
|10|14|100|196|140|
|30|40|220|386|290|

$$r=\frac{n\sum XY-\sum X\sum Y}{\sqrt{[n\sum X^2-(\sum X)^2][n\sum Y^2-(\sum Y)^2]}}$$

> [!success]- Worked solution
> $r=250/\sqrt{66000}=0.9731$ (approximately). Very strong positive linear association; causation is not established.

> [!warning] Exam trap
> Zero correlation does not imply independence. Correlation does not require two separate groups; paired observations are sufficient.

---
Source basis: RESEARCH METHODOLOGY.pptx, as retrieved in the preceding conversation. Model answers and marks are generated practice material; statistical clarifications and examples are supplementary.