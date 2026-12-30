# WIP Audit Procedures

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Overview

The Work-in-Progress (WIP) schedule is the cornerstone document for construction company audits. This chapter details comprehensive procedures for auditing the WIP schedule.

## WIP Schedule Audit Approach

### Overall Objectives

| Objective | Assertion | Focus |
|-----------|-----------|-------|
| Existence | Contract exists and is active | Contract documentation |
| Completeness | All contracts included | Backlog reconciliation |
| Accuracy | Calculations correct | Mathematical testing |
| Valuation | Estimates reasonable | Management judgment |
| Rights | Company has contract rights | Contract terms |
| Presentation | Properly classified | Over/underbillings |

### Initial Procedures

```
WIP SCHEDULE INITIAL PROCEDURES

1. Obtain and Review
   □ Complete WIP schedule as of year-end
   □ Prior year WIP schedule
   □ Interim WIP schedules
   □ Supporting job cost reports

2. Analytical Review
   □ Compare to prior year
   □ Calculate key metrics
   □ Identify unusual items
   □ Note significant changes

3. Mathematical Testing
   □ Foot all columns
   □ Crossfoot all rows
   □ Verify formula accuracy
   □ Trace to general ledger
```

## Detailed WIP Testing

### Contract-Level Testing

```
WIP CONTRACT TESTING WORKPAPER

Contract: 2026-001 ABC Office Building

A. CONTRACT PRICE VERIFICATION
                                    Per WIP       Verified
Original Contract                   $5,200,000    $5,200,000 [1]
Change Order #1                        $85,000       $85,000 [2]
Change Order #2                        $65,000       $65,000 [2]
Total Contract Price                $5,350,000    $5,350,000

[1] Agreed to signed contract
[2] Agreed to approved change orders

B. COST VERIFICATION
                                    Per WIP       Verified
Costs to Date                       $4,125,000    $4,125,000 [3]
Estimated Cost to Complete            $475,000      $475,000 [4]
Total Estimated Cost                $4,600,000    $4,600,000

[3] Agreed to job cost ledger, tested sample costs
[4] Discussed with PM, reviewed estimate detail

C. PERCENT COMPLETE CALCULATION
Cost to Date / Total Est Cost:
$4,125,000 / $4,600,000 = 89.67% ✓

D. REVENUE CALCULATION
% Complete × Contract Price:
($4,125,000 / $4,600,000) × $5,350,000 = $4,797,554 ✓
(unrounded percentage)

E. OVER/UNDERBILLING CALCULATION
Earned Revenue:                     $4,797,554
Less: Billings to Date:            ($4,650,000) [5]
Underbilling (Contract Asset):       $147,554 ✓

[5] Agreed to billing records, tested sample billings

F. GROSS PROFIT CALCULATION
Earned Revenue:                     $4,797,554
Less: Costs to Date:               ($4,125,000)
Gross Profit to Date:                $672,554

Gross Profit %:
$672,554 / $4,797,554 = 14.0%

G. TESTING CONCLUSION
All elements verified without exception.
Contract properly stated on WIP schedule.
```

### Summary of Contracts Tested

```
WIP TESTING SUMMARY

                                        Contracts    Revenue      Coverage
────────────────────────────────────────────────────────────────────────────
Total on WIP Schedule:                       5      $18,267,554     100.0%
Contracts Tested in Detail:                  5      $18,267,554     100.0%
Remaining (analytical only):                 0               $0       0.0%

Detailed Testing Results:
Contract     Contract $   Est Cost    Earned Rev   GP%     Result
─────────────────────────────────────────────────────────────────────
2026-001     $5,350,000   $4,600,000  $4,797,554  14.0%   No exception
2026-002     $3,200,000   $2,750,000  $2,240,000  14.1%   No exception
2026-003     $8,500,000   $7,400,000  $5,950,000  12.9%   No exception
2026-004     $2,100,000   $1,850,000  $1,680,000  11.9%   No exception
2026-005    $12,000,000  $10,200,000  $3,600,000  15.0%   No exception

EXCEPTIONS: None
```

## Over/Underbilling Analysis

### Classification and Presentation

```
OVER/UNDERBILLING CLASSIFICATION

Per WIP Schedule:
                              Amount       Contracts
─────────────────────────────────────────────────────
Underbillings (Assets):      $747,554          3
Overbillings (Liabilities):  $370,000          2
Net Underbillings:           $377,554

Proper Classification Test:
- Each contract evaluated individually
- Assets and liabilities not netted across contracts
- Significant contracts presented separately (if required)

Balance Sheet Presentation:
Current Assets:
  Costs in Excess of Billings:      $747,554

Current Liabilities:
  Billings in Excess of Costs:      $370,000

Conclusion: Over/underbillings properly classified
```

