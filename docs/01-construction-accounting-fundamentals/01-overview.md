# Construction Accounting Overview

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer-1).*

## Introduction

Construction accounting is a specialized form of project accounting that tracks, records, and reports on all financial aspects of construction projects. It differs significantly from standard accounting due to the long-term nature of construction contracts, the complexity of cost estimation, and unique revenue recognition requirements.

## Key Characteristics of Construction Accounting

### 1. Project-Based Accounting
Unlike manufacturing or retail businesses, construction companies organize their accounting around individual projects (jobs). Each project has:
- Unique contract terms
- Separate cost tracking
- Individual profit margins
- Specific timelines

### 2. Long-Term Contracts
Construction contracts often span multiple accounting periods, requiring:
- Revenue recognition over time
- Periodic cost and profit estimation
- Work-in-progress tracking
- Contract asset and liability management

### 3. Complex Cost Estimation
Accurate cost estimation is critical and includes:
- Direct labor costs
- Materials and supplies
- Equipment costs
- Subcontractor costs
- Overhead allocation
- Contingencies

## Chart of Accounts - Construction Specific

### Asset Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 1100 | Cash - Operating | Primary operating cash account |
| 1110 | Cash - Payroll | Segregated payroll account |
| 1120 | Cash - Restricted | Retainage or bond-related cash |
| 1200 | Accounts Receivable - Progress Billings | Billed amounts pending collection |
| 1210 | Accounts Receivable - Retainage | Withheld amounts (reclassify to contract asset/liability at period end if still conditional) |
| 1290 | Allowance for Credit Losses | Contra-asset (ASC 326) |
| 1300 | Costs in Excess of Billings (Underbillings) | Contract asset |
| 1400 | Inventory - Materials | Construction materials on hand |
| 1500 | Prepaid Expenses | Insurance, bonds, etc. |
| 1600 | Property & Equipment | Fixed assets |
| 1610 | Accumulated Depreciation | Contra-asset |
| 1700 | Right-of-Use Assets | Leases over 12 months (ASC 842) |

### Liability Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 2100 | Accounts Payable - Trade | Vendor payables |
| 2110 | Accounts Payable - Subcontractors | Subcontractor payables |
| 2120 | Accounts Payable - Retainage | Retainage owed to subs |
| 2200 | Billings in Excess of Costs (Overbillings) | Contract liability |
| 2250 | Provision for Losses on Contracts | Expected losses not yet recognized |
| 2300 | Accrued Expenses | Wages, taxes, etc. |
| 2400 | Notes Payable - Short Term | Lines of credit |
| 2500 | Notes Payable - Long Term | Equipment loans, etc. |
| 2600 | Lease Liabilities | Operating and finance leases (ASC 842) |

### Equity Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 3100 | Common Stock / Members' Capital | Equity investment |
| 3200 | Retained Earnings | Accumulated profits |
| 3300 | Current Year Earnings | Net income |

### Revenue Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 4100 | Contract Revenue | Primary revenue from contracts |
| 4200 | Change Order Revenue | Approved change orders |
| 4300 | Claims Revenue | Approved claims |
| 4400 | Other Income | Miscellaneous income |

### Cost of Revenue Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 5100 | Direct Labor | Field labor costs |
| 5200 | Materials | Direct material costs |
| 5300 | Subcontractor Costs | Subcontract expenses |
| 5400 | Equipment Costs | Owned and rented equipment |
| 5500 | Other Direct Costs | Permits, bonds, etc. |

### Overhead Accounts
| Account Number | Account Name | Description |
|----------------|--------------|-------------|
| 6100 | Indirect Labor | Supervision, project management |
| 6200 | Indirect Materials | Small tools, supplies |
| 6300 | Vehicle Expenses | Fleet costs |
| 6400 | Insurance | General liability, workers' comp |
| 6500 | Professional Services | Legal, accounting |
| 6600 | Office Expenses | Rent, utilities, admin |
| 6700 | Depreciation | Equipment depreciation |

