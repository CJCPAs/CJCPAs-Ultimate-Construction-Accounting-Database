# Bonding and Insurance in Construction

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Overview

Surety bonds and insurance are critical requirements for construction companies. Understanding these requirements is essential for contractors, and auditors must verify proper accounting and disclosure.

## Surety Bonds

### What is a Surety Bond?

A surety bond is a three-party agreement:
1. **Principal:** The contractor obligated to perform
2. **Obligee:** The owner who receives protection
3. **Surety:** The bonding company guaranteeing performance

Unlike insurance, the surety expects no loss. If a claim occurs, the surety has recourse against the contractor.

### Types of Construction Bonds

#### Bid Bond

| Feature | Description |
|---------|-------------|
| Purpose | Guarantees contractor will enter contract if selected |
| Amount | Typically 5-10% of bid amount |
| When Required | Submitted with bid |
| Claim Trigger | Contractor withdraws bid or refuses to contract |

#### Performance Bond

| Feature | Description |
|---------|-------------|
| Purpose | Guarantees contractor will complete project per contract |
| Amount | Typically 100% of contract amount |
| When Required | At contract execution |
| Claim Trigger | Contractor fails to perform or abandons project |
| Coverage | Completion costs, additional owner costs |

#### Payment Bond

| Feature | Description |
|---------|-------------|
| Purpose | Guarantees contractor will pay subs, suppliers, workers |
| Amount | Typically 100% of contract amount |
| When Required | At contract execution |
| Claim Trigger | Unpaid subcontractors or suppliers |
| Coverage | Labor, materials, equipment suppliers |

#### Maintenance/Warranty Bond

| Feature | Description |
|---------|-------------|
| Purpose | Guarantees correction of defects during warranty period |
| Amount | Typically 10-25% of contract amount |
| When Required | At substantial completion |
| Duration | Usually 1-2 years |

### Miller Act Requirements