**Retainage affects this presentation.** ASC 606 presents each contract as one net contract asset or contract liability. Retainage that is still conditional on completion or acceptance is part of that net amount even though it has been billed; only retainage waiting on the passage of time alone is a receivable. See the April 2025 [FASB staff educational paper on retainage](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf).

### Underbilling Collectibility

```
UNDERBILLING COLLECTIBILITY ASSESSMENT

Significant Underbillings Review:

Contract     Underbilling   Customer          Assessment
────────────────────────────────────────────────────────────────────────
2026-003     $200,000       State DOT         Government - collectible
2026-005     $400,000       Med Group LLC     Private - strong history
2026-001     $147,554       ABC Development   Private - current payer

Overall Assessment:
- No impairment indicators identified
- All customers have strong payment history
- No disputes or collection issues outstanding
- Underbillings expected to be realized through final billing

Conclusion: Underbillings are collectible
```

Collectibility is only half the question. An underbilling can also be a sign that costs are overrunning, that unapproved change orders are in the contract price, or that the estimate to complete is too low. Ask why each large underbilling has not been billed, and look at billings after year-end. Contract assets are also within the scope of the credit loss standard (ASC 326-20).

### Overbilling Analysis

```
OVERBILLING ANALYSIS

Significant Overbillings:

Contract     Overbilling    Reason              Concern?
────────────────────────────────────────────────────────────────────────
2026-002     $160,000       Front-loaded SOV    Review GP at completion
2026-004     $210,000       Mobilization heavy  Review final profit

Assessment:
- Overbillings represent deferred revenue
- Review gross profit recognized vs. overall estimate
- Evaluate for potential profit "borrowing"

Calculation of Overbilled Profit:
Contract 2026-002:
  Earned Revenue:        $2,240,000
  Billings:             $2,400,000
  Overbilling:           $160,000
  
  Earned GP:             $315,000 (14.1%)
  Billings imply:        GP on billings would be higher
  
  Remaining GP:          $450,000 - $315,000 = $135,000
  Remaining Billings:    $3,200,000 - $2,400,000 = $800,000
  Remaining GP%:         16.9%
  
  Conclusion: Final profit expected to be consistent

Conclusion: Overbillings do not indicate profit manipulation
```

## Backlog Reconciliation

### Backlog Analysis

```
BACKLOG RECONCILIATION

Backlog = Contract Price - Earned Revenue

Beginning Backlog (12/31/25):                    $12,500,000

Add: New Contracts Awarded:
  Q1 2026                          $8,500,000
  Q2 2026                          $5,200,000
  Q3 2026                          $4,800,000
  Q4 2026                          $7,350,000
  Total New Contracts:                          $25,850,000
                                               ─────────────
                                                $38,350,000

Less: Revenue Earned in 2026:
  Per Income Statement:                        ($25,467,554)
                                               ─────────────
Calculated Ending Backlog:                      $12,882,446

Per WIP Schedule:
  Total Contract Price:          $31,150,000
  Less: Earned Revenue:         ($18,267,554)
  Backlog per WIP:               $12,882,446

Unreconciled Difference:                  $0 ✓

Note: completed contracts have no remaining backlog, so they are
not a reconciling item. A difference here usually means a contract
is missing from the WIP schedule, or an unrecorded change order
or cancellation.

Conclusion: Backlog properly reconciled
```

### Backlog Quality Assessment

```
BACKLOG QUALITY REVIEW

Backlog by Contract Status:
                              Amount       %
───────────────────────────────────────────────
Active - Work in Progress     $8,500,000   66%
Active - Phases Not Begun     $3,000,000   23%
On Hold                       $1,000,000    8%
Disputed                        $382,446    3%
───────────────────────────────────────────────
Total Backlog                $12,882,446  100%

Concerns Identified:
- On hold contract ($1,000,000): Owner financing issues
  Status: Monitor for cancellation
  
- Disputed contract ($382,446): Scope disagreement
  Status: Legal review in progress

Conclusion: Backlog quality acceptable with noted risks
```

## WIP Trend Analysis

### Multi-Period Analysis

