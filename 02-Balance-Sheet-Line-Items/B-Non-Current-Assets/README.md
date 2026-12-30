# B. Non-Current Assets

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Guide to Construction Company Fixed Assets and Other Non-Current Assets

---

## Table of Contents

1. [Land](#1-land)
2. [Buildings](#2-buildings)
3. [Construction Equipment](#3-construction-equipment)
4. [Vehicles](#4-vehicles)
5. [Office Equipment and Furniture](#5-office-equipment-and-furniture)
6. [Leasehold Improvements](#6-leasehold-improvements)
7. [Accumulated Depreciation](#7-accumulated-depreciation)
8. [Other Non-Current Assets](#8-other-non-current-assets)

---

## Overview: Construction Company Fixed Assets

### Why Fixed Assets Matter in Construction

Construction companies are typically **capital-intensive** businesses with significant investments in:
- Heavy equipment (excavators, cranes, loaders)
- Transportation (trucks, trailers, vehicles)
- Support equipment (scaffolding, forms, tools)
- Real property (offices, yards, shops)

**Key Metrics:**
- Fixed asset turnover ratio
- Equipment utilization rates
- Age of fleet
- Capital expenditure requirements

---

## 1. Land

### Definition
Real property owned by the company, NOT held for sale to customers.

### Types of Land in Construction Companies

| Type | Description | Accounting |
|------|-------------|------------|
| Office/Shop Land | Land under company buildings | Non-depreciable |
| Equipment Yard | Land used for equipment storage | Non-depreciable |
| Material Yard | Land for storing materials/aggregate | Non-depreciable |
| Investment Land | Land held for appreciation | Non-depreciable |

**NOT Included Here:**
- Land held for development and sale → Inventory
- Land purchased for specific contract → Job Cost

---

### Journal Entries

**Purchase of Land:**
```
Dr. Land                                250,000
    Cr. Cash / Notes Payable                    250,000
```

**Land Improvements (parking, fencing, drainage):**
```
Dr. Land Improvements                    50,000
    Cr. Cash                                     50,000
```
Note: Land improvements ARE depreciable (typically 15 years).

**Sale of Land:**
```
Dr. Cash                               300,000
    Cr. Land                                    250,000
    Cr. Gain on Sale of Land                     50,000
```

---

### Presentation

```
Land                                         $250,000
Land Improvements                              50,000
```

Or combined (use a caption that says so, because only the improvements are depreciated):
```
Land and Improvements                        $300,000
```

---

## 2. Buildings

### Definition
Structures owned by the company for operations:
- Office buildings
- Warehouses
- Equipment maintenance shops
- Storage facilities

---

### Capitalization Rules

**Capitalize:**
- Purchase price
- Closing costs (title, legal, recording)
- Initial improvements to make usable
- Major renovations/additions

**Expense:**
- Routine repairs and maintenance
- Cleaning and painting
- Minor repairs

---

### Depreciation

The lives below are **federal tax recovery periods**. For GAAP, depreciate over your own estimate of useful life. Many small companies use the tax life for buildings when the difference is not material.

| Building Type | Tax Recovery Period | Tax Method |
|--------------|-------------|--------|
| Commercial Building | 39 years | Straight-line |
| Residential Rental | 27.5 years | Straight-line |
| Land Improvements | 15 years | Straight-line or accelerated |

**Example - Annual Depreciation:**
Building Cost: $780,000
Land Value: $0 (separated)
Useful Life: 39 years
Annual Depreciation: $780,000 / 39 = $20,000

---

### Journal Entries

**Purchase Building:**
```
Dr. Buildings                           780,000
Dr. Land                                220,000
    Cr. Cash / Mortgage Payable               1,000,000
```

**Annual Depreciation:**
```
Dr. Depreciation Expense - G&A           20,000
    Cr. Accumulated Depreciation - Buildings     20,000
```

**Major Improvement (extends useful life):**
```
Dr. Buildings                            50,000
    Cr. Cash                                     50,000
```

---

## 3. Construction Equipment

### Definition
Heavy equipment and machinery used in construction operations:
- Excavators
- Bulldozers
- Cranes
- Loaders
- Backhoes
- Graders
- Concrete equipment
- Compaction equipment

---

### This is Often the Largest Fixed Asset Category

**Typical Equipment Values:**
| Equipment | Approximate Cost |
|-----------|------------------|
| Excavator (mid-size) | $150,000 - $400,000 |
| Bulldozer | $100,000 - $500,000 |
| Crane (tower) | $500,000 - $2,000,000+ |
| Loader | $75,000 - $250,000 |
| Concrete Pump | $200,000 - $800,000 |

---

### Capitalization vs. Expense

**Capitalize:**
- Purchase price
- Delivery costs
- Installation/setup costs
- Major overhauls that extend useful life
- Attachments that become part of equipment

**Expense:**
- Routine maintenance
- Fuel and lubricants
- Minor repairs
- Insurance
- Operator training

---

### Depreciation Methods

| Method | Best For | Tax Treatment |
|--------|----------|---------------|
| Straight-Line | Book purposes, simple | Available by election within MACRS |
| MACRS | Tax purposes | The general rule for tax; often not acceptable for GAAP if the lives are not realistic |
| Units of Production | High-use equipment | Book method; for tax only if you elect out of MACRS |
| Declining Balance | Accelerated depreciation | Built into MACRS |

**Typical Useful Lives (Book):**
| Equipment Type | Useful Life |
|----------------|-------------|
| Heavy Equipment | 5-10 years |
| Light Equipment | 3-7 years |
| Small Tools | 1-3 years or expense |

**MACRS Lives (Tax):**
| Equipment | MACRS Class |
|-----------|-------------|
| Most equipment used in construction | 5 years |
| Property with no assigned class life | 7 years |

**Tax write-offs (2026):** Property acquired after January 19, 2025 generally qualifies for **100% bonus depreciation** ([IRS Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf)). The Section 179 limit for 2026 is **$2,560,000**, reduced once purchases pass $4,090,000 ([Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf)). These are tax rules only. Do not write equipment off this way for GAAP books, and record deferred taxes on the difference if you are a C corporation.

---

### Example: Excavator Depreciation

**Facts:**
- Cost: $300,000
- Salvage Value: $30,000
- Useful Life: 6 years

**Straight-Line:**
Annual Depreciation = ($300,000 - $30,000) / 6 = $45,000/year

**Double Declining Balance:**
Year 1: $300,000 × (2/6) = $100,000
Year 2: ($300,000 - $100,000) × (2/6) = $66,667
And so on...

---

### Equipment Accounting Decision: Own vs. Charge to Jobs

**Option 1: Department Overhead**
Equipment costs collect in an overhead pool and are allocated to jobs. Job equipment cost is a **contract cost**, so it should end up in cost of revenue, not stay in G&A.

**Option 2: Direct Job Charging**
Equipment usage charged directly to jobs:
```
Dr. Cost of Revenue - Equipment (Job 101)    5,000
    Cr. Equipment Revenue (internal)                  5,000
```

**Option 3: Equipment Division**
Separate profit center "rents" equipment to jobs at market rates.

**For Options 2 and 3:** internal equipment revenue is not revenue for GAAP. Report it as a reduction of equipment cost, and remove any internal profit so jobs carry actual cost. Internal markup left in job cost distorts percent complete.

---

### Journal Entries

**Purchase Equipment:**
```
Dr. Construction Equipment              300,000
    Cr. Cash / Notes Payable                    300,000
```

**Depreciation:**
```
Dr. Depreciation Expense                 45,000
    Cr. Accumulated Depreciation - Equipment     45,000
```

**Major Repair (capitalize):**
```
Dr. Construction Equipment               25,000
    Cr. Cash / Accounts Payable                  25,000
```

**Routine Maintenance (expense):**
```
Dr. Repairs & Maintenance Expense         2,500
    Cr. Cash / Accounts Payable                   2,500
```

**Sale of Equipment:**
```
Dr. Cash                                 75,000
Dr. Accumulated Depreciation            180,000
Dr. Loss on Sale of Equipment            45,000
    Cr. Construction Equipment                  300,000
```
Book value is $300,000 - $180,000 = $120,000, so selling for $75,000 is a $45,000 loss. If the price were above book value, the difference would be a credit to Gain on Sale of Equipment.

---

## 4. Vehicles

### Definition
Transportation equipment:
- Pickup trucks
- Dump trucks
- Flatbed trucks
- Trailers
- Service vehicles
- Company cars

---

### Depreciation

**Typical Lives:**
| Vehicle Type | Book Life | MACRS |
|-------------|-----------|-------|
| Pickup trucks | 5 years | 5 years |
| Heavy trucks | 5-7 years | 5 years |
| Trailers | 5-10 years | 5 years |
| Passenger vehicles | 5 years | 5 years |

**Luxury Vehicle Limitations (Tax):**
Passenger vehicles used for business have annual depreciation caps under tax law.

---

### Journal Entries

**Purchase Vehicle:**
```
Dr. Vehicles                             65,000
    Cr. Cash / Auto Loan Payable                 65,000
```

**Depreciation:**
```
Dr. Depreciation Expense                 13,000
    Cr. Accumulated Depreciation - Vehicles      13,000
```

**Trade-In (No Boot Received):**
```
Dr. Vehicles (new)                       75,000
Dr. Accumulated Depreciation - Old       52,000
    Cr. Vehicles (old)                           65,000
    Cr. Cash (boot paid)                         62,000
```
This works because the trade-in allowance ($75,000 - $62,000 = $13,000) equals the old vehicle's book value ($65,000 - $52,000 = $13,000). When they differ, a gain or loss is normally recorded, because exchanges with commercial substance are measured at fair value (ASC 845).

---

## 5. Office Equipment and Furniture

### Definition
- Computers and peripherals
- Office furniture
- Phone systems
- Copiers/printers
- Office equipment

---

### Capitalization Threshold

**Most Companies Set a Threshold:**
- Items over $2,500 (or $5,000): Capitalize
- Items under threshold: Expense

**Example Policy:**
"The Company capitalizes fixed asset purchases with a useful life greater than one year and a cost exceeding $2,500."

---

### Depreciation

| Asset Type | Useful Life | MACRS |
|------------|-------------|-------|
| Computers | 3-5 years | 5 years |
| Furniture | 7 years | 7 years |
| Office equipment | 5-7 years | 5-7 years |

---

### Journal Entries

**Purchase Computer System:**
```
Dr. Office Equipment                     15,000
    Cr. Cash                                     15,000
```

**Expense Small Purchase (under threshold):**
```
Dr. Office Expense                          800
    Cr. Cash                                        800
```

---

## 6. Leasehold Improvements

### Definition
Improvements to leased property:
- Build-out of office space
- Improvements to rented shop/yard
- Tenant improvements

---

### Depreciation

**Rule:** Amortize over the **SHORTER** of:
- Useful life of improvement, OR
- Remaining lease term (including reasonably certain renewal options)

**Example:**
- Improvement Cost: $50,000
- Useful Life: 15 years
- Lease Term: 5 years with 5-year renewal option
- Amortization Period: 10 years (if renewal reasonably certain) or 5 years (if not)

**Exception - you lease from an entity under common control** (for example, the owner's LLC owns the yard). Under [ASU 2023-01](https://www.grantthornton.com/insights/articles/audit/2023/snapshot/april/new-leasing-guidance-for-entities-under-common-control), effective for years beginning after December 15, 2023, amortize the improvements over their useful life to the common control group for as long as you control use of the property. When that control ends, the remaining balance goes through equity as a transfer. The period is capped if the related lessor itself leases from an unrelated party.

---

### Journal Entries

**Leasehold Improvement:**
```
Dr. Leasehold Improvements               50,000
    Cr. Cash                                     50,000
```

**Amortization:**
```
Dr. Amortization Expense                  5,000
    Cr. Accumulated Amortization - Leasehold      5,000
```

---

## 7. Accumulated Depreciation

### Definition
Contra-asset account representing the cumulative depreciation taken on fixed assets.

---

### Presentation Options

**Option 1 - Single Line:**
```
Property and Equipment, net                    $850,000
```

**Option 2 - Separate Accumulated Depreciation:**
```
Property and Equipment              $1,500,000
Less: Accumulated Depreciation        (650,000)
                                    ───────────
Property and Equipment, net           $850,000
```

**Option 3 - By Category:**
```
Property and Equipment:
  Land                              $  250,000
  Buildings                            780,000
  Construction Equipment             1,500,000
  Vehicles                             350,000
  Office Equipment                      75,000
                                    ───────────
                                     2,955,000
  Less: Accumulated Depreciation    (1,250,000)
                                    ───────────
  Property and Equipment, net       $1,705,000
```

---

### Journal Entry (Monthly/Annual)

```
Dr. Cost of Revenue - Depreciation      XX,XXX    (job equipment and trucks)
Dr. Depreciation Expense - G&A           X,XXX    (office and buildings)
    Cr. Accumulated Depreciation - Buildings     X,XXX
    Cr. Accumulated Depreciation - Equipment    XX,XXX
    Cr. Accumulated Depreciation - Vehicles      X,XXX
    Cr. Accumulated Depreciation - Office        X,XXX
```

---

## 8. Other Non-Current Assets

### Common Items

| Asset | Description |
|-------|-------------|
| **Cash Value Life Insurance (CVLI)** | Cash surrender value of company-owned policies |
| **Security Deposits** | Deposits due back > 1 year |
| **Long-term Retention Receivable** | Retention expected > 1 year |
| **Operating Lease Right-of-Use Assets** | Leased yards, offices, and equipment with terms over 12 months (ASC 842) |
| **Goodwill** | From business acquisitions |
| **Other Intangibles** | Customer lists, non-compete agreements |
| **Long-term Investments** | Investments in other companies |
| **Notes Receivable - Long-Term** | Loans due > 1 year |

---

### Cash Value Life Insurance (Key-Man Policies)

**Common in Construction:**
Many construction companies own life insurance on key executives (key-man insurance).

**Accounting:**
- Record at cash surrender value
- Changes in CSV go through Other Income/Expense

**Journal Entry - Annual CSV Increase:**
```
Dr. Cash Value Life Insurance            12,000
    Cr. Other Income - CSV Increase              12,000
```

---

### Goodwill

**Arises from acquisitions** when purchase price exceeds fair value of identifiable net assets.

**Default rule:** not amortized; test for impairment at least annually.

**Private company alternative (ASU 2014-02):** a private company may elect to amortize goodwill straight-line over 10 years or less and test it only when a triggering event occurs. Many private contractors use it. Consider lenders, sureties, and any plan to sell or go public before electing.

**Journal Entry - Impairment:**
```
Dr. Goodwill Impairment Loss            50,000
    Cr. Goodwill                                 50,000
```

---

### Balance Sheet Presentation

**Other Assets Section:**
```
OTHER ASSETS:
  Cash Value of Life Insurance           $125,000
  Security Deposits                        15,000
  Goodwill                                200,000
  Other                                    10,000
                                        ──────────
  Total Other Assets                     $350,000
```

---

## Fixed Asset Schedules (For Audit/Review)

### Sample Fixed Asset Roll-Forward

| Category | Beg Balance | Additions | Disposals | End Balance |
|----------|-------------|-----------|-----------|-------------|
| Land | $250,000 | $0 | $0 | $250,000 |
| Buildings | 780,000 | 25,000 | 0 | 805,000 |
| Equipment | 1,200,000 | 350,000 | (150,000) | 1,400,000 |
| Vehicles | 300,000 | 85,000 | (35,000) | 350,000 |
| Office | 50,000 | 25,000 | 0 | 75,000 |
| **Total** | **$2,580,000** | **$485,000** | **($185,000)** | **$2,880,000** |

### Sample Accumulated Depreciation Roll-Forward

| Category | Beg Balance | Current Yr | Disposals | End Balance |
|----------|-------------|------------|-----------|-------------|
| Buildings | ($200,000) | ($20,000) | $0 | ($220,000) |
| Equipment | (600,000) | (175,000) | 120,000 | (655,000) |
| Vehicles | (150,000) | (50,000) | 28,000 | (172,000) |
| Office | (25,000) | (12,000) | 0 | (37,000) |
| **Total** | **($975,000)** | **($257,000)** | **$148,000** | **($1,084,000)** |

---

## Key Audit Considerations

| Area | Audit Procedures |
|------|-----------------|
| Existence | Physical inspection, asset listing review |
| Completeness | Review invoices for unrecorded assets |
| Valuation | Recalculate depreciation, test useful lives |
| Rights | Review titles, loan documents |
| Classification | Proper current vs. non-current |
| Presentation | Proper disclosure |

---

## Next Section: [C. Current Liabilities](../C-Current-Liabilities/)
