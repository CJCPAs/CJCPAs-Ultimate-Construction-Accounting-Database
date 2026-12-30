# Revenue Recognition in Construction

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## ASC 606 Overview for Construction

Accounting Standards Codification (ASC) 606, Revenue from Contracts with Customers, provides the framework for recognizing revenue from construction contracts. It took effect for annual periods beginning after December 15, 2017 (public companies) and December 15, 2018 (private companies), with an optional one-year delay for private companies that had not yet issued statements by June 3, 2020 (ASU 2020-05). All contractors using US GAAP now apply it.

## The Five-Step Model

### Step 1: Identify the Contract

A contract exists when:
1. The parties have approved the contract and are committed to perform
2. Rights of each party are identifiable
3. Payment terms are identifiable
4. The contract has commercial substance
5. Collection is probable

**Construction-Specific Considerations:**
- Verbal agreements may constitute contracts
- Letters of intent may or may not create enforceable rights; analyze each one
- Contract modifications (change orders) require careful analysis
- Master service agreements vs. individual work orders

### Step 2: Identify Performance Obligations

A performance obligation is a promise to transfer a distinct good or service.

**Single Performance Obligation:**
Most construction contracts are treated as a single performance obligation because:
- The contractor provides a significant integration service
- The outputs are highly interdependent
- The customer contracted for a combined output (the completed project)

**Multiple Performance Obligations May Exist When:**
- Design services are separable from construction
- Multiple buildings with independent functionality
- Equipment installation separate from construction

### Step 3: Determine the Transaction Price

The transaction price is the amount of consideration the contractor expects to be entitled to.

**Components of Transaction Price:**
| Component | Treatment |
|-----------|-----------|
| Fixed consideration | Include in transaction price |
| Variable consideration | Estimate, then include only the amount that passes the constraint below |
| Change orders | Include when approved; if unapproved or unpriced, include if enforceable and only the amount that passes the constraint |
| Claims | Include when resolved, or if enforceable and only the amount that passes the constraint |
| Incentive bonuses | Include using most likely amount or expected value |
| Liquidated damages | Reduce transaction price based on probability |

**Constraining Variable Consideration:**
Include variable consideration only to the extent it is probable a significant revenue reversal will not occur (ASC 606-10-32-11). "Highly probable" is the IFRS 15 wording, not US GAAP. The Codification sets no percentage.

Factors indicating constraint:
- Amount highly susceptible to external factors
- Long period before uncertainty resolved
- Limited experience with similar contracts
- Broad range of possible outcomes

### Step 4: Allocate Transaction Price

If multiple performance obligations exist, allocate based on:
1. **Observable standalone selling price (best evidence)**
2. **Adjusted market assessment approach**
3. **Expected cost plus margin approach**
4. **Residual approach (limited circumstances)**

For most construction contracts with a single performance obligation, allocation is not necessary.

### Step 5: Recognize Revenue

Revenue is recognized when (or as) performance obligations are satisfied.

**Over Time Recognition (Most Construction Contracts):**
Revenue recognized over time if ANY criteria met:
1. Customer simultaneously receives and consumes benefits
2. Contractor's performance creates or enhances an asset the customer controls
3. **Contractor's performance does not create an asset with alternative use AND contractor has enforceable right to payment for performance completed to date**

How construction contracts usually qualify:
- **Criterion 2** is the most common: building on the customer's land, where the customer controls the work as it is built
- **Criterion 3** covers custom work built elsewhere, such as fabrication. The contract must entitle the contractor to cost plus a reasonable profit for work done if the customer terminates for convenience. Progress billing alone is not enough

## Measuring Progress

### Input Methods

**Cost-to-Cost (Percentage of Completion):**
Most common method in construction.

```
Percent Complete = Actual Costs to Date / Total Estimated Costs at Completion

Revenue to Date = Percent Complete × Total Contract Price

Current Period Revenue = Revenue to Date - Revenue Previously Recognized
```

**Example Calculation:**
| Item | Amount |
|------|--------|
| Contract Price | $10,000,000 |
| Costs Incurred to Date | $6,000,000 |
| Estimated Costs to Complete | $2,500,000 |
| Total Estimated Costs | $8,500,000 |
| Percent Complete | 70.59% ($6M / $8.5M) |
| Revenue to Date | $7,058,824 |
| Gross Profit to Date | $1,058,824 |

**Labor Hours or Labor Dollars:**
Alternative input method when labor represents significant portion of costs.

### Output Methods

**Units Delivered:**
Appropriate when:
- Contract is for discrete units (e.g., 100 single-family homes)
- Each unit represents approximately equal effort
- Units have standalone value

**Surveys of Work Performed:**
- Physical inspection of work completed
- Engineer's estimates
- Milestone achievement

**Right to Invoice:**
Practical expedient when:
- Right to invoice equals value delivered
- Invoice amount corresponds directly to value provided

## Contract Assets and Liabilities

### Contract Assets (Underbillings)

When costs incurred plus recognized profit exceed billings:

```
Contract Asset = (Costs Incurred + Gross Profit Recognized) - Billings to Date
```

**Journal Entry:**
```
Dr. Contract Asset (Costs in Excess of Billings)    XXX
    Cr. Contract Revenue                                     XXX
```

### Contract Liabilities (Overbillings)

When billings exceed costs incurred plus recognized profit:

```
Contract Liability = Billings to Date - (Costs Incurred + Gross Profit Recognized)
```

**Journal Entry:**
```
Dr. Cash/Accounts Receivable    XXX
    Cr. Contract Liability (Billings in Excess of Costs)    XXX
```

