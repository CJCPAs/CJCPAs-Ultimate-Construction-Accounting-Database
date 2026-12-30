# Year-End Close for a Contractor

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

A working order for closing December 31, 2026, followed by a worked example that carries four jobs from the WIP schedule to the balance sheet. It assumes a private company using US GAAP and cost-to-cost. If you report on the tax or another basis, the retainage and loss rules below may not apply.

**Spreadsheet:** the [WIP schedule template](../../templates/wip-schedule-template.xlsx) contains this example with live formulas. Replace the four jobs with yours, and check the formulas against your own policies before relying on it.

## Closing Checklist

Do these in order. Each step feeds the next.

### 1. Lock down job cost
- [ ] Accrue subcontractor and supplier invoices for work done through December 31, including invoices that arrive in January
- [ ] Accrue payroll and burden through December 31
- [ ] Clear over- or under-applied burden and equipment charges
- [ ] Move materials still in your control out of job cost and into inventory
- [ ] Review entries that move cost between jobs
- [ ] Tie job cost to the general ledger **before** computing revenue

### 2. Settle the contract price
- [ ] List every signed change order and tie it to the schedule
- [ ] List unapproved changes and claims. Include an amount only if it is enforceable and it is **probable** that a significant revenue reversal will not occur ([change orders](../02-industry-specific/03-change-orders.md))
- [ ] Reduce the price for liquidated damages you expect to owe

### 3. Refresh the estimates
- [ ] Get a new cost to complete from each project manager, in writing. Do not subtract cost to date from the old budget
- [ ] Compare last year's estimates with how those jobs finished
- [ ] Read January and February job cost before the statements are issued

### 4. Compute revenue, then losses
- [ ] Compute percent complete, revenue, and under- or overbilling for each job
- [ ] For each loss job, book: total expected loss × (1 - % complete)

### 5. Present the balances
- [ ] Sort retainage: still conditional, or waiting only on time
- [ ] Net each contract to one contract asset or one contract liability. Never net one contract against another
- [ ] Estimate credit losses on receivables **and** contract assets
- [ ] Recheck current or long-term classification of retainage and debt
- [ ] Test loan covenants with the final numbers. Ask for any waiver before issuing