```
WIP TREND ANALYSIS

Key Metrics (Quarterly):
                    Q1 2026   Q2 2026   Q3 2026   Q4 2026   Trend
────────────────────────────────────────────────────────────────────
Active Contracts        6         7         7         5       ↓
Total Revenue      $5.8M     $6.2M     $6.5M     $7.0M      ↑
Avg GP%            12.8%     13.2%     13.5%     13.7%      ↑
Net Underbillings  $250K     $320K     $290K     $378K      ↑
Backlog            $15.2M    $14.2M    $12.5M    $12.9M     ↓

Analysis:
- Revenue increasing steadily - favorable
- GP% improving - favorable
- Underbillings increasing - monitor cash flow
- Backlog down from its Q1 peak; Q4 awards ($7.35M) only slightly
  exceeded Q4 revenue ($7.0M)

Items Requiring Follow-up:
- Review backlog pipeline for new awards
- Assess impact of increased underbillings
```

### Gross Profit Fade Analysis

```
GROSS PROFIT FADE ANALYSIS

Compare original estimates to current estimates:

Contract     Orig GP%   Curr GP%   Fade        Status
─────────────────────────────────────────────────────────────
2026-001     13.5%      14.0%      0.5% Fav    Good
2026-002     15.0%      14.1%     (0.9%) Unf   Monitor
2026-003     14.0%      12.9%     (1.1%) Unf   Monitor
2026-004     13.0%      11.9%     (1.1%) Unf   Review
2026-005     16.0%      15.0%     (1.0%) Unf   Monitor

Jobs with Significant Fade (>1%):
2026-003: Weather delays increased costs
2026-004: Material price increases

Management Response:
- Delays are completed, no further impact expected
- Material contracts now locked in
- Estimates reflect current conditions

Conclusion: Do not rely on management's explanation alone. Four of
five contracts faded, which suggests original estimates run
optimistic. Corroborate the explanations, consider whether current
estimates carry the same bias (AU-C 540), and test subsequent costs
```

## WIP Adjustments

### Proposed Adjustments

```
WIP SCHEDULE ADJUSTMENTS

Adjustments Identified: None

Potential Passed Adjustments:
Item                              Amount      Decision
────────────────────────────────────────────────────────────
Rounding differences              $2,500      Pass - immaterial
Timing difference on CO           $8,000      Pass - subsequent approval
────────────────────────────────────────────────────────────
Total Passed Adjustments          $10,500

Impact Assessment:
- Total passed adjustments immaterial
- No impact on financial statement opinion
- Document in summary of adjustments

Conclusion: No adjustments required
```

## Management Representations

### WIP-Specific Representations

```
MANAGEMENT REPRESENTATION LETTER ITEMS

Regarding construction contracts and WIP schedule:

a) All construction contracts have been included in the 
   work-in-progress schedule.

b) The estimated costs to complete contracts are based on 
   the most recent information available and represent 
   management's best estimates.

c) The percentage of completion calculations are based on 
   costs incurred to total estimated costs and accurately 
   reflect the progress on each contract.

d) All known loss contracts have been identified and 
   appropriate losses have been recognized.

e) All pending change orders and claims have been disclosed 
   and evaluated for proper recognition.

f) There are no side agreements or oral modifications to 
   contracts that have not been disclosed.

g) Revenue recognition policies are consistently applied 
   and in accordance with ASC 606.

h) Contract assets have been evaluated for expected credit losses
   under ASC 326, and any allowance required has been recorded.
```

## WIP Audit Conclusion

```
WIP SCHEDULE AUDIT CONCLUSION

Summary of Procedures Performed:
✓ Obtained and reviewed complete WIP schedule
✓ Performed analytical procedures
✓ Tested mathematical accuracy
✓ Tested sample of contracts in detail (100% coverage)
✓ Verified contract prices to source documents
✓ Tested costs to date to job cost records
✓ Evaluated estimates to complete with PMs
✓ Recalculated percentage of completion
✓ Verified over/underbilling calculations
✓ Assessed collectibility of underbillings
✓ Reconciled backlog
✓ Performed trend and fade analysis
✓ Obtained management representations

Exceptions: None

Conclusion:
The work-in-progress schedule and related revenue recognition 
are fairly stated in all material respects in accordance with 
ASC 606. Contract assets and liabilities are properly 
classified and presented on the balance sheet.
```

---

*Previous: [Cost Testing](05-cost-testing.md)*  
*Next: [Management Representations](07-management-representations.md)*
