# Building the Engine



### PD

- So what do we need for PD?


    - Borrower characteristics
    - Loan characteristics
    - Payment history
        - ↓
   - Default? Yes/No
- Its basically a supervised classification problem, and is generally easier to get data for

### LGD
- Not as easy, for the simple fact that there are less loans that default compared to those that dont
- Add on the fact that the final LGD is often unclear as the recovery process for a lot of these may still be ongoing

- But this doesnt mean we stick with one assumed value, this can still be granular
    - For example, we can take a Segmented approach
       - Gold loan      → low LGD
       - Mortgage       → relatively low LGD
       - Auto loan      → moderate LGD
       - Personal loan  → higher LGD
       - Credit card    → high LGD
### CCF

- Not for this project, our data will be fully drawn loans
- No unused credit the borrower can draw
- Architecture will support adding of CCF/EAD modelling later though

### Staging
- How do you decide what stage a loan even belongs to?
- Staging should be a deterministic business-rules engine, not another ML model.

- The data provides inputs such as:

   - DPD;
   - default status;
   - borrower/loan information;
   - origination risk;
   - current risk measures.
- PD predicts risk. Staging applies policy to risk.

- Stage 3 is simple, if it has already defaulted, or the DPD is more than the threshold, it is in stage 3


### Measure of Deterioration

- Relative PD deterioration
- Minimum current PD floor
- DPD backstop
- Default status for Stage 3



# 2.4 — Staging Logic: Defining SICR Quantitatively

## The problem

IFRS 9 defines **Significant Increase in Credit Risk (SICR)** conceptually, but our ECL engine needs a **quantitative, codeable rule** to determine when a loan moves from Stage 1 to Stage 2.

The question is:

> How much has the borrower's credit risk deteriorated relative to where it started?

---

## Relative PD deterioration

A natural approach is to compare current PD with origination PD:

[
R = \frac{PD_{current}}{PD_{origination}}
]

For example:

[
PD_{origination}=2%
]

[
PD_{current}=10%
]

Then:

[
R=\frac{10%}{2%}=5
]

The borrower's PD has increased **5×**.

### Why use a ratio?

An absolute increase can behave differently across risk bands.

For example:

* 2% → 10% = +8 percentage points
* 20% → 28% = +8 percentage points

The absolute increase is identical, but the first borrower has experienced a much larger deterioration relative to their starting risk.

A ratio captures this relative deterioration:

[
\frac{10%}{2%}=5\times
]

versus:

[
\frac{28%}{20%}=1.4\times
]

---

## Problem with a pure ratio rule

A ratio-only rule can overreact to extremely small PDs.

For example:

[
0.0000001\rightarrow0.0000002
]

is a **2× increase**, but the resulting PD is still extraordinarily small.

Therefore:

> A large relative increase does not necessarily mean the resulting level of risk is economically significant.

---

## Proposed SICR structure

A better approach is to combine:

1. **Relative deterioration**, and
2. **An absolute/current-PD safeguard**

Conceptually:

[
\text{SICR if}
\quad
\frac{PD_{current}}{PD_{origination}}\geq R
\quad\text{AND}\quad
PD_{current}\geq P
]

where:

* (R) = required relative deterioration threshold
* (P) = minimum current-PD floor

For example, a hypothetical rule could be:

> Stage 2 if current PD is at least 2× origination PD **and** current PD is above a specified floor.

The actual thresholds are **not calibrated yet**. We should not assume that 2× or a particular PD floor is objectively correct without data and validation.

---

## `R × log(R)` idea

We considered a nonlinear relative-deterioration score:

[
S=R\log(R)
]

This does capture increasingly large relative deterioration:

* (R=1) → score = 0
* (R=2) → score ≈ 1.386
* (R=5) → score ≈ 8.047

However, it is still **only a function of the ratio**.

Therefore:

[
0.01%\rightarrow0.02%
]

and:

[
1%\rightarrow2%
]

