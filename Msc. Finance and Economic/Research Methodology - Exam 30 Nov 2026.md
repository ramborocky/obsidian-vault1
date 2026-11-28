---
tags: [MAF, research-methodology, exam, correlation]
exam: 2026-11-30
status: active
---
# 🎓 Research Methodology | Exam Command Centre

> [!danger] EXAM — Monday 30 November 2026
> **Priority: Correlation analysis.** Source: RESEARCH METHODOLOGY.pptx (192 slides). Supplementary calculations below are revision aids, not quotations from the lecturer.

[[MAF_Test_Sprint_30_Nov_2026]] · [[MAF & Life Dashboard]]

## 🔥 Revision checklist
- [ ] Define correlation and distinguish it from causation
- [ ] Calculate Pearson r without notes
- [ ] Interpret direction, strength and significance
- [ ] Explain variables and measurement scales
- [ ] Complete the mock questions

## 🔴 Correlation analysis
Slides 10, 62–63 and 154: correlational research examines associations between variables; the coefficient ranges from −1 to +1. The lecture uses study hours and exam scores as an example. Correlation does not establish causation.

```mermaid
flowchart TD
 A[Paired observations] --> B[Scatterplot]
 B --> C[Correlation coefficient]
 C --> D[Direction and strength]
 D --> E[Significance and limitations]
 classDef hot fill:#9f1239,color:#fff
 classDef cool fill:#155e75,color:#fff
 class A,C hot
 class B,D,E cool
```

### Supplementary calculation toolkit
Pearson measures linear association; Spearman measures monotonic rank association. Paired observations are needed; two separate groups are not required (clarification of slide 62).

$$
r=\frac{n\sum xy-\sum x\sum y}{\sqrt{[n\sum x^2-(\sum x)^2][n\sum y^2-(\sum y)^2]}}
$$

| X | Y | X² | Y² | XY |
|---:|---:|---:|---:|---:|
|1|2|1|4|2|
|2|4|4|16|8|
|3|3|9|9|9|
|4|5|16|25|20|
|5|6|25|36|30|
|15|20|55|90|69|

$$r=\frac{345-300}{\sqrt{(275-225)(450-400)}}=0.90$$

Strong positive linear association. This does not establish causality. In simple linear regression with an intercept, R² = 0.81.

> [!tip] Hypothesis test (supplementary)
> H₀: population correlation ρ = 0; H₁: ρ ≠ 0.
> $t=r\sqrt{(n-2)/(1-r^2)}=3.576$, df = 3.
> Two-sided critical t at 5% = 3.182. Reject H₀ under the usual Pearson test assumptions (independent paired observations, bivariate normality for exact inference).
> Statistical significance is not the same as practical importance.

| r | Meaning |
|---|---|
| +1 | Perfect positive linear association |
| 0 | No linear association |
| −1 | Perfect negative linear association |

> [!warning] Exam traps
> Zero correlation does not rule out nonlinear association. Outliers can distort Pearson r. Strength labels depend on context. A significance level is a preselected Type I error threshold, not a measure of evidence (clarification of slide 50).

## 🟠 Variables and measurement (slides 138–149)
Independent = explanatory/predictor; dependent = response/outcome. In observational studies predictors need not be manipulated.

| Scale | Meaning | Example |
|---|---|---|
| Nominal | Unordered categories | Facility type |
| Ordinal | Ordered categories | Satisfaction |
| Interval | Equal intervals, no true zero | Celsius |
| Ratio | Equal intervals, true zero | Income |

Likert: 1 strongly disagree, 2 disagree, 3 neutral, 4 agree, 5 strongly agree. Individual items are ordinal.

## 🟡 Lecture map
| Slides | Core content |
|---|---|
| 2–14 | Research definitions, purpose, exploratory, explanatory, descriptive, correlational; qualitative/quantitative; longitudinal/cross-sectional |
| 15–37 | Approaches, validity, reliability, objectivity, generalizability, ethics, methods versus methodology, research challenges |
| 38–51 | Problem definition, brainstorming, mind mapping, problem tree, SWOT, literature review, research questions and hypotheses |
| 53–74 | Design, study area, population |
| 75–112 | Sampling, sample size, proportional allocation |
| 113–137 | Primary and secondary data collection |
| 138–149 | Variables and scales |
| 150–161 | Analysis, tools, validity, reliability and ethics |
| 162–192 | Proposal writing |

```mermaid
flowchart TD
 A[Identify problem] --> B[Review literature] --> C[Specify purpose] --> D[Collect data] --> E[Analyse and interpret] --> F[Report and evaluate]
 classDef stage fill:#164e63,color:#fff
 class A,B,C,D,E,F stage
```

### Research approaches and design
Qualitative: words, themes, inductive interpretation. Quantitative: numeric data, statistical analysis, deductive testing. Mixed: integrate both.
Descriptive describes; exploratory investigates poorly understood problems; correlational examines association; experimental manipulates variables; case study investigates a bounded case in depth.

### Sampling
```mermaid
flowchart TD
 A[Sampling] --> B[Probability]
 A --> C[Non-probability]
 B --> D[Simple random]
 B --> E[Systematic]
 B --> F[Stratified]
 B --> G[Cluster]
 C --> H[Convenience]
 C --> I[Judgment or purposive]
 C --> J[Quota]
 C --> K[Snowball]
 classDef blue fill:#1d4ed8,color:#fff
 classDef orange fill:#9a3412,color:#fff
 class B,D,E,F,G blue
 class C,H,I,J,K orange
```
Stratified: sample from each stratum. Cluster: randomly select clusters. Probability sampling requires known nonzero selection probabilities, not necessarily equal ones.

Yamane formula (slides 101–104; formula reconstructed from named method):
$$n=\frac{N}{1+Ne^2}$$
For N=10,000 and e=.05, n=384.62, round up to 385. Slides 110–112: population 51, sample 45; allocation procurement 16, engineers 9, planning 20.

### Analysis and proposal
Descriptive statistics summarize; inferential statistics draw population inferences; content analysis identifies themes. Tools include SPSS, Stata, SAS, Excel, Python, R, MATLAB, EViews and NVivo.
Validity = accuracy of measurement; reliability = consistency. Ethics: voluntary participation, informed consent, anonymity, confidentiality, harm prevention and communication of results.
Proposal: title, preliminaries, introduction, literature review, methodology, references, appendices. Chapter one includes background, problem, objectives, questions/hypotheses, scope, limitations, significance and organization. Chapter three includes philosophy, approach, design, area, population, sampling, data sources, analysis, validity/reliability and ethics.

## 🧠 Active recall — supplementary mock
> [!question]- What does r = −0.85 mean?
> Strong negative linear association, not necessarily causation.

> [!question]- Why might Pearson r = 0 despite a relationship?
> A nonlinear relationship may have zero linear correlation.

> [!question]- Which sampling method selects people from every subgroup?
> Stratified random sampling if selection within strata is random.

> [!question]- What are H₀ and H₁ for a two-sided correlation test?
> H₀: ρ = 0; H₁: ρ ≠ 0.

## ⏱️ Suggested revision sprint
| Date | Task |
|---|---|
| 28 Nov | 45 min correlation calculation; 20 min variables and scales |
| 29 Nov | 45 min timed calculations; 30 min hypotheses and interpretation |
| 30 Nov | 15 min formula recall before exam |

> [!info] Source boundary
> This is a condensed revision note, not a complete transcription. The original deck remains the authority for course coverage. Added Pearson calculations, test procedure and mock questions are supplementary.
