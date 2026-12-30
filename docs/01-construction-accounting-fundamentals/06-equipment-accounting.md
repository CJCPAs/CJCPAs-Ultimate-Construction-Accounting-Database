# Equipment Accounting in Construction

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Overview

Construction companies make significant investments in equipment. Proper accounting for equipment affects profitability, tax liability, and financial statement presentation. This includes owned equipment, leased equipment, and rental equipment.

## Equipment Categories

### Owned Equipment

| Category | Examples | Typical Life |
|----------|----------|--------------|
| Heavy Equipment | Excavators, dozers, cranes | 10,000-20,000 hours |
| Support Equipment | Generators, compressors | 5,000-10,000 hours |
| Vehicles | Trucks, pickups | 5-7 years |
| Small Equipment | Power tools, pumps | 3-5 years |

### Leased Equipment

| Lease Type | Characteristics | Accounting Treatment |
|------------|-----------------|---------------------|
| Finance Lease | Meets any one of the five ASC 842 criteria (see [Classification Test](#classification-test)) | ROU asset and lease liability; interest plus amortization expense |
| Operating Lease | Meets none of the five criteria | ROU asset and lease liability; single straight-line lease expense |
| Short-Term Lease (policy election) | 12 months or less, no purchase option reasonably certain to be exercised | May be kept off the balance sheet; expense over lease term |

### Rented Equipment

Short-term rental from third parties, expensed as incurred. A "rental" that runs, or is reasonably certain to be extended, beyond 12 months is a lease that belongs on the balance sheet under ASC 842.

## Capitalization

### Capitalization Criteria

Assets should be capitalized when:
1. Useful life exceeds one year
2. Cost exceeds capitalization threshold (typically $2,500-$5,000)
3. Asset is used in operations

### Capitalized Costs

| Cost Component | Include? | Notes |
|----------------|----------|-------|
| Purchase price | Yes | Net of discounts |
| Sales tax | Yes | Capitalized |
| Freight/delivery | Yes | To put in use |
| Installation | Yes | To put in use |
| Initial repairs | Yes | If necessary for use |
| Training | No | Expense as incurred |
| Maintenance agreements | No | Expense over term |
| Financing costs | Generally No | Except during construction |

### Journal Entry for Acquisition

```
Purchase of excavator:
Equipment cost:        $350,000
Sales tax:              $28,000
Delivery:                $2,000
Total capitalized:     $380,000

Dr. Equipment - Heavy              $380,000
    Cr. Cash / Notes Payable               $380,000
```

## Depreciation Methods

### Straight-Line (Book)

```
Annual Depreciation = (Cost - Salvage Value) / Useful Life

Example:
Cost: $380,000
Salvage: $30,000
Life: 10 years
Annual Depreciation: ($380,000 - $30,000) / 10 = $35,000/year
```

### Units of Production (Operating Hours)

```
Depreciation per Hour = (Cost - Salvage Value) / Total Estimated Hours

Example:
Cost: $380,000
Salvage: $30,000
Estimated Hours: 10,000
Rate: ($380,000 - $30,000) / 10,000 = $35/hour

If 1,200 hours used this year: 1,200 × $35 = $42,000 depreciation
```

### MACRS (Tax)

| Asset Class | Recovery Period | Method |
|-------------|-----------------|--------|
| Vehicles (autos, light and heavy trucks) | 5 years | 200% DB |
| Heavy equipment used in construction | 5 years | 200% DB |
| Office furniture and fixtures | 7 years | 200% DB |
| Land improvements | 15 years | 150% DB |
| Nonresidential buildings | 39 years | Straight-line |

Assets used by contractors in construction fall in asset class 15.0 (class life 6 years), which is 5-year property, not 7-year. See Appendix B of [IRS Publication 946](https://www.irs.gov/publications/p946). Over-the-road tractor units are 3-year property.

### Depreciation Entry

```
Dr. Depreciation Expense - Equipment     $35,000
    Cr. Accumulated Depreciation - Equipment     $35,000
```

## Internal Equipment Rates

### Purpose

Internal rates allow:
1. Charging jobs for equipment use
2. Tracking equipment profitability
3. Supporting bid estimates
4. Comparing owned vs. rented costs

### Rate Components

#### Ownership Costs

| Component | Calculation |
|-----------|-------------|
| Depreciation | (Cost - Salvage) / Life Hours |
| Interest | (Average Investment × Rate) / Annual Hours |
| Insurance | Annual Premium / Annual Hours |
| Property Tax | Annual Tax / Annual Hours |

#### Operating Costs

| Component | Calculation |
|-----------|-------------|
| Fuel | Consumption Rate × Price per Gallon |
| Maintenance | Historical Cost / Hours |
| Repairs | Historical Cost / Hours |
| Tires/Tracks | Replacement Cost / Life Hours |

### Sample Rate Calculation

```
EQUIPMENT RATE CALCULATION
Equipment: CAT 320 Excavator
Purchase Price: $380,000
Salvage Value: $30,000
Estimated Life: 10,000 hours
Annual Usage: 1,500 hours

OWNERSHIP COSTS (per hour):
Depreciation: ($380,000 - $30,000) / 10,000    = $35.00
Interest: ($380,000 × 0.5 × 6%) / 1,500        = $ 7.60
Insurance: $5,700 / 1,500                       = $ 3.80
Property Tax: $2,850 / 1,500                    = $ 1.90
─────────────────────────────────────────────────────────
Total Ownership                                 = $48.30/hr

OPERATING COSTS (per hour):
Fuel: 6 gallons × $4.00                        = $24.00
Maintenance/Repairs: historical average         = $12.00
Tires/Tracks: $15,000 / 3,000 hours            = $ 5.00
─────────────────────────────────────────────────────────
Total Operating                                 = $41.00/hr

TOTAL HOURLY RATE (bare)                        = $89.30/hr
With Operator ($55/hr fully loaded)             = $144.30/hr
```

## Equipment Accounting Entries

### Charging Jobs

**Monthly equipment charges to jobs:**
```
Dr. Work in Process - Equipment (Job 2026-001)   $15,000
Dr. Work in Process - Equipment (Job 2026-002)    $8,500
Dr. Work in Process - Equipment (Job 2026-003)   $12,000
    Cr. Equipment Revenue - Internal                     $35,500
```

This is an internal cost-allocation credit, not revenue from a customer. For external financial statements, eliminate it against equipment costs so that contract costs reflect the actual cost of owning and operating the equipment.

### Recording Actual Costs

**Depreciation:**
```
Dr. Equipment Expense - Depreciation            $35,000
    Cr. Accumulated Depreciation - Equipment            $35,000
```

**Fuel:**
```
Dr. Equipment Expense - Fuel                    $18,000
    Cr. Cash / Accounts Payable                         $18,000
```

**Repairs:**
```
Dr. Equipment Expense - Repairs                 $12,500
    Cr. Cash / Accounts Payable                         $12,500
```

### Equipment Department P&L

```
EQUIPMENT DEPARTMENT INCOME STATEMENT
For the Year Ended December 31, 2026

Equipment Revenue - Internal Charges                 $425,000

Equipment Expenses:
  Depreciation                         $245,000
  Interest                              $32,000
  Insurance                             $18,500
  Fuel                                 $112,000
  Repairs & Maintenance                 $45,000
  Other                                 $12,500
Total Equipment Expenses                             $465,000
─────────────────────────────────────────────────────────────
Equipment Department (Loss)                          ($40,000)
```

## Lease Accounting (ASC 842)

### Classification Test

A lease is a finance lease if ANY criteria met:
1. Ownership transfers by the end of the lease term
2. The lease contains a purchase option the lessee is reasonably certain to exercise
3. Lease term is for the major part of the remaining economic life (75% is a commonly used threshold)
4. Present value of payments plus any lessee residual value guarantee is substantially all of fair value (90% is a commonly used threshold)
5. Asset is so specialized that the lessor has no expected alternative use at the end of the term

ASC 842 itself uses the words "major part" and "substantially all"; 75% and 90% are one reasonable approach described in its implementation guidance, not bright-line rules.

### Finance Lease Accounting

**Initial Recognition:**
```
Present Value of Lease Payments: $280,000
(Use the rate implicit in the lease if readily determinable;
otherwise the incremental borrowing rate, or a risk-free rate
if a private company elects it for that class of asset)

Dr. Right-of-Use Asset                  $280,000
    Cr. Lease Liability                         $280,000
```

**Monthly Payment:**
```
36 payments in arrears, 6% annual rate (0.5% per month)
Monthly Payment: $8,518
Interest Portion (month 1): $280,000 × 0.5% = $1,400
Principal Portion: $7,118

Dr. Interest Expense                     $1,400
Dr. Lease Liability                      $7,118
    Cr. Cash                                     $8,518
```

**Amortization:**
```
$280,000 / 36 months = $7,778

Dr. Amortization Expense - ROU Asset     $7,778
    Cr. Accumulated Amortization - ROU Asset     $7,778

(If ownership transfers or a purchase option is reasonably certain
to be exercised, amortize over the asset's useful life instead.)
```

### Operating Lease Accounting

**Initial Recognition:**
```
Present Value of Lease Payments: $85,000
(36 payments of $2,586 in arrears at 6%)

Dr. Right-of-Use Asset                   $85,000
    Cr. Lease Liability                          $85,000
```

**Monthly Recognition:**
```
Straight-line expense = total undiscounted payments / term
                      = (36 × $2,586) / 36 = $2,586
Liability reduction (month 1) = $2,586 - ($85,000 × 0.5%) = $2,161

Dr. Lease Expense (straight-line)        $2,586
Dr. Lease Liability                      $2,161
    Cr. Cash                                       $2,586
    Cr. Right-of-Use Asset (amortization)          $2,161
```

## Equipment Records and Tracking

### Equipment Master File

| Field | Description |
|-------|-------------|
| Equipment ID | Unique identifier |
| Description | Make, model, serial number |
| Category | Heavy, support, vehicle |
| Acquisition Date | Date placed in service |
| Original Cost | Capitalized amount |
| Salvage Value | Estimated residual |
| Depreciation Method | Straight-line, hours |
| Location | Current job assignment |
| Status | Active, idle, disposed |

### Hour Tracking

| Method | Description |
|--------|-------------|
| Hour Meters | Physical meter readings |
| GPS Tracking | Automated hour capture |
| Timecards | Operator-reported hours |
| Fuel Records | Hours estimated from fuel use |

### Maintenance Records

| Record Type | Purpose |
|-------------|---------|
| Service History | Track maintenance performed |
| Repair Log | Document repairs and costs |
| Parts Inventory | Track parts used |
| Warranty Claims | Document warranty repairs |

## Equipment Disposal

### Sale of Equipment

```
Equipment Original Cost: $380,000
Accumulated Depreciation: $245,000
Book Value: $135,000
Sale Price: $120,000
Loss on Sale: $15,000

Dr. Cash                                $120,000
Dr. Accumulated Depreciation            $245,000
Dr. Loss on Sale of Equipment            $15,000
    Cr. Equipment - Heavy                       $380,000
```

### Trade-In

```
Old Equipment Book Value: $135,000
Trade-In Allowance: $150,000
New Equipment Price: $420,000
Cash Paid: $270,000

Dr. Equipment - Heavy (new)             $420,000
Dr. Accumulated Depreciation (old)      $245,000
    Cr. Equipment - Heavy (old)                 $380,000
    Cr. Gain on Trade-In                         $15,000
    Cr. Cash                                    $270,000
```

The gain is only as good as the trade-in value. Dealers sometimes inflate the allowance and the "price" of the new unit together. Measure the exchange using the fair value of the old machine, not the stated allowance, when the two differ. For federal income tax, trades of equipment no longer qualify for like-kind deferral (Section 1031 has been limited to real property since 2018), so a trade-in is a taxable disposition.

### Abandonment/Scrap

```
Equipment Original Cost: $25,000
Accumulated Depreciation: $25,000
Book Value: $0
Scrap Recovery: $500

Dr. Cash                                   $500
Dr. Accumulated Depreciation             $25,000
    Cr. Equipment - Small                        $25,000
    Cr. Gain on Disposal                            $500
```

## Tax Considerations

### Section 179 Expensing

| Tax Year Beginning In | Maximum Deduction | Phase-Out Begins At |
|------|-------------------|---------------------|
| 2024 | $1,220,000 | $3,050,000 |
| 2025 | $2,500,000 | $4,000,000 |
| 2026 | $2,560,000 | $4,090,000 |
| 2027 | $2,640,000 | $4,230,000 |

Sources: [IRS Publication 946](https://www.irs.gov/pub/irs-pdf/p946.pdf) and [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) for 2025 and 2026; [2027 inflation adjustments summary](https://www.currentfederaltaxdevelopments.com/blog/2026/11/5/2027-inflation-adjusted-tax-provisions-technical-analysis-and-legal-index-for-tax-practitioners) (secondary source) for 2027.

Allows immediate expensing of qualifying equipment purchases, limited to taxable business income. The maximum is reduced dollar for dollar by qualifying purchases above the phase-out amount.

### Bonus Depreciation

| Property | Percentage |
|-------------------|------------|
| Placed in service in 2023 | 80% |
| Placed in service in 2024 | 60% |
| Acquired before January 20, 2025, placed in service in 2025 | 40% |
| Acquired before January 20, 2025, placed in service in 2026 | 20% |
| **Acquired after January 19, 2025** | **100% (permanent)** |

Property is generally treated as acquired no later than the date of the written binding contract, so a machine ordered under a binding contract before January 20, 2025 can still be stuck at the lower rate. See [IRS Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf). Many states do not conform to federal bonus depreciation or to the higher Section 179 limits; check each state.

### De Minimis Safe Harbor

May expense items costing up to $2,500 per invoice or item, or up to $5,000 if the taxpayer has an applicable financial statement (generally audited) and a written capitalization policy in place at the start of the year. The election is made annually on the return. See the [IRS tangible property regulations page](https://www.irs.gov/businesses/small-businesses-self-employed/tangible-property-final-regulations).

---

*Previous: [Billing Methods](05-billing-methods.md)*  
*Next: [Joint Ventures](07-joint-ventures.md)*