Federal construction contracts over $150,000 generally require (the statute says $100,000; the [FAR threshold](https://www.acquisition.gov/far/28.102-1) is $150,000):
- Performance bond: 100% of original contract price, unless the contracting officer determines a lesser amount is adequate
- Payment bond: 100% of original contract price, unless the contracting officer finds in writing that amount impractical; never less than the performance bond ([FAR 28.102-2](https://www.acquisition.gov/far/28.102-2))
- Contracts over $35,000 up to $150,000: alternative payment protection

### Little Miller Acts

State equivalents requiring bonds on public projects. Requirements vary by state.

## Bonding Capacity

### Factors Determining Capacity

| Factor | Weight | Optimal Range |
|--------|--------|---------------|
| Working Capital | High | Current ratio > 1.5 |
| Net Worth | High | Adequate for project size |
| Backlog | Medium | Manageable relative to capacity |
| Banking Relationships | Medium | Strong line of credit |
| Experience | High | Proven track record |
| Equipment | Medium | Adequate for project type |
| Key Personnel | High | Qualified management |
| Accounting System | Medium | Reliable job costing |

### Working Capital Analysis

```
Working Capital = Current Assets - Current Liabilities

Key Ratios:
- Current Ratio = Current Assets / Current Liabilities
- Quick Ratio = (Cash + Receivables) / Current Liabilities

Bonding Rules of Thumb (vary by surety; not a standard):
- Single job limit: about 10× adjusted working capital (range 10-15×)
- Aggregate limit: 10-20× adjusted working capital
- Also tested against net worth (about 10×); the LESSER result governs
```

Sureties start from **adjusted** working capital, not the balance sheet number. They commonly discount or exclude old receivables, related-party notes, inventory, prepaid expenses, and underbillings that are not supported by approved change orders and a sound estimate to complete. See, for example, [UHY's guide to bonding capacity](https://uhy-us.com/insights/news/2026/august/a-contractor-s-guide-to-increasing-bonding-capacity).

### Sample Bonding Capacity Calculation

```
BONDING CAPACITY ANALYSIS

Current Assets:
  Cash                           $   850,000
  Accounts Receivable             2,400,000
  Contract Assets (Underbillings)   650,000
  Inventory                         175,000
  Total Current Assets           $4,075,000

Current Liabilities:
  Accounts Payable               $1,200,000
  Contract Liabilities              280,000
  Accrued Expenses                  425,000
  Current Portion - LTD             150,000
  Total Current Liabilities      $2,055,000

Working Capital                  $2,020,000
Current Ratio                    1.98

Surety Adjustments (illustrative):
  Inventory excluded (100%)        (175,000)
  Underbillings discounted (50%)   (325,000)
Adjusted Working Capital         $1,520,000

Estimated Single Job Capacity: $1,520,000 × 10 = $15,200,000
Estimated Aggregate Capacity:  $1,520,000 × 15 = $22,800,000

(Using unadjusted working capital would overstate both limits by
about a third.)
```

## Bond Accounting

### Bond Premium

**Initial Payment:**
```
Bond Premium for $5,000,000 contract at 1.5%: $75,000

Dr. Prepaid Bond Premium              $75,000
    Cr. Cash                                   $75,000
```

**Amortization (over contract period):**
```
12-month contract, monthly amortization: $6,250
(Or amortize in line with progress on the contract. Do not let an
up-front premium inflate percent complete in the first month.)

Dr. Contract Costs - Bond Expense      $6,250
    Cr. Prepaid Bond Premium                   $6,250
```

### Contractor's Liability for Bond Claims

**If surety pays claim and seeks indemnification:**
```
Surety pays subcontractor $100,000

Dr. Bond Claim Expense / Accounts Payable  $100,000
    Cr. Due to Surety                              $100,000
```

## Insurance Requirements

### Types of Construction Insurance

#### Commercial General Liability (CGL)

| Coverage | Description |
|----------|-------------|
| Premises/Operations | Injuries on jobsite |
| Products/Completed Operations | Liability after project completion |
| Personal/Advertising Injury | Libel, slander |
| Medical Payments | Minor medical costs |
| Limits | Typically $1M per occurrence, $2M aggregate |

#### Professional Liability (E&O)

Covers design professionals for errors and omissions in professional services.

#### Workers' Compensation

| Element | Description |
|---------|-------------|
| Coverage | Workplace injuries, occupational disease |
| Basis | State-mandated |
| Experience Modification | Based on claims history |
| Cost | Premium based on payroll and classification |

#### Builder's Risk

| Element | Description |
|---------|-------------|
| Coverage | Property damage during construction |
| Basis | Project-specific or annual policy |
| Covered Perils | Fire, wind, theft, vandalism |
| Exclusions | Typically excludes flood, earthquake |

#### Equipment Insurance

| Type | Coverage |
|------|----------|
| Inland Marine | Owned equipment, tools |
| Rental Reimbursement | Rental costs during repair |
| Equipment Breakdown | Mechanical/electrical breakdown |

#### Commercial Auto

Covers owned, non-owned, and hired vehicles.

#### Umbrella/Excess Liability

Provides additional limits above primary policies.

### Insurance Accounting

**Annual Premium:**
```
General Liability Premium: $120,000 annually

Payment:
Dr. Prepaid Insurance                 $120,000
    Cr. Cash                                   $120,000

Monthly Amortization:
Dr. Insurance Expense                  $10,000
    Cr. Prepaid Insurance                       $10,000
```

**Workers' Compensation Allocation:**
```
Based on payroll, allocated to jobs:

Dr. Work in Process - Job 001          $8,500
Dr. Work in Process - Job 002          $6,200
Dr. Work in Process - Job 003          $4,800
Dr. General Overhead - Workers Comp    $2,500
    Cr. Workers Compensation Payable           $22,000
```

### Experience Modification Rate (EMR)

| EMR | Impact |
|-----|--------|
| 1.0 | Average experience, standard premium |
| < 1.0 | Better than average, premium discount |
| > 1.0 | Worse than average, premium surcharge |

**Premium Calculation:**
```
Manual Premium: $100,000
EMR: 0.85
Modified Premium: $100,000 × 0.85 = $85,000
```

## OCIP and CCIP Programs

### Owner-Controlled Insurance Program (OCIP)

| Feature | Description |
|---------|-------------|
| Sponsor | Owner purchases insurance |
| Coverage | All contractors under one policy |
| Benefit | Economies of scale, consistent coverage |
| Contractor Impact | Reduced insurance costs, credit to bid |

### Contractor-Controlled Insurance Program (CCIP)

| Feature | Description |
|---------|-------------|
| Sponsor | General contractor purchases insurance |
| Coverage | GC and all subcontractors |
| Benefit | Control over coverage, cost savings |
| Subcontractor Impact | Insurance credit required in bids |

### Accounting for Wrap-Up Programs

**Owner credit in contract:**
```
Contract Amount: $10,000,000
OCIP Credit (2%): $200,000
Net Contract: $9,800,000

Revenue recognition based on $9,800,000
```

## Disclosure Requirements

### Bond Disclosures

1. **Description:** Types of bonds in place
2. **Contingencies:** Potential bond claims
3. **Indemnification:** Personal guarantees
4. **Letters of Credit:** Supporting bond program

### Insurance Disclosures

1. **Coverage Types:** Description of insurance programs
2. **Self-Insurance:** Reserves and liabilities
3. **Claims:** Known claims and reserves
4. **Contingencies:** Potential uninsured losses

### Sample Note Disclosure

```
NOTE X - COMMITMENTS AND CONTINGENCIES

Surety Bonds
The Company has outstanding surety bonds totaling approximately $45 million,
consisting primarily of performance and payment bonds required for construction
contracts. The Company has agreed to indemnify the surety against losses. At
December 31, 2026, there were no known claims under these bonds.

Insurance
The Company maintains comprehensive insurance coverage including commercial
general liability, workers' compensation, and commercial auto. The Company is
self-insured for health benefits with stop-loss coverage for claims exceeding
$75,000 per individual. The self-insurance liability at December 31, 2026
was $185,000.
```

## Audit Procedures

### Bond Testing

| Procedure | Purpose |
|-----------|---------|
| Confirm outstanding bonds | Verify existence and amounts |
| Review indemnity agreements | Identify personal guarantees |
| Inquire about claims | Assess contingent liabilities |
| Test premium amortization | Verify expense recognition |
| Evaluate bonding capacity | Assess going concern |

### Insurance Testing

| Procedure | Purpose |
|-----------|---------|
| Review policies | Verify coverage adequacy |
| Confirm coverage | Third-party verification |
| Test premium allocation | Proper job costing |
| Review claims history | Assess loss reserves |
| Evaluate EMR trends | Assess operational safety |

---

*Previous: [Year-End Close](../01-construction-accounting-fundamentals/08-year-end-close.md)*  
*Next: [Contract Types](02-contract-types.md)*