### 6. Tie out
- [ ] Billed to date, less collections and retainage, agrees to accounts receivable
- [ ] Revenue in the income statement = this year's part of open jobs + this year's part of completed jobs ([worked reconciliation](../../06-Financial-Statement-Audits/D-Income-Statement-Audit/README.md#test-1-tie-the-wip-to-the-income-statement))
- [ ] Backlog rolls forward: opening + new contracts and changes - revenue = closing
- [ ] Retainage payable agrees to the subcontracts

## Worked Example

### The jobs

Retainage on all four jobs is due only at completion or owner acceptance, so all of it is still **conditional**. All four jobs started in 2026.

| Job | Contract price | Cost to date | Cost to complete | Billed to date | Retainage held |
|---|---|---|---|---|---|
| A Office building | $5,350,000 | $4,125,000 | $475,000 | $4,650,000 | $465,000 |
| B Warehouse | $3,200,000 | $1,925,000 | $825,000 | $2,400,000 | $240,000 |
| C School renovation | $2,100,000 | $1,480,000 | $370,000 | $1,890,000 | $94,500 |
| D Retail renovation | $1,800,000 | $1,520,000 | $380,000 | $1,500,000 | $150,000 |

### Revenue and billing position

| Job | % complete | Revenue to date | Gross profit to date | Under/(over) billed |
|---|---|---|---|---|
| A | 89.67% | $4,797,554 | $672,554 | $147,554 |
| B | 70.00% | $2,240,000 | $315,000 | ($160,000) |
| C | 80.00% | $1,680,000 | $200,000 | ($210,000) |
| D | 80.00% | $1,440,000 | ($80,000) | ($60,000) |
| **Total** | | **$10,157,554** | **$1,107,554** | **($282,446)** |

### The loss job

```
Job D: price $1,800,000 - total cost $1,900,000 = loss of $100,000
Already recognized (revenue less cost)              $ 80,000
Provision needed: $100,000 × (1 - 80%)              $ 20,000

Dr. Cost of Revenue - Provision for Loss       20,000
    Cr. Provision for Loss on Contracts             20,000
```

Booking the full $100,000 would count $80,000 twice.

### Contract assets and liabilities

For each job: revenue - billed + conditional retainage.

| Job | Under/(over) billed | Conditional retainage | Net position | Present as |
|---|---|---|---|---|
| A | $147,554 | $465,000 | $612,554 | Contract asset |
| B | ($160,000) | $240,000 | **$80,000** | Contract **asset** |
| C | ($210,000) | $94,500 | ($115,500) | Contract liability |
| D | ($60,000) | $150,000 | **$90,000** | Contract **asset** |
| **Total** | **($282,446)** | **$949,500** | **$667,054** | |

Jobs B and D are overbilled, yet they are contract **assets** once conditional retainage is included. FASB staff explained this treatment in an [April 2025 educational paper](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). It did not change GAAP.

### Before and after

| Balance sheet line | Retainage shown as a receivable | ASC 606 presentation |
|---|---|---|
| Retainage receivable | $949,500 | $0 |
| Contract assets | $147,554 | $782,554 |
| Contract liabilities | ($430,000) | ($115,500) |
| **Net** | **$667,054** | **$667,054** |

Reclassification for the financial statements (the subledger can keep tracking retainage separately):

```
Dr. Contract Assets                           635,000
Dr. Contract Liabilities                      314,500
    Cr. Accounts Receivable - Retainage            949,500
```

**What changes for a lender or surety.** Suppose other current assets are $3,000,000 and other current liabilities are $2,400,000, all four jobs are current, and the $20,000 provision is included. Working capital is $1,247,054 either way. The current ratio moves from **1.44** ($4,097,054 / $2,850,000) to **1.49** ($3,782,554 / $2,535,500), and receivables fall by $949,500. Loan agreements and surety formulas may define these terms their own way, so tell both before the statements go out.

Consider showing the retainage inside each line, for example "contract assets, including conditional retainage of $855,000" (A, B, and D). The remaining $94,500 is in contract liabilities.

## What Is New for December 31, 2026

| Topic | What to do | Source |
|---|---|---|
| Income tax note | Private companies: split taxes paid into federal, state, and foreign, and explain in words what drives the difference from the statutory rate | [ASU 2023-09](https://storage.fasb.org/ASU%202023-09.pdf), [summary](https://www.cbh.com/insights/articles/fasbs-new-income-tax-disclosures-for-private-businesses/) |
| Credit losses | Optional relief for **current** receivables and contract assets: assume today's conditions continue. If you elect that, a company that is not a public business entity may also consider cash collected after year-end. Long-term retainage is not covered | [ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf) |
| Tax method test | Average gross receipts for the three **prior** years of $32 million or less for 2026 ($33 million for 2027) may allow methods other than percentage of completion for tax | [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf); [2027 amounts](https://www.currentfederaltaxdevelopments.com/blog/2026/11/5/2027-inflation-adjusted-tax-provisions-technical-analysis-and-legal-index-for-tax-practitioners) |
| Form 1099-NEC | Threshold is $2,000 for 2026 payments. Due Monday, February 1, 2027 | [IRS Publication 15](https://www.irs.gov/publications/p15), [Publication 1099](https://www.irs.gov/publications/p1099) |
| Overtime on Form W-2 | Report qualified overtime in box 12, code TT, for 2026 | [IRS W-2 instructions](https://www.irs.gov/pub/irs-pdf/iw2w3.pdf) |
| Social Security wage base | $184,500 for wages paid in 2026; $192,300 for wages paid in 2027 | [Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/oct/social-security-wage-base-and-cola-announced-for-2027/) |

If your tax method is percentage of completion, ask your tax preparer whether look-back interest applies to long-term contracts completed in 2026.

---

*Previous: [Joint Ventures](07-joint-ventures.md)*  
*Next: [Bonding and Insurance](../02-industry-specific/01-bonding-insurance.md)*
