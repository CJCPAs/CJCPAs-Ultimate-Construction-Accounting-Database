# D. Income Statement Audit Procedures

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

Most of a contractor's income statement is audited through the WIP schedule. This page covers what the WIP does not: tying the schedule to the income statement, and testing payroll, overhead, and interest.

| Line | Main work | Where |
|---|---|---|
| Contract revenue | Contract price, percent complete, change orders, losses, cutoff | [Revenue Testing](../../docs/03-financial-statement-audits/04-revenue-testing.md) |
| Cost of revenue | Labor, materials, subcontractors, equipment, cutoff | [Cost Testing](../../docs/03-financial-statement-audits/05-cost-testing.md) |
| WIP schedule as a whole | Estimates, trends, backlog | [WIP Audit](../../07-WIP-Audit-Comprehensive/README.md) |
| Revenue and cost in total | Tie to the WIP | [Test 1](#test-1-tie-the-wip-to-the-income-statement) |
| Payroll in total | Reconcile to Forms 941 | [Test 2](#test-2-reconcile-payroll-to-forms-941) |
| General and administrative | Line-by-line expectations | [Test 3](#test-3-general-and-administrative-expense) |
| Interest | Average-balance calculation | [Test 4](#test-4-interest-expense) |

All company figures below are made up.

---

## Test 1: Tie the WIP to the Income Statement

The WIP schedule is **cumulative** and usually lists only **open** jobs. The income statement covers **one year** and includes jobs finished during it. This reconciliation catches jobs left off the schedule.

```
                                        Revenue        Cost
Open jobs, cumulative (WIP)           $18,267,554   $15,770,000
Less: same jobs, through last year              0             0
Plus: jobs completed this year          7,200,000     6,430,000
                                      ───────────   ───────────
Expected for the year                 $25,467,554   $22,200,000
Per income statement                  $25,467,554   $22,200,000
                                      ───────────   ───────────
Difference                                     $0            $0

Gross profit: $25,467,554 - $22,200,000 = $3,267,554 (12.8%)
```

In this example every open job started this year, so the second line is zero. For jobs that began earlier, take cumulative revenue and cost from **last year's audited** schedule. Do the same for completed jobs: include only this year's part.

The revenue also agrees to the [backlog reconciliation](../../docs/03-financial-statement-audits/06-wip-audit-procedures.md#backlog-reconciliation).

**If it does not tie, look for:** a loss provision recorded only in the ledger, a completed job missing from the closed-job list, a change to a job after it closed, cost recorded in the ledger but not in job cost, and equipment or burden over- or under-applied.

---

## Test 2: Reconcile Payroll to Forms 941

Job cost and the ledger record wages **earned**. Form 941 reports wages **paid**. Medicare wages (line 5c) are the best comparison because they include employees' 401(k) deferrals.

```
Gross wages per ledger
  Job labor                                          $5,400,000
  Office and management salaries                      1,180,000
  Shop and yard                                         214,000
                                                     ──────────
                                                     $6,794,000
Less: accrued wages at end of year (not yet paid)      (185,000)
Plus: accrued wages at start of year (paid this year)   171,000
Less: pre-tax health premiums (cafeteria plan)          (94,000)
                                                     ──────────
Expected Medicare wages                              $6,686,000
Medicare wages per four Forms 941                     6,651,000
                                                     ──────────
Unexplained                                             $35,000
```

An unexplained difference in this direction means labor in the ledger was not reported as payroll. Possible causes include burden coded as wages, a labor accrual that was never reversed, or workers paid outside payroll. The last raises tax and worker-classification questions. Resolve it; do not pass on it only because it is small.

---

## Test 3: General and Administrative Expense

Set the expectation **before** looking at actual. Set the investigation threshold first, too. Here it is $50,000.

| Line | Last year | Expectation, and why | Expected | Actual | Difference |
|---|---|---|---|---|---|
| Salaries | $1,100,000 | 3% raises, plus a $90,000 hire on July 1 | $1,178,000 | $1,180,000 | $2,000 |
| Office rent | $180,000 | 2% increase in lease | $183,600 | $183,600 | $0 |
| Insurance | $210,000 | 8% increase per renewal | $226,800 | $229,000 | $2,200 |
| Professional fees | $130,000 | Per engagement letters | $135,000 | $187,400 | **$52,400** |
| Other | $280,000 | 3% inflation | $288,400 | $220,000 | **($68,400)** |
| **Total** | **$1,900,000** | | **$2,011,800** | **$2,000,000** | **($11,800)** |

The total is within $11,800 of the expectation, so a test of the total would pass. Two lines fail.

- **Professional fees:** read the invoices. Legal fees often reveal a claim or dispute that belongs in the attorney letters, the [contingency note](../../docs/07-financial-statement-footnotes/10-Commitments-Contingencies.md), and the job's estimated cost.
- **Other:** ask what moved. Overhead charged to jobs raises cost to date, which raises percent complete and revenue under cost-to-cost. ASC 340-40-25-8 requires general and administrative costs to be expensed as incurred unless the contract explicitly lets the contractor charge them to the customer.

Also read the detail for personal expenses of the owners, payments to related parties, and repairs that should have been capitalized.

---

## Test 4: Interest Expense

Debt was $2,100,000 at the start of the year and $1,900,000 at the end. The rate is 7%.

**Two-point average:** ($2,100,000 + $1,900,000) / 2 × 7% = **$140,000**. Recorded interest is $135,042. The gap is $4,958, which looks fine.

**Using quarter-end balances:** the line of credit peaked in the summer.

| Date | Debt |
|---|---|
| January 1 | $2,100,000 |
| March 31 | $2,050,000 |
| June 30 | $2,300,000 |
| September 30 | $2,000,000 |
| December 31 | $1,900,000 |

```
Average = (½ × 2,100,000 + 2,050,000 + 2,300,000 + 2,000,000
          + ½ × 1,900,000) / 4                     = $2,087,500
Expected interest = $2,087,500 × 7%                =   $146,125
Recorded                                           =   $135,042
Gap                                                =    $11,083
One month on $1,900,000 at 7%                      =    $11,083
```

The gap is exactly one month: December interest was not accrued. For a borrower with seasonal draws, use monthly or quarterly balances. An expense **higher** than expected can point to debt that is not on the books.

---

## Other Items

| Item | Procedure |
|---|---|
| Gain or loss on equipment | Recalculate from cost, accumulated depreciation, and proceeds. Check that it is inside operating income if that subtotal is shown ([details](../../03-Income-Statement-Line-Items/D-Other-Income-Expense/README.md)) |
| Equipment charged to jobs | Compare amounts charged with actual ownership and operating cost. Clear a material over- or under-charge at year-end ([equipment accounting](../../docs/01-construction-accounting-fundamentals/06-equipment-accounting.md)) |
| Owner pay and bonuses | Agree to board minutes. Check that year-end bonuses are accrued |
| Income taxes | Entity type first: S corporations and partnerships generally record no federal income tax. For C corporations, test current and deferred tax ([tax note](../../docs/07-financial-statement-footnotes/14-Income-Taxes.md)) |
| Journal entries | Required on every audit as a response to management override. For contractors, include entries that change job cost, estimates, or revenue near year-end, and entries between jobs |

---

*Previous: [C. Balance Sheet Audit](../C-Balance-Sheet-Audit/README.md)*  
*Next: [E. Sampling and Testing](../E-Sampling-Testing/README.md)*
