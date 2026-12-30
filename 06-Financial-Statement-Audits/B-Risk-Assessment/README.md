# B. Risk Assessment

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

This page turns general construction risks into risks by assertion, then shows how to measure which jobs could cause a material misstatement. For planning steps, materiality, and the request list, see [Audit Planning](../../docs/03-financial-statement-audits/01-audit-planning.md).

The examples use the five-job WIP schedule in [WIP Schedules](../../docs/01-construction-accounting-fundamentals/04-wip-schedules.md). Ratings are illustrative; assess each engagement on its own facts.

---

## The Rules in Brief

Risk assessment is governed by AU-C 315, as revised by SAS No. 145:

- Assess **inherent risk** by assertion, on a spectrum. Risks near the upper end are **significant risks**.
- Assess **control risk** separately. If you do not plan to test whether controls operate effectively, control risk is at maximum and the risk of material misstatement equals inherent risk.
- Evaluate the design and implementation of the controls the standard identifies, including those over significant risks, even on a fully substantive audit.
- Presume a fraud risk in revenue recognition unless you document why it is rebutted. Treat management override of controls as a significant risk on every audit (AU-C 240).

Background: [summary of SAS 145](https://cpahalltalk.com/sas-145/) (secondary source).

---

## Risks by Assertion

| What could go wrong | Assertions | Typical inherent risk | Where to find the response |
|---|---|---|---|
| Estimated cost to complete is too low, so percent complete and revenue are too high | Revenue accuracy; contract asset valuation | High, usually significant | [Estimates to complete](../../docs/03-financial-statement-audits/04-revenue-testing.md#step-5-evaluate-estimates-to-complete), [estimate manipulation](../../docs/06-common-issues/04-estimate-manipulation.md) |
| Unapproved change orders or claims are in the contract price without support | Revenue occurrence, accuracy | High, usually significant when amounts are large | [Change order testing](../../docs/03-financial-statement-audits/04-revenue-testing.md#testing-change-orders) |
| Costs are moved from a losing job to a profitable one | Accuracy, classification | High if margins or bonuses depend on it | [Cost testing](../../docs/03-financial-statement-audits/05-cost-testing.md), [wrong-job example](../E-Sampling-Testing/README.md#a-cost-on-the-wrong-job) |
| A loss job is not identified, or the provision is measured wrong | Completeness, valuation | High when any job is near break-even | [Loss contracts](../../docs/03-financial-statement-audits/04-revenue-testing.md#testing-loss-contracts) |
| December subcontractor or supplier invoices are missing | Completeness, cutoff | Moderate to high | [Search for unrecorded liabilities](../../docs/03-financial-statement-audits/03-substantive-procedures.md#liability-testing) |
| Conditional retainage is shown as a receivable | Presentation | Moderate | [Retention: receivable or contract asset?](../../02-Balance-Sheet-Line-Items/A-Current-Assets/README.md#receivable-or-contract-asset) |
| A covenant violation leaves debt in the wrong classification | Presentation | Moderate; higher when ratios are tight | [Going concern and covenants](../../docs/06-common-issues/02-going-concern.md) |
| Rent, equipment, or loans with owner entities are not identified | Completeness, presentation | Moderate to high | [Related parties](../../docs/06-common-issues/03-related-party-transactions.md) |
| Payments go to fictitious workers or subcontractors | Occurrence | Depends on who approves and pays | [Fraud risk factors](../../docs/06-common-issues/01-fraud-risk-factors.md) |

---

## Which Jobs Matter: A Sensitivity Test

"Estimates are high risk" does not tell you where to spend time. Ask instead: **if the cost to complete is 10% too low, how much does revenue change?**

```
Revenue now      = contract price × cost to date / total estimated cost
Revenue if wrong = contract price × cost to date / (total estimated cost + 10% of cost to complete)
```

| Job | Contract | Cost to date | Cost to complete | Revenue now | Revenue if cost to complete is 10% higher | Overstatement |
|---|---|---|---|---|---|---|
| 2026-001 | $5,350,000 | $4,125,000 | $475,000 | $4,797,554 | $4,748,521 | $49,034 |
| 2026-002 | $3,200,000 | $1,925,000 | $825,000 | $2,240,000 | $2,174,757 | $65,243 |
| 2026-003 | $8,500,000 | $5,180,000 | $2,220,000 | $5,950,000 | $5,776,699 | $173,301 |
| 2026-004 | $2,100,000 | $1,480,000 | $370,000 | $1,680,000 | $1,647,059 | $32,941 |
| 2026-005 | $12,000,000 | $3,060,000 | $7,140,000 | $3,600,000 | $3,364,486 | $235,514 |
| **Total** | | | | **$18,267,554** | **$17,711,522** | **$556,032** |

Differences are rounded after calculation.

Suppose revenue for the year is $25,467,554, overall materiality is 1% ($254,676), and performance materiality is 75% of that ($191,007). Then:

- Job 2026-005 alone exceeds performance materiality, although it is only 30% complete.
- Job 2026-001 has the second-largest revenue to date but little exposure, because little work remains.
- A 10% bias across **all** jobs is more than twice overall materiality. Four of these five jobs already show margin fade, so test for a pattern, not only job by job.

The 10% is a planning input. Replace it with the client's own history: compare last year's estimates with how those jobs finished.

**Watch for loss jobs too.** If the higher cost estimate exceeds the contract price, add the [loss provision](../../01-Construction-GAAP-Fundamentals/README.md) to the exposure. None of the five jobs crosses that line at 10%.

---

## Linking Risk to Work

```
RISK RESPONSE - SAMPLE WORKPAPER

Risk:        Cost to complete on 2026-005 is understated
Assertions:  Revenue accuracy; contract asset valuation
Inherent:    Upper end of the spectrum - significant risk
             (size, 70% of cost still to come, margin already fading)
Controls:    CFO reviews job forecasts monthly. Design and
             implementation evaluated. Operation not tested, so
             control risk is at maximum
RMM:         Equal to inherent risk

Response:
1. Vouch committed cost to signed subcontracts and purchase orders
2. List scope not yet bought out and test the pricing used for it
3. Compare labor productivity to date with the rate in the forecast
4. Interview the project manager and superintendent separately
5. Compare costs after year-end with the forecast for those months
6. Compare prior forecasts for this job with what happened
```

"Discussed with the project manager" is inquiry. Inquiry alone does not answer a significant risk.

---

## Before You Finish

- [ ] Each significant account has risks by assertion, not one rating for the account
- [ ] Each significant risk has a specific response
- [ ] Joint ventures and related entities are considered (SAS No. 149 group audit rules apply to periods ending on or after December 15, 2026)
- [ ] The team discussion of fraud is documented
- [ ] Assessments are revised if testing contradicts them

---

*Previous: [Audit Planning](../../docs/03-financial-statement-audits/01-audit-planning.md)*  
*Next: [C. Balance Sheet Audit](../C-Balance-Sheet-Audit/README.md)*
