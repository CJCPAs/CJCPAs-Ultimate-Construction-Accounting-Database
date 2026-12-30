# C. Balance Sheet Audit Procedures

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Audit Procedures by Balance Sheet Account

---

## Table of Contents

1. [Cash and Cash Equivalents](#1-cash-and-cash-equivalents)
2. [Contract Receivables](#2-contract-receivables)
3. [Retention Receivable](#3-retention-receivable)
4. [Costs in Excess of Billings (Underbillings)](#4-costs-in-excess-of-billings-underbillings)
5. [Inventory](#5-inventory)
6. [Prepaid Expenses](#6-prepaid-expenses)
7. [Property and Equipment](#7-property-and-equipment)
8. [Accounts Payable - Trade](#8-accounts-payable---trade)
9. [Accounts Payable - Retention](#9-accounts-payable---retention)
10. [Billings in Excess of Costs (Overbillings)](#10-billings-in-excess-of-costs-overbillings)
11. [Accrued Expenses](#11-accrued-expenses)
12. [Debt](#12-debt)
13. [Equity](#13-equity)

---

## 1. Cash and Cash Equivalents

### Audit Objectives
- **Existence:** Cash exists at balance sheet date
- **Completeness:** All cash is recorded
- **Rights:** Company has rights to the cash
- **Valuation:** Cash is properly valued

### Risk Assessment
**Inherent Risk:** LOW (easily verified)
**Control Risk:** Varies by client

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Bank Confirmations** | Existence, Completeness | Send standard bank confirmation to all banks |
| **Bank Reconciliations** | Existence, Completeness | Obtain and test year-end reconciliations |
| **Outstanding Checks** | Existence, Cutoff | Test items > X days outstanding |
| **Deposits in Transit** | Existence | Trace to subsequent bank statement |
| **Cutoff Testing** | Cutoff | Test last receipts and disbursements |
| **Restricted Cash** | Rights, Classification | Inquire about restrictions |

### Bank Confirmation - Key Items to Confirm
- Account balances
- Outstanding loans
- Lines of credit (available and used)
- Compensating balance requirements

**Coming change:** SAS 150 (periods ending on or after December 15, 2028, early use allowed) will require external confirmation of cash held by third parties unless specified conditions are met.

### Sample Workpaper - Bank Reconciliation

```
ABC CONSTRUCTION, INC.
Bank Reconciliation Testing - Operating Account
December 31, 2026
────────────────────────────────────────────────────────────────────────

Balance per Bank Statement (confirmed)                    $   485,236
Add: Deposits in Transit
  12/31/26 deposit (traced to 1/4/27 bank stmt)              45,000
                                                          ───────────
                                                             530,236
Less: Outstanding Checks
  Check #5432 - dated 12/28/26 (cleared 1/5/27)             (12,500)
  Check #5435 - dated 12/30/26 (cleared 1/6/27)              (8,750)
  Check #5438 - dated 12/31/26 (cleared 1/8/27)             (15,236)
                                                          ───────────
Balance per Books (agreed to GL)                         $   493,750

✓ Confirmed balance agrees to bank statement
✓ Deposits in transit cleared within 2 business days
✓ All outstanding checks cleared within reasonable time
✓ No unusual reconciling items noted
```

---

## 2. Contract Receivables

### Audit Objectives
- **Existence:** Receivables exist and are owed to company
- **Completeness:** All receivables recorded
- **Valuation:** Net realizable value (allowance adequate)
- **Cutoff:** Recorded in correct period

### Risk Assessment
**Inherent Risk:** MEDIUM
**Control Risk:** Varies - depends on billing controls

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Confirmations** | Existence, Accuracy | Positive confirmations to customers |
| **Alternative Procedures** | Existence | If no reply - subsequent receipts, contracts |
| **Aging Analysis** | Valuation | Review aging, test accuracy |
| **Allowance Evaluation** | Valuation | Evaluate adequacy of allowance |
| **Cutoff Testing** | Cutoff | Test billings around year-end |
| **Subsequent Receipts** | Existence, Valuation | Review post-YE collections |

### Confirmation Approach

**Sample Selection:**
- All balances over $X (materiality-based)
- Random sample of others
- Focus on old balances, unusual items

**Confirmation Types:**
- **Positive:** Customer must respond (preferred)
- **Negative:** Respond only if disagree (weak)

### Alternative Procedures (If No Reply)

1. Review subsequent cash receipts
2. Examine contract and billing documentation
3. Review shipping/delivery documentation
4. Verify to WIP schedule

### Allowance Evaluation

```
ABC CONSTRUCTION, INC.
Allowance for Credit Losses Analysis    
December 31, 2026
────────────────────────────────────────────────────────────────────────

AGING ANALYSIS:
                        Balance      Reserve %     Reserve
Current (0-30 days)   $ 625,000        0.5%     $   3,125
31-60 days              150,000        2.0%         3,000
61-90 days               40,000        5.0%         2,000
Over 90 days             35,000       25.0%         8,750
                      ─────────                  ─────────
Total                 $ 850,000                  $ 16,875

Per books                                        $ 15,000
Proposed adjustment                              $  1,875 (post to summary of
                                                            uncorrected misstatements)

Conclusion: Allowance is reasonably stated.
```

Under CECL (ASC 326), also test: how the loss rates reflect current conditions and forecasts, whether **contract assets** are included, and, if the client elected the ASU 2025-05 expedient, that it applied the election properly and disclosed it. The percentages above are illustrative.

---

## 3. Retention Receivable

### Audit Objectives
- **Existence:** Retention amounts are owed
- **Valuation:** Collectible
- **Classification:** Current vs. non-current
- **Rights:** Company entitled to retention

### Risk Assessment
**Inherent Risk:** MEDIUM (collectibility varies)

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Contract Review** | Existence, Rights, Presentation | Review retention terms. Amounts that still depend on completion or acceptance belong in the net contract asset or liability; only amounts awaiting the passage of time are receivables |
| **Reconciliation** | Accuracy | Tie to WIP and AR subsidiary |
| **Confirmation** | Existence | Include in AR confirmations |
| **Collectibility** | Valuation | Evaluate by customer/contract |
| **Classification** | Classification | Based on expected collection |
| **Subsequent Collections** | Existence, Valuation | Track post-YE collections |

### Sample Workpaper

```
ABC CONSTRUCTION, INC.
Retention Receivable Summary
December 31, 2026
────────────────────────────────────────────────────────────────────────

Customer          Job      Retention    Expected        Classification
                          Balance      Collection
────────────────────────────────────────────────────────────────────────
Jones Development  2401   $  42,500    Feb 2027        Current
City of Riverside  2402      68,000    Mar 2027        Current
ABC Industries     2403      25,500    Apr 2027        Current
State DOT          2404      85,000    Jun 2027        Current
Metro Authority    2405      45,000    Mar 2028        Long-term
                          ─────────
Total                     $ 266,000

Current portion                       $ 221,000
Non-current portion                   $  45,000

✓ Retention terms verified to contracts
✓ Collection expectations reviewed with management
✓ No known disputes or back-charges
```

---

## 4. Costs in Excess of Billings (Underbillings)

### Audit Objectives
- **Valuation:** Properly calculated per WIP
- **Existence:** Revenue has been earned
- **Accuracy:** Calculations are correct
- **Cutoff:** Proper period recognition

### Risk Assessment
**Inherent Risk:** HIGH (estimate-driven)

**See [Section 07 - WIP Audit Comprehensive](../../07-WIP-Audit-Comprehensive/) for detailed procedures**

### Key Procedures Summary

| Procedure | Description |
|-----------|-------------|
| **WIP Schedule Tie-out** | Agree underbillings to WIP |
| **Job Cost Testing** | Test costs to supporting documents |
| **ETC Review** | Evaluate estimates to complete |
| **Contract Review** | Verify contract amounts, COs |
| **Recalculation** | Independently recalculate % complete and revenue |
| **Billing Review** | Verify billings per billing system |

### Key Audit Questions
1. Why hasn't this revenue been billed?
2. Is the customer aware of the unbilled amount?
3. Are there disputes affecting billing?
4. Are ETCs realistic?

---

## 5. Inventory

### Audit Objectives
- **Existence:** Inventory physically exists
- **Valuation:** Properly valued at lower of cost or NRV
- **Completeness:** All inventory recorded
- **Rights:** Company owns the inventory

### Risk Assessment
**Inherent Risk:** LOW-MEDIUM (most contractors have minimal inventory)

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Physical Observation** | Existence | Attend inventory count |
| **Test Counts** | Existence, Accuracy | Perform independent counts |
| **Cutoff Testing** | Cutoff | Test receipts/shipments around YE |
| **Valuation Testing** | Valuation | Test costs to invoices |
| **Slow-Moving Review** | Valuation | Identify obsolete items |
| **Allocation Review** | Completeness | Verify not charged to jobs |

### Construction-Specific Issue: Uninstalled Materials

**Key Question:** Are significant materials purchased but not installed?

**If Yes:**
- Establish whether the customer controls them. If not, they are inventory with no revenue
- If the customer does, test all four conditions of ASC 606-10-55-21(b) before accepting zero-margin revenue, and check that the cost was removed from costs to date, total estimated costs, and contract price

---

## 6. Prepaid Expenses

### Audit Objectives
- **Existence:** Prepaid items exist
- **Valuation:** Properly measured
- **Classification:** Proper current vs. non-current

### Risk Assessment
**Inherent Risk:** LOW

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Vouching** | Existence, Valuation | Vouch to invoices |
| **Recalculation** | Accuracy | Recalculate amortization |
| **Policy Review** | Accuracy | Verify policy coverage periods |
| **Classification** | Classification | Current vs. non-current |

### Sample Workpaper

```
ABC CONSTRUCTION, INC.
Prepaid Expenses Testing
December 31, 2026
────────────────────────────────────────────────────────────────────────

Description       Total Paid   Coverage Period    Prepaid 12/31   Tested
────────────────────────────────────────────────────────────────────────
GL Insurance      $ 84,000     4/1/26-3/31/27    $ 21,000        ✓
Workers' Comp       120,000    7/1/26-6/30/27      60,000        ✓
Auto Insurance       36,000    9/1/26-8/31/27      24,000        ✓
Software License     18,000    1/1/26-12/31/26          0        ✓
Rent (Jan 2027)      8,500     1/1/27-1/31/27       8,500        ✓
                                                ─────────
Total per Testing                               $ 113,500
Per GL                                          $ 114,200
Difference                                      $    (700) - Immaterial

✓ All items vouched to invoices and recalculated
```

---

## 7. Property and Equipment

### Audit Objectives
- **Existence:** Assets physically exist
- **Completeness:** All assets recorded
- **Valuation:** Properly valued (depreciation)
- **Rights:** Company owns assets

### Risk Assessment
**Inherent Risk:** LOW

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Roll-Forward** | Completeness, Accuracy | Test additions, disposals |
| **Additions Testing** | Existence, Valuation | Vouch significant additions |
| **Physical Inspection** | Existence | Inspect major equipment |
| **Depreciation Recalc** | Valuation | Recalculate depreciation |
| **Disposal Testing** | Accuracy | Test gain/loss calculations |
| **Title Review** | Rights | Review titles, loan documents |

### Sample Roll-Forward

```
ABC CONSTRUCTION, INC.
Fixed Asset Roll-Forward
December 31, 2026
────────────────────────────────────────────────────────────────────────

                    Beginning     Additions    Disposals    Ending
                    Balance         (1)          (2)        Balance
Equipment          $1,200,000    $ 350,000   $(150,000)   $1,400,000
Vehicles              300,000       85,000     (35,000)      350,000
Office                 50,000       25,000           -        75,000
                   ──────────    ─────────   ─────────    ──────────
Total              $1,550,000    $ 460,000   $(185,000)   $1,825,000

(1) Additions tested: Selected items > $25,000, vouched to invoices
(2) Disposals tested: Verified sale proceeds, recalculated gain/loss
```

---

## 8. Accounts Payable - Trade

### Audit Objectives
- **Completeness:** All payables recorded (KEY)
- **Existence:** Payables are valid obligations
- **Accuracy:** Amounts are correct
- **Cutoff:** Recorded in correct period

### Risk Assessment
**Inherent Risk:** MEDIUM (completeness risk)

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Search for Unrecorded** | Completeness | Review post-YE disbursements |
| **Vendor Statements** | Completeness | Reconcile to statements |
| **Confirmations** | Completeness, Accuracy | Confirm with major vendors |
| **Cutoff Testing** | Cutoff | Test receiving around YE |
| **Reconciliation** | Accuracy | Agree to subsidiary |

### Search for Unrecorded Liabilities

**CRITICAL PROCEDURE for Construction:**

```
ABC CONSTRUCTION, INC.
Search for Unrecorded Liabilities
December 31, 2026
────────────────────────────────────────────────────────────────────────

Source: Cash disbursements January 1 - February 15, 2027

Selected all disbursements > $10,000

Check    Date     Vendor              Amount      Service Date   Recorded?
─────    ────     ──────              ──────      ────────────   ─────────
5502     1/8/27   ABC Supply Co.    $ 45,000     Dec 2026       Yes ✓
5515     1/12/27  XYZ Electrical      85,000     Dec 2026       Yes ✓
5528     1/18/27  Smith Concrete      62,000     Dec 2026       No - AJE #1
5534     1/22/27  Jones Trucking      28,000     Dec 2026       Yes ✓
5541     1/25/27  Wilson Plumbing     55,000     Jan 2027       N/A
5548     2/2/27   Davis Steel         38,000     Dec 2026       No - AJE #2

Proposed Adjustment:
AJE #1: Dr. Cost of Revenue - Concrete    62,000
            Cr. Accounts Payable                   62,000

AJE #2: Dr. Cost of Revenue - Steel       38,000
            Cr. Accounts Payable                   38,000

Total unrecorded liabilities identified: $100,000
```

These are job costs, so do not stop at the payable. Add them to costs to date, recompute percent complete and revenue for each job, and ask whether the ETC already included them. Errors like these also mean the search should be extended.

---

## 9. Accounts Payable - Retention

### Audit Objectives
- **Completeness:** All retention recorded
- **Accuracy:** Amounts are correct
- **Classification:** Current vs. non-current

### Risk Assessment
**Inherent Risk:** LOW-MEDIUM

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Reconciliation** | Completeness | Tie to subcontract records |
| **Contract Review** | Accuracy | Verify retention terms |
| **Subsequent Payments** | Existence | Track post-YE payments |

---

## 10. Billings in Excess of Costs (Overbillings)

### Audit Objectives
- **Completeness:** All overbillings recorded
- **Valuation:** Properly calculated
- **Accuracy:** Calculations correct

### Risk Assessment
**Inherent Risk:** HIGH (tied to WIP)

**See [Section 07 - WIP Audit Comprehensive](../../07-WIP-Audit-Comprehensive/) for detailed procedures**

### Key Audit Questions
1. Is the billing schedule appropriate?
2. Will the company complete the remaining work?
3. Are there any repayment risks?

---

## 11. Accrued Expenses

### Audit Objectives
- **Completeness:** All accruals recorded
- **Accuracy:** Properly estimated
- **Cutoff:** Proper period

### Risk Assessment
**Inherent Risk:** MEDIUM (completeness)

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Analytical Review** | Completeness | Compare to prior year |
| **Recalculation** | Accuracy | Recalculate payroll accrual |
| **Subsequent Review** | Completeness | Review subsequent invoices |
| **Documentation** | Accuracy | Test supporting calculations |

### Key Accruals to Test

| Accrual | Testing Approach |
|---------|-----------------|
| Payroll | Recalculate based on pay dates |
| Vacation | Test accumulation policy |
| Insurance | Review subsequent invoices |
| Professional fees | Inquiry, subsequent billings |
| Workers' comp | Review audit adjustment |

---

## 12. Debt

### Audit Objectives
- **Completeness:** All debt recorded
- **Accuracy:** Balances correct
- **Classification:** Current vs. non-current
- **Compliance:** Covenant compliance

### Risk Assessment
**Inherent Risk:** LOW (easily confirmed)

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Confirmations** | Completeness, Accuracy | Confirm with lenders |
| **Agreement Review** | Accuracy, Classification | Review loan documents |
| **Recalculation** | Accuracy, Classification | Recalculate CPLTD |
| **Covenant Testing** | Compliance | Test covenant calculations |
| **Interest Recalc** | Accuracy | Recalculate interest expense |

### Covenant Compliance Testing

```
ABC CONSTRUCTION, INC.
Debt Covenant Compliance Testing
December 31, 2026
────────────────────────────────────────────────────────────────────────

EXAMPLE BANK CREDIT FACILITY - COVENANT TESTING

Covenant 1: Current Ratio
  Requirement: Current Assets / Current Liabilities ≥ 1.25

  Current Assets (per FS)           $ 1,985,000
  Current Liabilities (per FS)      $ 1,450,000
  Ratio                                    1.37
  In Compliance?                          YES ✓

Covenant 2: Debt-to-Equity
  Requirement: Total Debt / Equity ≤ 2.5

  Total Debt (per FS)               $   900,000
  Total Equity (per FS)             $ 1,300,000
  Ratio                                    0.69
  In Compliance?                          YES ✓

Covenant 3: Minimum Tangible Net Worth
  Requirement: TNW ≥ $1,000,000

  Total Equity                      $ 1,300,000
  Less: Intangibles                          -
  Tangible Net Worth                $ 1,300,000
  In Compliance?                          YES ✓
```

---

## 13. Equity

### Audit Objectives
- **Accuracy:** Roll-forward is accurate
- **Classification:** Proper components
- **Disclosure:** Related party transactions

### Risk Assessment
**Inherent Risk:** LOW

### Audit Procedures

| Procedure | Assertion | Description |
|-----------|-----------|-------------|
| **Roll-Forward** | Accuracy | Test additions, distributions |
| **Minutes Review** | Completeness | Review board minutes |
| **Stock Records** | Accuracy | Review shareholder records |
| **Distribution Testing** | Accuracy | Test dividends/distributions |
| **Related Party** | Disclosure | Identify related parties |

### Sample Equity Roll-Forward

```
ABC CONSTRUCTION, INC.
Stockholders' Equity Roll-Forward
December 31, 2026
────────────────────────────────────────────────────────────────────────

                        Common    APIC      Retained      Total
                        Stock               Earnings      Equity
Beginning Balance       $10,000   $90,000   $1,050,000   $1,150,000
  Net income                 -         -       250,000      250,000
  Distributions              -         -      (100,000)    (100,000)
                        ───────   ───────   ──────────   ──────────
Ending Balance          $10,000   $90,000   $1,200,000   $1,300,000

✓ Net income agrees to income statement
✓ Distributions verified to bank statements and minutes
✓ No stock activity during year per minutes review
```

---

## Summary: Key Balance Sheet Audit Focus Areas

| Account | Priority | Key Procedure |
|---------|----------|--------------|
| Underbillings | HIGH | WIP testing |
| Overbillings | HIGH | WIP testing |
| Receivables | MEDIUM | Confirmations |
| Payables | MEDIUM | Search for unrecorded |
| Cash | LOW | Confirmations |
| Fixed Assets | LOW | Roll-forward |
| Debt | LOW | Confirmations |

---

## Next: [D. Income Statement Audit](../D-Income-Statement-Audit/README.md)
