# E. Equity

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Guide to Construction Company Stockholders' Equity

---

## Table of Contents

1. [Overview: Entity Types in Construction](#overview-entity-types-in-construction)
2. [Common Stock](#1-common-stock)
3. [Additional Paid-In Capital](#2-additional-paid-in-capital)
4. [Retained Earnings](#3-retained-earnings)
5. [Distributions/Dividends](#4-distributionsdividends)
6. [Treasury Stock](#5-treasury-stock)
7. [Members' Capital (LLC)](#6-members-capital-llc)
8. [Partners' Capital (Partnership)](#7-partners-capital-partnership)
9. [S Corporation Considerations](#8-s-corporation-considerations)

---

## Overview: Entity Types in Construction

### Common Entity Structures

| Entity Type | Prevalence | Key Features |
|-------------|------------|--------------|
| **S Corporation** | Very Common | Pass-through taxation, limited liability |
| **LLC** | Very Common | Flexibility, pass-through taxation |
| **C Corporation** | Less Common | Double taxation, but lower rates |
| **Partnership** | Common for JVs | Pass-through, joint ventures |
| **Sole Proprietorship** | Small contractors | Simple, unlimited liability |

---

### Why Entity Type Matters for Equity

| Entity | Equity Section Title | Components |
|--------|---------------------|------------|
| C Corporation | Stockholders' Equity | Stock, APIC, Retained Earnings |
| S Corporation | Stockholders' Equity | Stock, APIC, Retained Earnings |
| LLC | Members' Equity | Members' Capital |
| Partnership | Partners' Capital | Partner Capital Accounts |
| Sole Prop | Owner's Equity | Capital Account |

---

## 1. Common Stock

### Definition
The par value of shares issued to shareholders.

---

### Components

| Term | Definition |
|------|------------|
| **Authorized Shares** | Maximum shares company CAN issue |
| **Issued Shares** | Shares actually issued |
| **Outstanding Shares** | Issued shares minus treasury shares |
| **Par Value** | Nominal value assigned to each share |
| **No Par Stock** | Stock without stated par value |

---

### Construction Companies - Typical Setup

Most construction companies are:
- Closely held (few shareholders)
- Often S corporations
- Simple capital structure
- Par value often $1 or minimal

**Example:**
- Authorized: 100,000 shares
- Issued/Outstanding: 1,000 shares
- Par Value: $1
- Common Stock balance: $1,000

---

### Journal Entries

**Initial Stock Issuance:**
```
Dr. Cash                               100,000
    Cr. Common Stock (1,000 shares × $1)         1,000
    Cr. Additional Paid-In Capital              99,000
```

**Stock Issued for Services:**
```
Dr. Compensation Expense                50,000
    Cr. Common Stock                               500
    Cr. Additional Paid-In Capital              49,500
```

---

### Balance Sheet Presentation

```
STOCKHOLDERS' EQUITY:
  Common Stock, $1 par value;
    100,000 shares authorized;
    1,000 shares issued and outstanding          $1,000
```

---

## 2. Additional Paid-In Capital

### Definition
Amount received from shareholders in excess of par value.

Also called:
- Paid-In Capital in Excess of Par
- Capital Surplus
- APIC

---

### Calculation

```
Cash Received for Stock               $100,000
Less: Par Value (1,000 × $1)            (1,000)
                                      ─────────
Additional Paid-In Capital            $ 99,000
```

---

### Journal Entry

Included in stock issuance entries above.

---

### Balance Sheet Presentation

```
STOCKHOLDERS' EQUITY:
  Common Stock, $1 par                        $1,000
  Additional Paid-In Capital                  99,000
```

---

## 3. Retained Earnings

### Definition
Cumulative net income earned by the company since inception, minus dividends/distributions.

---

### The Retained Earnings Roll-Forward

```
Beginning Retained Earnings            $500,000
  + Net Income (Current Year)           150,000
  - Dividends/Distributions             (75,000)
  + Prior Period Adjustments                  0
                                      ─────────
Ending Retained Earnings              $575,000
```

---

### Construction Company Considerations

**Retained Earnings = "Permanent Capital"**

For sureties, retained earnings represent:
- Accumulated profits
- Financial cushion
- Bonding capacity base

**Strong Retained Earnings = Better Bonding**

---

### Journal Entries

**Close Net Income to Retained Earnings (Year-End):**
```
Dr. Income Summary                     150,000
    Cr. Retained Earnings                      150,000
```

**Record Dividends:**
```
Dr. Retained Earnings                   75,000
    Cr. Dividends Payable                       75,000
```

**Pay Dividends:**
```
Dr. Dividends Payable                   75,000
    Cr. Cash                                    75,000
```

---

### Negative Retained Earnings (Deficit)

**Causes:**
- Cumulative losses exceed cumulative profits
- Large distributions exceeding earnings
- Prior period adjustments

**Presentation:**
```
Retained Earnings (Deficit)                $(125,000)
```

**Surety Impact:**
- Red flag for bonding
- May require personal guarantees
- Limits single job/aggregate limits

---

### Balance Sheet Presentation

```
STOCKHOLDERS' EQUITY:
  Common Stock                                $1,000
  Additional Paid-In Capital                  99,000
  Retained Earnings                          575,000
                                          ──────────
  Total Stockholders' Equity                $675,000
```

---

## 4. Distributions/Dividends

### Definition
Payments to shareholders/owners from company earnings.

---

### Types

| Type | Description |
|------|-------------|
| **Cash Dividends** | Most common - cash payment |
| **Property Dividends** | Distribution of property |
| **Stock Dividends** | Additional shares issued |
| **S Corp Distributions** | Pass-through entity distributions |
| **LLC Distributions** | Member draws/distributions |

---

### S Corporation Distributions - Special Rules

**S Corps pass through income but often retain cash:**
- Shareholders pay tax on their share of income
- Company may not distribute all earnings
- Distributions reduce stock basis

**AAA Account (Accumulated Adjustments Account):**
A tax account, not a GAAP equity account. It matters mostly for S corps that have old C corporation earnings and profits (E&P): distributions come out of AAA first, before E&P that would be taxed as dividends. An S corp with no E&P generally looks to **stock basis** instead: distributions are tax-free up to the shareholder's basis, and any excess is usually capital gain. Ask your tax advisor before making large distributions.

**Example:**
- Shareholder owns 50%
- S Corp net income: $200,000
- Shareholder's K-1 income: $100,000
- Cash distributed: $75,000

Shareholder pays tax on $100,000, but only received $75,000 cash.

---

### Journal Entries

**Declare Cash Dividend:**
```
Dr. Retained Earnings                   50,000
    Cr. Dividends Payable                       50,000
```

**Pay Cash Dividend:**
```
Dr. Dividends Payable                   50,000
    Cr. Cash                                    50,000
```

**S Corp Distribution (Single Entry):**
```
Dr. Distributions                       50,000
    Cr. Cash                                    50,000
```
(Distributions account closed to Retained Earnings at year-end)

---

### Balance Sheet Presentation

**Distributions shown in equity roll-forward, not as separate line:**

```
STOCKHOLDERS' EQUITY:
  Common Stock                                $1,000
  Additional Paid-In Capital                  99,000
  Retained Earnings                          575,000
                                          ──────────
  Total Stockholders' Equity                $675,000
```

---

## 5. Treasury Stock

### Definition
Company's own stock that has been repurchased and is held by the company.

---

### Why Construction Companies Hold Treasury Stock

| Reason | Description |
|--------|-------------|
| **Shareholder buyout** | Buying out departing shareholder |
| **Estate settlement** | Purchasing deceased shareholder's stock |
| **Employee compensation** | Reissue for stock comp plans |
| **Ownership consolidation** | Concentrating ownership |

---

### Cost Method (Most Common)

**Record at cost paid to repurchase:**

**Purchase Treasury Stock:**
```
Dr. Treasury Stock                     100,000
    Cr. Cash                                   100,000
```

**Reissue Treasury Stock (at higher price):**
```
Dr. Cash                               120,000
    Cr. Treasury Stock                         100,000
    Cr. Additional Paid-In Capital              20,000
```

**Reissue Treasury Stock (at lower price):**
```
Dr. Cash                                80,000
Dr. Additional Paid-In Capital          20,000
    Cr. Treasury Stock                         100,000
```
Use paid-in capital only up to the amount created by earlier treasury stock gains. Any excess is a debit to Retained Earnings. Treasury stock transactions never produce income statement gains or losses.

---

### Balance Sheet Presentation

**Treasury Stock is a CONTRA-EQUITY account:**

```
STOCKHOLDERS' EQUITY:
  Common Stock                                $1,000
  Additional Paid-In Capital                  99,000
  Retained Earnings                          575,000
  Less: Treasury Stock, at cost             (100,000)
                                          ──────────
  Total Stockholders' Equity                $575,000
```

---

## 6. Members' Capital (LLC)

### Definition
For LLCs, equity is represented as Members' Capital accounts.

---

### LLC Equity Structure

| Component | Description |
|-----------|-------------|
| **Member Contributions** | Capital put in by members |
| **Allocations** | Share of income/loss |
| **Distributions** | Cash/property distributed |
| **Capital Account Balance** | Net of above |

---

### Multi-Member LLC Example

| Member | Contributions | + Income | - Distributions | = Capital |
|--------|---------------|----------|-----------------|-----------|
| Member A | $200,000 | $75,000 | ($50,000) | $225,000 |
| Member B | $100,000 | $37,500 | ($25,000) | $112,500 |
| Member C | $100,000 | $37,500 | ($25,000) | $112,500 |
| **Total** | **$400,000** | **$150,000** | **($100,000)** | **$450,000** |

---

### Journal Entries

**Member Contribution:**
```
Dr. Cash                               200,000
    Cr. Member A Capital                       200,000
```

**Allocate Net Income:**
```
Dr. Income Summary                     150,000
    Cr. Member A Capital                        75,000
    Cr. Member B Capital                        37,500
    Cr. Member C Capital                        37,500
```

**Member Distribution:**
```
Dr. Member A Capital                    50,000
    Cr. Cash                                    50,000
```

---

### Balance Sheet Presentation

**Single Line (Typical):**
```
MEMBERS' EQUITY:
  Members' Capital                          $450,000
```

**By Member (if disclosed):**
```
MEMBERS' EQUITY:
  Member A Capital                     $225,000
  Member B Capital                      112,500
  Member C Capital                      112,500
                                      ──────────
  Total Members' Equity               $450,000
```

---

## 7. Partners' Capital (Partnership)

### Definition
For partnerships, equity is represented as Partners' Capital accounts.

---

### Common in Construction For:
- Joint ventures
- Multi-firm projects
- Professional partnerships

---

### Partnership Equity Structure

Similar to LLCs:
- Contributions
- Allocations (per partnership agreement)
- Distributions
- Draws

---

### Journal Entries

**Partner Contribution:**
```
Dr. Cash                               150,000
    Cr. Partner A Capital                      150,000
```

**Allocate Income (60/40 split):**
```
Dr. Income Summary                     100,000
    Cr. Partner A Capital (60%)                 60,000
    Cr. Partner B Capital (40%)                 40,000
```

**Partner Draw:**
```
Dr. Partner A Drawing                   25,000
    Cr. Cash                                    25,000
```

**Close Drawing Account:**
```
Dr. Partner A Capital                   25,000
    Cr. Partner A Drawing                       25,000
```

---

### Balance Sheet Presentation

```
PARTNERS' CAPITAL:
  Partner A Capital                    $185,000
  Partner B Capital                     140,000
                                      ──────────
  Total Partners' Capital             $325,000
```

---

## 8. S Corporation Considerations

### Overview

S Corporations are a very common structure for small and mid-size construction companies.

---

### Key Features

| Feature | Description |
|---------|-------------|
| **Pass-Through** | Income taxed at shareholder level |
| **Limited Shareholders** | Max 100 shareholders |
| **Single Class of Stock** | Only one class allowed (differences in voting rights are fine). Distributions must follow ownership percentages |
| **Basis Tracking** | Shareholders track stock basis |

---

### S Corp Equity Components

| Component | Description |
|-----------|-------------|
| **Common Stock** | Par value of shares |
| **APIC** | Excess over par |
| **Retained Earnings** | Cumulative earnings |
| **AAA** | Accumulated adjustments account (tax) |
| **Distributions** | Reduce AAA and basis |

---

### Distribution vs. Salary (Critical Issue)

**IRS Scrutiny:**
S Corp shareholders who work in the business must take "reasonable compensation."

**Common Mistake:**
Taking all income as distributions to avoid payroll taxes.

**Proper Approach:**
- Pay reasonable salary (subject to payroll taxes)
- Distribute remaining profits (not subject to payroll taxes)

**Example:**
- S Corp income before owner's salary: $300,000
- Reasonable salary: $150,000 (payroll taxes apply)
- Distribution: $100,000 (no payroll taxes)
- Retained: $50,000

The shareholder pays income tax on the full $150,000 left after salary, not only on the $100,000 distributed. The numbers are illustrative; what is reasonable depends on the owner's duties and local market pay.

---

### Journal Entry - S Corp Shareholder Salary

**Record Salary:**
```
Dr. Officer Salary Expense             150,000
    Cr. Payroll Liabilities                    30,000
    Cr. Cash                                  120,000
```

**Distribution:**
```
Dr. Distributions                      100,000
    Cr. Cash                                  100,000
```

---

### Balance Sheet Presentation (S Corp)

```
STOCKHOLDERS' EQUITY:
  Common Stock, $1 par value;
    10,000 shares authorized;
    1,000 shares issued and outstanding      $  1,000
  Additional Paid-In Capital                    9,000
  Retained Earnings                           490,000
                                          ──────────
  Total Stockholders' Equity                $500,000
```

---

## Equity Considerations for Bonding

### What Sureties Look At

| Factor | Surety Perspective |
|--------|-------------------|
| **Total Equity** | Base for bonding capacity |
| **Retained Earnings Trend** | Growing = good; Declining = concern |
| **Distributions** | Excessive distributions reduce capacity |
| **Debt-to-Equity Ratio** | Lower is better |
| **Working Capital** | Must support backlog |

---

### Equity "Rules of Thumb" for Bonding

| Metric | Typical Requirement |
|--------|-------------------|
| Single Job Limit | About 10× **adjusted** working capital |
| Aggregate Program | About 10-20× adjusted working capital, also tested at about 10× equity; the **lesser** governs |
| Debt-to-Equity | < 3:1 |
| Working Capital | 5-10% of backlog |

These are rules of thumb, not standards. Each surety sets its own limits. "Adjusted" means after the surety removes items it doubts, such as old receivables, related-party notes, prepaids, inventory, and unsupported underbillings. Sources: [UHY](https://uhy-us.com/insights/news/2026/august/a-contractor-s-guide-to-increasing-bonding-capacity), [Procore](https://www.procore.com/library/bonding-capacity).

**Example:**
- Stockholders' Equity: $1,000,000
- Adjusted Working Capital: $800,000
- Single Job Limit: ~$8,000,000
- Aggregate Program: $8,000,000-$16,000,000 on working capital, capped near $10,000,000 by equity

---

### Impact of Distributions on Bonding

**Scenario:**
```
Beginning Equity          $1,000,000
Net Income                   300,000
Distributions               (400,000)
                          ───────────
Ending Equity             $  900,000
```

**Problem:**
- Equity DECREASED despite profitable year
- Bonding capacity REDUCED
- Surety may have concerns

**Better Approach:**
- Retain more earnings
- Limit distributions to tax liability needs
- Build equity for bonding capacity

---

## Summary: Equity Key Points

| Topic | Key Takeaway |
|-------|--------------|
| Entity Type | Determines equity presentation |
| Common Stock | Usually minimal amount |
| Retained Earnings | Key driver of bonding capacity |
| Distributions | Must balance tax needs vs. bonding |
| Treasury Stock | Contra-equity account |
| S Corp Issues | Reasonable salary requirement |

---

## Complete Balance Sheet Example

*This sample is a C corporation (it shows deferred taxes) with no leases over 12 months. Retention is shown as a receivable, which assumes only the passage of time is left before payment; retention that depends on completion or acceptance belongs in the net contract asset or liability.*

```
═══════════════════════════════════════════════════════════════════════════
                    ABC CONSTRUCTION, INC.
                      BALANCE SHEET
                    December 31, 2026
═══════════════════════════════════════════════════════════════════════════

ASSETS
───────────────────────────────────────────────────────────────────────────
CURRENT ASSETS:
  Cash and Cash Equivalents                                    $   425,000
  Contract Receivables, net of allowance of $15,000                875,000
  Retention Receivable                                             225,000
  Costs and Estimated Earnings in Excess of Billings               350,000
  Inventory                                                         45,000
  Prepaid Expenses                                                  65,000
                                                               ───────────
    TOTAL CURRENT ASSETS                                         1,985,000

PROPERTY AND EQUIPMENT:
  Land                                                             150,000
  Buildings                                                        400,000
  Construction Equipment                                         1,200,000
  Vehicles                                                         350,000
  Office Equipment                                                  50,000
                                                               ───────────
                                                                 2,150,000
  Less: Accumulated Depreciation                                  (850,000)
                                                               ───────────
    NET PROPERTY AND EQUIPMENT                                   1,300,000

OTHER ASSETS:
  Cash Value of Life Insurance                                      75,000
  Deposits                                                          15,000
                                                               ───────────
    TOTAL OTHER ASSETS                                              90,000
                                                               ───────────
    TOTAL ASSETS                                               $ 3,375,000
                                                               ═══════════

LIABILITIES AND STOCKHOLDERS' EQUITY
───────────────────────────────────────────────────────────────────────────
CURRENT LIABILITIES:
  Accounts Payable - Trade                                     $   625,000
  Accounts Payable - Retention                                      85,000
  Billings in Excess of Costs and Estimated Earnings               275,000
  Accrued Expenses                                                  45,000
  Accrued Payroll and Related Taxes                                 95,000
  Current Portion of Long-Term Debt                                125,000
  Line of Credit                                                   200,000
                                                               ───────────
    TOTAL CURRENT LIABILITIES                                    1,450,000

LONG-TERM LIABILITIES:
  Notes Payable, less current portion                              475,000
  Due to Shareholder                                               100,000
  Deferred Income Taxes                                             50,000
                                                               ───────────
    TOTAL LONG-TERM LIABILITIES                                    625,000
                                                               ───────────
    TOTAL LIABILITIES                                            2,075,000

STOCKHOLDERS' EQUITY:
  Common Stock, $1 par value;
    100,000 shares authorized;
    10,000 shares issued and outstanding                            10,000
  Additional Paid-In Capital                                        90,000
  Retained Earnings                                              1,200,000
                                                               ───────────
    TOTAL STOCKHOLDERS' EQUITY                                   1,300,000
                                                               ───────────
    TOTAL LIABILITIES AND STOCKHOLDERS' EQUITY                 $ 3,375,000
                                                               ═══════════
```

---

## Next Section: [03 - Income Statement Line Items](../../03-Income-Statement-Line-Items/)