both have:

[
R=2
]

and therefore the same (R\log(R)) score.

So the logarithmic transformation changes the shape of the relative-risk measure, but does **not** introduce information about the absolute level of risk.

It could therefore potentially be combined with an absolute-PD safeguard, but its additional complexity would need to justify itself against a simpler ratio-based rule.

---

## Current conceptual conclusion

The SICR rule should consider both:

[
\boxed{\text{Relative deterioration}+\text{absolute risk level}}
]

Other staging triggers can sit alongside this, such as:

* DPD-based backstops
* default status for Stage 3

The important distinction is:

> **PD predicts credit risk; the staging engine applies rules to determine whether that deterioration constitutes SICR.**

---

# 2.5 — Function Signature for the ECL Engine

## Purpose of `compute_ecl()`

The ECL engine should receive the outputs of the upstream modules rather than recreating them.

Inputs:

* **PD**
* **LGD**
* **EAD**
* **Stage**
* **Discount rate**
* relevant time/horizon information

The function's responsibility is to calculate ECL and use the **stage** to determine which ECL is applicable.

---

## Core expected outputs

The function should conceptually produce:

1. **12-month ECL**
2. **Lifetime ECL**
3. **Applicable ECL**

The applicable ECL is determined by stage:

```text
Stage 1
    → Applicable ECL = 12-month ECL

Stage 2
    → Applicable ECL = Lifetime ECL

Stage 3
    → Applicable ECL = Lifetime ECL
```

The function therefore needs to distinguish between **calculating the ECL figures** and **selecting which figure is recognized**.

---

## Simplified ECL calculation

The basic expected-loss decomposition remains:

[
EL=PD\times LGD\times EAD
]

With simplified discounting:

[
ECL
===

PD\times LGD\times EAD
\times
\frac{1}{(1+r)^n}
]

where:

* (r) = discount rate
* (n) = time until the expected loss occurs

For the simplified educational model:

### 12-month ECL

Because the horizon is 12 months, we can use:

[
n=1
]

assuming the discount rate is annual.

Therefore:

[
ECL_{12m}
=========

PD\times LGD\times EAD
\times
\frac{1}{1+r}
]

This is a **simplification for Version 1**.

---

## Lifetime ECL

For a lifetime calculation, (n) represents the relevant longer horizon.

For example, if we were illustrating a 20-year exposure:

[
n=20
]

giving the simplified form:

[
ECL_{lifetime}
==============

PD\times LGD\times EAD
\times
\frac{1}{(1+r)^{20}}
]

The important point is that **20 is not a universal lifetime**. It was simply the illustrative lifetime used in our earlier example.

In the actual engine, the relevant horizon should be variable.

---

## Important limitation of this simplified lifetime formula

The simplified formula treats the expected loss as though it occurs at a single point in time:

[
t=n
]

A genuine lifetime ECL calculation is more complicated because expected defaults and losses can occur at **multiple points throughout the remaining lifetime**.

Conceptually:

[
ECL_{lifetime}
==============

\sum_{t=1}^{n}
\frac{Expected\ Loss_t}{(1+r)^t}
]

That requires information about how default risk evolves over time, such as period-by-period/marginal default probabilities.

We have **not learned that machinery yet**, so it should not be prematurely introduced into Version 1.

---

## Current Version 1 mental model

For now, the engine can be thought of as:

```text
PD
LGD
EAD
Discount rate
Time horizon
       ↓
Calculate 12-month ECL
Calculate lifetime ECL
       ↓
Check Stage
       ↓
Stage 1 → 12-month ECL
Stage 2 → Lifetime ECL
Stage 3 → Lifetime ECL
       ↓
Return applicable ECL
```

The key architectural principle is:

> **`compute_ecl()` consumes PD, LGD, EAD and staging outputs. It should not secretly retrain the PD model, estimate LGD, calculate EAD, or determine SICR.**

Those are responsibilities of the upstream modules.