**Note:** Several of these accounts hold **indirect contract costs** (field supervision, small tools, workers' comp on field labor, job equipment depreciation). Allocate those to jobs and report them in cost of revenue. Leave only the cost of running the company in G&A.

## Fundamental Accounting Concepts

### Job Costing
Every contract cost must be assigned to a job. General and administrative costs are not. Contract costs include:
- **Direct costs**: Labor, materials, subcontractors, equipment
- **Indirect costs**: Allocated overhead, supervision

### Cost Codes
A systematic cost coding structure enables:
- Detailed cost tracking by category
- Comparison to estimates
- Historical data for future bidding

Example Cost Code Structure:
```
Job Number - Cost Category - Cost Type
1001-01-100: Job 1001, Site Work, Direct Labor
1001-01-200: Job 1001, Site Work, Materials
1001-02-100: Job 1001, Concrete, Direct Labor
```

### Percentage of Completion
The primary method for recognizing revenue over time:
```
% Complete = Costs Incurred to Date / Total Estimated Costs
Revenue Recognized = % Complete × Total Contract Price
```

### Billings vs. Costs
The relationship between billings and costs determines:
- **Underbillings (Asset)**: Costs + Profit > Billings
- **Overbillings (Liability)**: Billings > Costs + Profit

## Financial Statement Presentation

### Balance Sheet Unique Items
1. **Contract Assets (Underbillings)**: Costs and recognized profits exceeding billings
2. **Contract Liabilities (Overbillings)**: Billings exceeding costs and recognized profits
3. **Retainage Receivable**: Amounts withheld by customers
4. **Retainage Payable**: Amounts withheld from subcontractors

### Income Statement Considerations
1. **Gross Profit by Job**: Critical metric for construction
2. **Overhead Allocation**: Indirect contract costs belong in cost of revenue; G&A is shown separately
3. **Equipment Income/Expense**: Internal equipment charges are netted against equipment cost, not reported as revenue

### Required Disclosures
Under ASC 606, construction companies must disclose:
1. Disaggregation of revenue
2. Contract balances
3. Performance obligations
4. Significant judgments
5. Costs to obtain and fulfill contracts (ASC 340-40)

Private companies may leave out some of these, such as remaining performance obligations, but must still give opening and closing contract balances. See [Disclosure Overview](../07-financial-statement-footnotes/01-Disclosure-Overview.md).

## Key Performance Indicators (KPIs)

Targets below are rough illustrations. They vary widely by trade and size; a general contractor's gross margin is usually lower than a specialty trade's.

### Profitability Metrics
| KPI | Formula | Target |
|-----|---------|--------|
| Gross Profit Margin | Gross Profit / Revenue | 15-25% |
| Net Profit Margin | Net Income / Revenue | 3-8% |
| Return on Assets | Net Income / Total Assets | 5-15% |

### Operational Metrics
| KPI | Formula | Significance |
|-----|---------|--------------|
| Backlog | Total Contract Value - Earned Revenue | Work under contract |
| Fade Analysis | Final Margin - Original Margin | Estimating accuracy |
| Over/Under Billings | Net of Assets and Liabilities | Cash flow indicator |

### Liquidity Metrics
| KPI | Formula | Target |
|-----|---------|--------|
| Current Ratio | Current Assets / Current Liabilities | > 1.5 |
| Working Capital | Current Assets - Current Liabilities | Positive |
| Days Sales Outstanding | (A/R / Revenue) × 365 | < 45 days |

## Technology in Construction Accounting

### Essential Software Features
1. **Job Costing**: Detailed cost tracking by job and cost code
2. **Progress Billing**: AIA-style billing documents
3. **WIP Reporting**: Automated work-in-progress schedules
4. **Certified Payroll**: Davis-Bacon compliance reporting
5. **Equipment Management**: Internal equipment tracking

### Common Software Solutions
- Sage 300 Construction and Real Estate
- Trimble Viewpoint Vista/Spectrum
- Foundation Software
- Deltek ComputerEase
- QuickBooks Online Advanced (construction features such as a WIP report were included starting in [August-September 2026](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/)) and QuickBooks Desktop Enterprise. Intuit [stopped selling new Desktop Pro and Premier subscriptions](https://quickbooks.intuit.com/r/whats-new/quickbooks-desktop-stop-sell/) after September 30, 2024

## Regulatory Environment

### Prevailing Wage Laws
- **Federal**: Davis-Bacon Act (federal contracts over $2,000, and many federally funded projects through related acts)
- **State**: Various state prevailing wage laws
- **Requirements**: Certified payroll, apprenticeship ratios

### Contractor Licensing
- State-specific requirements
- Financial statement requirements for licensing
- Bond requirements

### Tax Considerations
- Percentage of completion method for tax (IRC 460): the general rule for long-term contracts
- Completed contract method: a **tax** option for small contractors (average gross receipts for the three prior years at or below $32 million for 2026, [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf)) on contracts expected to finish within two years. It is not a GAAP method under ASC 606
- Look-back interest calculations
- Home construction contracts, and since the 2025 tax law, residential construction contracts more broadly ([Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf))

---

*Next: [Revenue Recognition in Construction](02-revenue-recognition.md)*