### Presentation Requirements

Per ASC 606:
- Contract assets and liabilities presented net at the contract level
- Offset across contracts not permitted
- Separate line items on balance sheet OR
- Disclosed in notes if combined with other items

## Change Orders and Modifications

### Types of Contract Modifications

1. **Approved Change Orders:** Written, priced, and approved by owner
2. **Pending Change Orders:** Submitted but not yet approved
3. **Claims:** Amounts in excess of contract price seeking recovery

### Accounting Treatment

| Scenario | Treatment |
|----------|-----------|
| Approved change order | Include in contract price immediately |
| Pending - enforceable, and probable that no significant reversal will occur | Include in variable consideration |
| Pending - fails either test | Do not include until it passes |
| Claims | Include only if enforceable, estimable, and the amount passes the constraint |

### Modification Types per ASC 606

**Separate Contract:**
When modification adds distinct goods/services at standalone selling price.

**Cumulative Catch-Up:**
When modification changes scope but not distinct - remeasure progress.

**Prospective Treatment:**
When modification adds distinct goods/services but not at standalone price.

## Loss Contracts

### Identifying Loss Contracts

A contract is a loss contract when total estimated costs exceed the transaction price. For this test, ASC 605-35-25-46A says to leave out the variable-consideration constraint.

**Review Triggers:**
- Significant cost overruns
- Schedule delays
- Design changes
- Material price increases
- Labor shortages

### Accounting for Losses

**Loss Recognition:**
Recognize entire estimated loss immediately when identified (ASC 605-35-25-45).

```
Estimated Loss = Total Estimated Costs - Transaction Price
Provision      = Estimated Loss × (1 - % Complete)
```

The rest of the loss is already in the income statement through revenue and cost.

**Journal Entry for Loss:**
```
Dr. Cost of Revenue - Provision for Loss    XXX
    Cr. Provision for Loss on Contract           XXX
```

**Example:**
| Item | Amount |
|------|--------|
| Contract Price | $5,000,000 |
| Costs to Date | $3,500,000 |
| Estimated Costs to Complete | $2,000,000 |
| Total Estimated Costs | $5,500,000 |
| Estimated Loss | ($500,000) |
| Costs to Date / Total Costs | 63.64% |
| Revenue to Date (63.64% × $5,000,000) | $3,181,818 |
| Loss Already in Revenue and Cost ($3,181,818 - $3,500,000) | ($318,182) |
| Provision Needed ($500,000 × 36.36%) | ($181,818) |
| Total Loss Recognized | ($500,000) |

## Disclosure Requirements

**Private company relief:** nonpublic entities may omit remaining performance obligations (606-10-50-16) and much of the quantitative detail, but must still split revenue by timing of transfer (606-10-50-7) and give opening and closing receivables, contract assets, and contract liabilities (606-10-50-11).

### Qualitative Disclosures
1. Nature, amount, timing of revenue and cash flows
2. Performance obligations - when satisfied, payment terms
3. Significant judgments - variable consideration, constraint
4. Methods used to recognize revenue

### Quantitative Disclosures
1. Disaggregation of revenue by:
   - Type of contract (fixed-price, cost-plus)
   - Geography
   - Market (public, private)
   - Contract duration
   
2. Contract balances:
   - Opening and closing contract assets
   - Opening and closing contract liabilities
   - Revenue recognized from beginning liabilities
   - Changes due to business combinations, impairment

3. Remaining performance obligations:
   - Aggregate amount
   - Expected timing of satisfaction
   - Practical expedient elections

## Practical Expedients

### Financing Component
May ignore a significant financing component if, at contract start, the time between doing the work and being paid is expected to be one year or less.

"Customary in the industry" is not an exception. Separately, retainage held to protect the owner against poor or unfinished work is generally not a financing arrangement at all (606-10-32-17).

### Costs to Obtain Contract
May expense if amortization period ≤ 1 year (does not apply to costs to fulfill a contract)

### Completed Contract Method: Not Available
ASC 606 has no completed contract method and no short-contract exception. Revenue is recognized at a point in time only if a contract meets **none** of the three over-time criteria. Small contractors may still use completed contract for **tax**, or in statements prepared on a tax basis.

### Right to Invoice
May recognize revenue equal to invoice amount when:
- Right to invoice equals value delivered
- Contractor has enforceable right to payment

## Common Implementation Issues

### Issue 1: Estimating Costs to Complete
- Requires significant judgment
- Should be reviewed and updated monthly
- Document basis for estimates
- Consider contingencies

### Issue 2: Uninstalled Materials
- First ask who controls them. Materials still in the contractor's control are inventory: no revenue, no job cost
- If the customer controls them, ASC 606-10-55-21(b) allows zero-margin revenue only when all four conditions are met: not distinct; controlled by the customer well before installation; **significant** in cost; and bought from a third party without significant contractor design or fabrication
- When they are met, remove the cost from costs to date, total estimated costs, and the contract price
- Otherwise, keep them in the normal calculation
- See [worked numbers](../../01-Construction-GAAP-Fundamentals/README.md#the-uninstalled-materials-problem)

### Issue 3: Front-Loaded Profit
- Input methods may recognize profit before work performed
- Consider if pattern reflects transfer of control
- Adjust method if significant distortion

### Issue 4: Series Guidance
- Multiple promised goods/services may be single obligation
- If substantially same AND same pattern of transfer
- Common in repetitive construction (multiple buildings)

---

*Previous: [Construction Accounting Overview](01-overview.md)*  
*Next: [Job Costing](03-job-costing.md)*
