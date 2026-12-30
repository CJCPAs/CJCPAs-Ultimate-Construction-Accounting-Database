# E. Sampling and Testing

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

How to choose what to test, how many items to test, and what a finding means. AU-C 530 covers audit sampling; AU-C 500 covers the other ways to select items. Follow your firm's sampling guidance where it differs.

---

## Three Ways to Select Items

| Method | Contractor example | Can you project errors? |
|---|---|---|
| **Test everything** | All five open jobs; every debt agreement | Nothing to project |
| **Pick specific items** | Jobs over $1 million; invoices over $50,000; unusual entries | **No.** You learn about those items only |
| **Sample** | 59 of 1,900 smaller subcontractor and material invoices, selected at random or by dollar unit | **Yes.** You must project |

Most contractor audits combine them. Jobs are few and large, so pick them by size and risk. Costs are many and small, so sample them.

**Common mistake:** testing the 15 largest invoices, covering 69% of the dollars, and concluding on the other 31%. Decide whether the untested part could be materially wrong. If it could, it needs its own work.

For choosing jobs, see [WIP Audit: Sample Selection](../../07-WIP-Audit-Comprehensive/README.md#4-sample-selection).

---

## Testing Controls: How Many?

These are the smallest samples that support the stated conclusion for a control that operates many times. They come from the binomial distribution, which assumes a random sample from a large population.

| Tolerable deviation rate | 90% confidence, no deviations | 90%, one deviation | 95% confidence, no deviations | 95%, one deviation |
|---|---|---|---|---|
| 5% | 45 | 77 | 59 | 93 |
| 10% | 22 | 38 | 29 | 46 |

**One deviation costs a lot.** If you test 45 invoices and find none without project manager approval, you can say with 90% confidence that the rate is no more than 5%. With one deviation in 45, the upper limit is 8.4%. With two, it is 11.4%.

Do not swap out a failed item, and do not call it "isolated" without evidence. Find the cause, then expand the test or rely less on the control.

For monthly and quarterly controls, see the smaller ranges in [Internal Controls](../../docs/03-financial-statement-audits/02-internal-controls.md#testing-internal-controls).

---

## Testing Costs: A Worked Dollar-Unit Sample

In dollar-unit (monetary unit) sampling, each **dollar** has an equal chance of selection, so larger invoices are more likely to be picked. It works well for overstatement. It is weak at finding **missing** costs; use the [search for unrecorded liabilities](../../docs/03-financial-statement-audits/03-substantive-procedures.md#liability-testing) for those.

### 1. Set up

```
Subcontractor and material cost for the year       $14,200,000
Tolerable misstatement                                 $191,250
Confidence                                                  90%
Expected misstatement                                      None
Factor for 90%, no misstatements                           2.31

Interval = $191,250 / 2.31 = $82,792, rounded down to $82,500

Invoices of $82,500 or more: 48 items, $9,400,000 - test all
Remaining: $4,800,000 / $82,500 = 58.2 -> sample 59
```

The factor depends on confidence: 3.00 at 95%, 2.31 at 90%, and 1.61 at 80%. If you expect some misstatement, the sample must be larger.

### 2. Test

For each invoice: agree it to the subcontract or purchase order, check that the work was approved, confirm the period, and **confirm the job number**.

### 3. Evaluate

Three errors, all overstatements of cost:

| Found in | Book | Correct | Error | Error as % of book | Projected |
|---|---|---|---|---|---|
| Large items, all tested | $96,000 | $90,000 | $6,000 | n/a | $6,000 (actual) |
| Sample item 1 | $4,000 | $0 | $4,000 | 100% | 100% × $82,500 = $82,500 |
| Sample item 2 | $12,000 | $9,000 | $3,000 | 25% | 25% × $82,500 = $20,625 |
| **Total** | | | **$13,000** | | **$109,125** |

Errors of $13,000 were found. The best estimate of the total is **$109,125**.

Then allow for sampling risk. Rank the sample errors from largest percentage to smallest, and apply the step-up factors for 90% (1.58, then 1.44):

```
Basic allowance       2.31 × $82,500            = $190,575
Item 1                $82,500 × 1.58            =  130,350
Item 2                $20,625 × 1.44            =   29,700
Large items           actual error              =    6,000
                                                  ────────
Upper limit                                       $356,625
Tolerable misstatement                            $191,250
```

The upper limit is above tolerable misstatement. **The sample does not support the balance.** Passing on "$13,000, immaterial" would be the wrong conclusion.

### 4. Respond

- Find the cause of each error and look for others like it.
- Ask management to investigate the population and correct it, then test the correction.
- Extend the work, or perform other procedures.
- Carry the **projected** error, not only the errors found, to the summary of misstatements.
- Reconsider the risk assessment and whether there is a control deficiency to report.

The factors are standard sampling values from the Poisson distribution, rounded; published tables may differ slightly. See this [explanation of the upper limit calculation](https://help.highbond.com/helpdocs/analytics/15/en-us/Content/analytics/data_preparation/sampling_data/evaluating_errors_in_a_monetary_unit_sample.htm).

---

## A Cost on the Wrong Job

In most industries, a cost coded to the wrong department does not change profit. For a contractor, it does, because each job's cost drives its revenue.

**Example.** $50,000 charged to job 2026-005 belongs to job 2026-001. The estimates to complete are right for both jobs.

| | 2026-005 | 2026-001 |
|---|---|---|
| Contract price | $12,000,000 | $5,350,000 |
| Cost to date, as recorded | $3,060,000 | $4,125,000 |
| Cost to complete | $7,140,000 | $475,000 |
| Revenue as recorded | $3,600,000 | $4,797,554 |
| Cost to date, corrected | $3,010,000 | $4,175,000 |
| Total cost, corrected | $10,150,000 | $4,650,000 |
| Revenue, corrected | $3,558,621 | $4,803,495 |
| **Change in revenue** | **($41,379)** | **$5,940** |

Total cost does not change, yet revenue and gross profit were overstated by **$35,439**. So for coding errors:

1. Do not net them to zero.
2. Rerun both jobs to find the effect.
3. Check whether either job becomes a loss job.
4. Ask who changed the coding and why. Moving cost off a fading job is a known way to hide the fade.

---

## Documentation Checklist

- [ ] Purpose of the test, and the assertion
- [ ] Population, and how you know it is complete (tie job cost detail to the ledger first)
- [ ] Selection method, and enough detail for someone else to reselect the items
- [ ] How the sample size was set: tolerable amount, confidence, expected errors
- [ ] What counts as an error, decided before testing
- [ ] Each error, its cause, and its effect on **both** cost and revenue
- [ ] Projected error, sampling risk, and conclusion

---

*Previous: [D. Income Statement Audit](../D-Income-Statement-Audit/README.md)*  
*Next: [WIP Audit](../../07-WIP-Audit-Comprehensive/README.md)*
