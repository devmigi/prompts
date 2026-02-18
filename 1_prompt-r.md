# Detailed Car Insurance Use Case - Complete Financial Flow

## Use Case Overview
**Product**: Comprehensive Car Insurance  
**Insurer**: ABC Insurance Company  
**Reinsurer**: XYZ Re (40% quota share treaty)  
**Distribution**: Through agents with commission structure

---

## Policy Structure

### Policy Details
```json
{
  "policy_number": "MTR/2026/000123",
  "customer_id": "CUST-5678",
  "agent_id": "AGT-1001",
  "product": "comprehensive-motor-insurance",
  
  "policy_issue_date": "2026-01-15",
  "policy_start_date": "2026-02-15",
  "policy_end_date": "2029-02-14",
  "total_policy_term": "3 years",
  
  "covers": [
    {
      "cover_id": "ODC-001",
      "cover_name": "Own Damage Cover",
      "sum_insured": 1000000,
      "premium": 25000,
      "term": "3 years",
      "start_date": "2026-02-15",
      "end_date": "2029-02-14"
    },
    {
      "cover_id": "TP-001", 
      "cover_name": "Third Party Liability",
      "sum_insured": 7500000,
      "premium": 2072,
      "term": "1 year",
      "start_date": "2026-02-15",
      "end_date": "2027-02-14"
    },
    {
      "cover_id": "PA-001",
      "cover_name": "Personal Accident - Owner Driver",
      "sum_insured": 1500000,
      "premium": 750,
      "term": "1 year",
      "start_date": "2026-02-15",
      "end_date": "2027-02-14"
    },
    {
      "cover_id": "ZDP-001",
      "cover_name": "Zero Depreciation",
      "sum_insured": 1000000,
      "premium": 3500,
      "term": "3 years",
      "start_date": "2026-02-15",
      "end_date": "2029-02-14"
    }
  ],
  
  "premium_breakup": {
    "basic_premium": 31322,
    "gst_18_percent": 5638,
    "total_premium": 36960,
    "stamp_duty": 150
  },
  
  "payment_received": {
    "amount": 37110,
    "payment_date": "2026-01-15",
    "payment_mode": "credit_card",
    "transaction_id": "PAY-2026-001"
  },
  
  "commission_structure": {
    "agent_commission_rate": 0.15,
    "agent_reward_rate": 0.02
  },
  
  "reinsurance": {
    "type": "quota_share",
    "cession_rate": 0.40
  }
}
```

---

## Industry Practices & IRDAI Guidelines

### Multi-Year Policy Accounting (IRDAI)
1. **Advance Premium Treatment**: Premium for future years treated as "Advance Premium"
2. **Year-wise Recognition**: 
   - Year 1: Recognize GWP for first year only
   - Year 2: On policy anniversary, recognize Year 2 GWP (from Advance to GWP)
   - Year 3: On second anniversary, recognize Year 3 GWP
3. **Earning Pattern**: Premium earns over policy term (straight-line or daily pro-rata)
4. **Unearned Premium Reserve (UPR)**: Portion of premium for unexpired risk period

### Premium Calculation for Multi-Year Covers
**Own Damage Cover (3 years)**: ₹25,000
- Year 1 Premium: ₹10,000 (40%)
- Year 2 Premium: ₹8,500 (34%) - discounted
- Year 3 Premium: ₹6,500 (26%) - further discounted

**Zero Depreciation (3 years)**: ₹3,500
- Year 1: ₹1,400
- Year 2: ₹1,190
- Year 3: ₹910

**Single Year Covers**: Fully allocated to Year 1

---

## Premium Allocation Summary

### Year-wise Premium Breakup
```
YEAR 1 PREMIUM:
- Own Damage: ₹10,000
- Third Party: ₹2,072
- Personal Accident: ₹750
- Zero Depreciation: ₹1,400
- Year 1 Basic Premium: ₹14,222

YEAR 2 PREMIUM (Advance):
- Own Damage: ₹8,500
- Zero Depreciation: ₹1,190
- Year 2 Basic Premium: ₹9,690

YEAR 3 PREMIUM (Advance):
- Own Damage: ₹6,500
- Zero Depreciation: ₹910
- Year 3 Basic Premium: ₹7,410

TOTAL BASIC PREMIUM: ₹31,322
GST @ 18%: ₹5,638
STAMP DUTY: ₹150
TOTAL PAYABLE: ₹37,110
```

---

## Chart of Accounts

```
ASSETS:
├── Cash & Bank (1000)
│   └── Bank - Premium Collection (1001)
├── Reinsurance Receivables (1100)
│   ├── RI Ceded Premium Receivable (1101)
│   └── RI Unearned Premium Receivable (1102)

LIABILITIES:
├── Customer Advance (2000)
├── Advance Premium Reserve (2100)
│   ├── Year 2 Advance Premium (2101)
│   └── Year 3 Advance Premium (2102)
├── Unearned Premium Reserve (2200)
│   ├── Company UPR (2201)
│   └── RI UPR (2202)
├── Tax Payables (2300)
│   ├── GST Payable (2301)
│   └── Stamp Duty Payable (2302)
├── Agent Commission Payable (2400)
├── Agent Reward Payable (2401)
├── Reinsurance Premium Payable (2500)

EQUITY:
├── Retained Earnings (3000)

REVENUE:
├── Gross Written Premium (4000)
│   ├── Year 1 GWP (4001)
│   ├── Year 2 GWP (4002)
│   └── Year 3 GWP (4003)
├── Premium Earned - Company (4100)
├── Premium Earned - RI Recovery (4101)

EXPENSES:
├── Commission Expense (5000)
├── Reward Expense (5001)
├── RI Premium Ceded (5100)
├── Stamp Duty Expense (5200)
├── Premium Unearned - Company (5300)
├── Premium Unearned - RI (5301)
```

---

## Money Flow Configurations

### Flow 1: Policy Issuance - Payment Collection
```yaml
flow_id: "MTR-F001-payment-collection"
trigger_event: "POLICY_ISSUED"
execution_time: "IMMEDIATE"

entries:
  - sequence: 1
    description: "Receive total premium including GST and stamp duty"
    debit:
      account: "1001 - Bank Premium Collection"
      amount: "{{total_premium + gst + stamp_duty}}"
    credit:
      account: "2000 - Customer Advance"
      amount: "{{total_premium + gst + stamp_duty}}"
```

**Ledger Entry (2026-01-15)**:
```
Entry Date: 2026-01-15
Effective Date: 2026-01-15

DR: Bank - Premium Collection (1001)         ₹37,110
CR: Customer Advance (2000)                  ₹37,110
Description: Premium received for policy MTR/2026/000123
```

---

### Flow 2: Advance Premium Recognition (on issue)
```yaml
flow_id: "MTR-F002-advance-premium-allocation"
trigger_event: "POLICY_ISSUED"
execution_time: "IMMEDIATE"
condition: "policy_term > 1 year"

entries:
  - sequence: 1
    description: "Recognize Year 1 GWP"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{year1_basic_premium}}"
    credit:
      account: "4001 - Year 1 GWP"
      amount: "{{year1_basic_premium}}"
      
  - sequence: 2
    description: "Move Year 2 premium to advance reserve"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{year2_basic_premium}}"
    credit:
      account: "2101 - Year 2 Advance Premium"
      amount: "{{year2_basic_premium}}"
      
  - sequence: 3
    description: "Move Year 3 premium to advance reserve"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{year3_basic_premium}}"
    credit:
      account: "2102 - Year 3 Advance Premium"
      amount: "{{year3_basic_premium}}"
      
  - sequence: 4
    description: "Recognize GST liability"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{gst_amount}}"
    credit:
      account: "2301 - GST Payable"
      amount: "{{gst_amount}}"
      
  - sequence: 5
    description: "Recognize stamp duty liability"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{stamp_duty}}"
    credit:
      account: "2302 - Stamp Duty Payable"
      amount: "{{stamp_duty}}"
```

**Ledger Entries (2026-01-15)**:
```
DR: Customer Advance (2000)                  ₹14,222
CR: Year 1 GWP (4001)                        ₹14,222
Description: Year 1 GWP recognition

DR: Customer Advance (2000)                  ₹9,690
CR: Year 2 Advance Premium (2101)            ₹9,690
Description: Year 2 advance premium

DR: Customer Advance (2000)                  ₹7,410
CR: Year 3 Advance Premium (2102)            ₹7,410
Description: Year 3 advance premium

DR: Customer Advance (2000)                  ₹5,638
CR: GST Payable (2301)                       ₹5,638
Description: GST @ 18% on total premium

DR: Customer Advance (2000)                  ₹150
CR: Stamp Duty Payable (2302)                ₹150
Description: Stamp duty on policy
```

---

### Flow 3: Reinsurance Premium Cession
```yaml
flow_id: "MTR-F003-ri-premium-cession"
trigger_event: "POLICY_ISSUED"
execution_time: "IMMEDIATE"

entries:
  - sequence: 1
    description: "Cede RI premium (40% of Year 1 GWP)"
    debit:
      account: "5100 - RI Premium Ceded"
      amount: "{{year1_gwp * ri_cession_rate}}"
    credit:
      account: "2500 - RI Premium Payable"
      amount: "{{year1_gwp * ri_cession_rate}}"
```

**Ledger Entry (2026-01-15)**:
```
DR: RI Premium Ceded (5100)                  ₹5,689
CR: RI Premium Payable (2500)                ₹5,689
Description: 40% RI premium ceded (₹14,222 * 40%)
```

---

### Flow 4: Commission & Reward Accrual
```yaml
flow_id: "MTR-F004-commission-accrual"
trigger_event: "POLICY_ISSUED"
execution_time: "IMMEDIATE"

entries:
  - sequence: 1
    description: "Agent commission 15% of Year 1 GWP"
    debit:
      account: "5000 - Commission Expense"
      amount: "{{year1_gwp * commission_rate}}"
    credit:
      account: "2400 - Agent Commission Payable"
      amount: "{{year1_gwp * commission_rate}}"
      
  - sequence: 2
    description: "Agent reward 2% of commission"
    debit:
      account: "5001 - Reward Expense"
      amount: "{{year1_gwp * commission_rate * reward_rate}}"
    credit:
      account: "2401 - Agent Reward Payable"
      amount: "{{year1_gwp * commission_rate * reward_rate}}"
```

**Ledger Entries (2026-01-15)**:
```
DR: Commission Expense (5000)                ₹2,133
CR: Agent Commission Payable (2400)          ₹2,133
Description: 15% commission on ₹14,222 GWP

DR: Reward Expense (5001)                    ₹43
CR: Agent Reward Payable (2401)              ₹43
Description: 2% reward on ₹2,133 commission
```

---

### Flow 5: Stamp Duty Payment
```yaml
flow_id: "MTR-F005-stamp-duty-payment"
trigger_event: "POLICY_ISSUED"
execution_time: "IMMEDIATE"

entries:
  - sequence: 1
    description: "Pay stamp duty immediately"
    debit:
      account: "2302 - Stamp Duty Payable"
      amount: "{{stamp_duty}}"
    credit:
      account: "1001 - Bank Premium Collection"
      amount: "{{stamp_duty}}"
```

**Ledger Entry (2026-01-15)**:
```
DR: Stamp Duty Payable (2302)                ₹150
CR: Bank Premium Collection (1001)           ₹150
Description: Stamp duty payment to government
```

---

### Flow 6: Monthly Premium Earning Schedule
```yaml
flow_id: "MTR-F006-monthly-earning"
trigger_event: "MONTH_END_CLOSE"
execution_time: "SCHEDULED"
schedule: "LAST_DAY_OF_MONTH"
start_date: "2026-02-28"
end_date: "{{policy_end_date}}"
condition: "current_date >= policy_start_date AND current_date <= policy_end_date"

calculation:
  # For Year 1
  year1_monthly_earning: "{{year1_gwp / 12}}"  # ₹14,222 / 12 = ₹1,185.17
  
  # 60% company retention, 40% RI cession
  company_earning: "{{year1_monthly_earning * (1 - ri_cession_rate)}}"
  ri_earning: "{{year1_monthly_earning * ri_cession_rate}}"

entries:
  # Company's earning
  - sequence: 1
    description: "Earn company's portion of premium"
    debit:
      account: "2201 - Company UPR"
      amount: "{{company_earning}}"
    credit:
      account: "4100 - Premium Earned - Company"
      amount: "{{company_earning}}"
      
  # RI earning (reduce RI payable, recognize RI earning recovery)
  - sequence: 2
    description: "Earn RI portion of premium (reduce RI liability)"
    debit:
      account: "2202 - RI UPR"
      amount: "{{ri_earning}}"
    credit:
      account: "4101 - Premium Earned - RI Recovery"
      amount: "{{ri_earning}}"
```

**Initial Unearned Premium Reserve Setup (2026-02-15)**:
```
# Move Year 1 GWP to UPR at policy start
DR: Year 1 GWP (4001)                        ₹14,222
CR: Company UPR (2201)                       ₹8,533  (60%)
CR: RI UPR (2202)                            ₹5,689  (40%)
Description: Setup unearned premium reserve for Year 1
```

---

## Month-by-Month Financial Journey

### MONTH 1: January 2026 (Issue Month - Advance Period)

**Date: 2026-01-15 (Policy Issued)**

**Complete Ledger Entries**:
```
Transaction ID: TXN-2026-001-A
Entry Date: 2026-01-15

1. Payment Collection
   DR: Bank - Premium Collection (1001)      ₹37,110
   CR: Customer Advance (2000)               ₹37,110

2. Year 1 GWP Recognition
   DR: Customer Advance (2000)               ₹14,222
   CR: Year 1 GWP (4001)                     ₹14,222

3. Year 2 Advance Premium
   DR: Customer Advance (2000)               ₹9,690
   CR: Year 2 Advance Premium (2101)         ₹9,690

4. Year 3 Advance Premium
   DR: Customer Advance (2000)               ₹7,410
   CR: Year 3 Advance Premium (2102)         ₹7,410

5. GST Liability
   DR: Customer Advance (2000)               ₹5,638
   CR: GST Payable (2301)                    ₹5,638

6. Stamp Duty Liability
   DR: Customer Advance (2000)               ₹150
   CR: Stamp Duty Payable (2302)             ₹150

7. Stamp Duty Payment
   DR: Stamp Duty Payable (2302)             ₹150
   CR: Bank Premium Collection (1001)        ₹150

8. RI Premium Cession
   DR: RI Premium Ceded (5100)               ₹5,689
   CR: RI Premium Payable (2500)             ₹5,689

9. Agent Commission
   DR: Commission Expense (5000)             ₹2,133
   CR: Agent Commission Payable (2400)       ₹2,133

10. Agent Reward
    DR: Reward Expense (5001)                ₹43
    CR: Agent Reward Payable (2401)          ₹43
```

**Account Balances as of 2026-01-31**:
```
ASSETS:
Bank - Premium Collection: ₹36,960 (₹37,110 - ₹150)

LIABILITIES:
Customer Advance: ₹0 (fully allocated)
Year 2 Advance Premium: ₹9,690
Year 3 Advance Premium: ₹7,410
GST Payable: ₹5,638
Agent Commission Payable: ₹2,133
Agent Reward Payable: ₹43
RI Premium Payable: ₹5,689

REVENUE:
Year 1 GWP: ₹14,222

EXPENSE:
RI Premium Ceded: ₹5,689
Commission Expense: ₹2,133
Reward Expense: ₹43
Stamp Duty Expense: ₹150 (recognized immediately)
```

**JANUARY 2026 REPORT**:
```
═══════════════════════════════════════════════════════════
POLICY REGISTER REPORT - JANUARY 2026
═══════════════════════════════════════════════════════════

Policy Number: MTR/2026/000123
Issue Date: 2026-01-15
Start Date: 2026-02-15 (Advance period)
Status: ISSUED - ADVANCE

PREMIUM BREAKDOWN:
Year 1 Basic Premium:              ₹14,222
Year 2 Advance Premium:            ₹9,690
Year 3 Advance Premium:            ₹7,410
                                   -------
Total Basic Premium:               ₹31,322
GST @ 18%:                         ₹5,638
Stamp Duty:                        ₹150
                                   -------
TOTAL PREMIUM COLLECTED:           ₹37,110

GROSS WRITTEN PREMIUM (GWP):
Year 1 GWP Recognized:             ₹14,222
Future Years (Advance):            ₹17,100

NET WRITTEN PREMIUM (NWP):
Year 1 GWP:                        ₹14,222
Less: RI Premium Ceded (40%):      ₹5,689
                                   -------
Year 1 NWP:                        ₹8,533

EARNING STATUS:
Policy not yet started (Start date: 2026-02-15)
Earned Premium - Company:          ₹0
Earned Premium - RI:               ₹0
Unearned Premium - Company:        ₹0 (will be ₹8,533 from Feb)
Unearned Premium - RI:             ₹0 (will be ₹5,689 from Feb)

COMMISSION:
Agent Commission (15%):            ₹2,133
Agent Reward (2%):                 ₹43
                                   -------
Total Commission & Reward:         ₹2,176

TAX & REGULATORY:
GST Collected:                     ₹5,638
Stamp Duty Paid:                   ₹150
═══════════════════════════════════════════════════════════
```

---

### MONTH 2: February 2026 (Policy Start Month)

**Date: 2026-02-15 (Policy Start - Setup UPR)**

**Ledger Entries**:
```
Transaction ID: TXN-2026-002
Entry Date: 2026-02-15

Setup Unearned Premium Reserve:
DR: Year 1 GWP (4001)                        ₹14,222
CR: Company UPR (2201)                       ₹8,533  (60%)
CR: RI UPR (2202)                            ₹5,689  (40%)
Description: Transfer Year 1 GWP to UPR at policy inception
```

**Date: 2026-02-28 (Month End - Earning)**

Days in February policy active: 14 days (Feb 15-28)
February earning = ₹14,222 × (14/365) = ₹545.49

**Ledger Entries**:
```
Transaction ID: TXN-2026-003
Entry Date: 2026-02-28

1. Company Earning
   DR: Company UPR (2201)                    ₹327.29  (60% of ₹545.49)
   CR: Premium Earned - Company (4100)       ₹327.29

2. RI Earning
   DR: RI UPR (2202)                         ₹218.20  (40% of ₹545.49)
   CR: Premium Earned - RI Recovery (4101)   ₹218.20
```

**Account Balances as of 2026-02-28**:
```
ASSETS:
Bank - Premium Collection: ₹36,960

LIABILITIES:
Year 2 Advance Premium: ₹9,690
Year 3 Advance Premium: ₹7,410
Company UPR: ₹8,205.71 (₹8,533 - ₹327.29)
RI UPR: ₹5,470.80 (₹5,689 - ₹218.20)
GST Payable: ₹5,638
Agent Commission Payable: ₹2,133
Agent Reward Payable: ₹43
RI Premium Payable: ₹5,689

REVENUE:
Year 1 GWP: ₹0 (transferred to UPR)
Premium Earned - Company: ₹327.29
Premium Earned - RI Recovery: ₹218.20

EXPENSE:
RI Premium Ceded: ₹5,689
Commission Expense: ₹2,133
Reward Expense: ₹43
```

**FEBRUARY 2026 REPORT**:
```
═══════════════════════════════════════════════════════════
MONTHLY FINANCIAL REPORT - FEBRUARY 2026
═══════════════════════════════════════════════════════════

Policy Number: MTR/2026/000123
Policy Period: 2026-02-15 to 2029-02-14
Month: February 2026
Status: ACTIVE (Days active: 14)

GROSS WRITTEN PREMIUM (GWP):
Current Month GWP:                 ₹0 (already recognized in Jan)
Year-to-Date GWP:                  ₹14,222

PREMIUM EARNING - CURRENT MONTH:
Days Earned: 14 out of 365 days (Year 1)
Total Earned:                      ₹545.49
  - Company Earned (60%):          ₹327.29
  - RI Earned (40%):               ₹218.20

UNEARNED PREMIUM RESERVE (as of Feb 28):
Company UPR:                       ₹8,205.71
RI UPR:                            ₹5,470.80
                                   ----------
Total UPR:                         ₹13,676.51

ADVANCE PREMIUM (Future Years):
Year 2 Advance:                    ₹9,690
Year 3 Advance:                    ₹7,410
                                   -------
Total Advance Premium:             ₹17,100

YEAR-TO-DATE EARNING:
Company Earned (YTD):              ₹327.29
RI Earned (YTD):                   ₹218.20
Total Earned (YTD):                ₹545.49

REINSURANCE POSITION:
RI Premium Ceded:                  ₹5,689
RI Premium Earned:                 ₹218.20
RI Unearned Premium:               ₹5,470.80

COMMISSION STATUS:
Commission Payable:                ₹2,133
Reward Payable:                    ₹43

TAX POSITION:
GST Payable:                       ₹5,638
Stamp Duty Paid:                   ₹150
═══════════════════════════════════════════════════════════
```

---

### MONTH 3-13: March 2026 - February 2027 (Regular Monthly Earning)

**Monthly Earning Calculation**:
- Full month earning = ₹14,222 ÷ 12 = ₹1,185.17/month
- Company portion (60%) = ₹711.10/month
- RI portion (40%) = ₹474.07/month

**Sample Month: March 2026 (2026-03-31)**

```
Transaction ID: TXN-2026-004
Entry Date: 2026-03-31

1. Company Earning
   DR: Company UPR (2201)                    ₹711.10
   CR: Premium Earned - Company (4100)       ₹711.10

2. RI Earning
   DR: RI UPR (2202)                         ₹474.07
   CR: Premium Earned - RI Recovery (4101)   ₹474.07
```

**MARCH 2026 REPORT**:
```
═══════════════════════════════════════════════════════════
MONTHLY FINANCIAL REPORT - MARCH 2026
═══════════════════════════════════════════════════════════

PREMIUM EARNING - CURRENT MONTH:
Days Earned: 31 days (Full month)
Total Earned:                      ₹1,185.17
  - Company Earned (60%):          ₹711.10
  - RI Earned (40%):               ₹474.07

UNEARNED PREMIUM RESERVE (as of Mar 31):
Company UPR:                       ₹7,494.61
RI UPR:                            ₹4,996.73
                                   ----------
Total UPR:                         ₹12,491.34

YEAR-TO-DATE EARNING (Jan-Mar):
Company Earned (YTD):              ₹1,038.39
RI Earned (YTD):                   ₹692.27
Total Earned (YTD):                ₹1,730.66

ADVANCE PREMIUM (Future Years):
Year 2 Advance:                    ₹9,690
Year 3 Advance:                    ₹7,410
Total Advance Premium:             ₹17,100
═══════════════════════════════════════════════════════════
```

**This pattern continues monthly until February 2027...**

---

### MONTH 14: February 2027 (Year 1 Complete, Year 2 Recognition)

**Date: 2027-02-14 (End of Year 1)**

After 12 full months, entire Year 1 premium should be earned:
- Total Year 1 earning: ₹14,222
- Company earned: ₹8,533
- RI earned: ₹5,689
- Both UPR accounts should be ₹0

**Date: 2027-02-15 (Start of Year 2 - IRDAI Recognition)**

Per IRDAI guidelines, Year 2 premium now recognized as GWP:

```
Transaction ID: TXN-2027-001
Entry Date: 2027-02-15

Move Year 2 Advance to GWP:
DR: Year 2 Advance Premium (2101)            ₹9,690
CR: Year 2 GWP (4002)                        ₹9,690
Description: Recognize Year 2 GWP per IRDAI multi-year guidelines

Setup Year 2 UPR:
DR: Year 2 GWP (4002)                        ₹9,690
CR: Company UPR (2201)                       ₹5,814  (60%)
CR: RI UPR (2202)                            ₹3,876  (40%)
Description: Setup UPR for Year 2

Cede Year 2 RI Premium:
DR: RI Premium Ceded (5100)                  ₹3,876
CR: RI Premium Payable (2500)                ₹3,876
Description: 40% RI cession on Year 2 GWP

Year 2 Commission:
DR: Commission Expense (5000)                ₹1,454
CR: Agent Commission Payable (2400)          ₹1,454
Description: 15% commission on Year 2 GWP

Year 2 Reward:
DR: Reward Expense (5001)                    ₹29
CR: Agent Reward Payable (2401)              ₹29
Description: 2% reward on Year 2 commission
```

**FEBRUARY 2027 REPORT**:
```
═══════════════════════════════════════════════════════════
ANNUAL TRANSITION REPORT - FEBRUARY 2027
═══════════════════════════════════════════════════════════

Policy Number: MTR/2026/000123
Event: Year 1 Completion & Year 2 Recognition
Date: 2027-02-15

YEAR 1 COMPLETION SUMMARY:
Year 1 GWP:                        ₹14,222
Total Earned:                      ₹14,222
  - Company Earned:                ₹8,533
  - RI Earned:                     ₹5,689
Unearned Premium:                  ₹0

YEAR 2 RECOGNITION:
Year 2 GWP Recognized:             ₹9,690
(Moved from Advance Premium)

RI Premium Ceded (40%):            ₹3,876
Net Written Premium (60%):         ₹5,814

NEW UNEARNED PREMIUM RESERVE:
Company UPR:                       ₹5,814
RI UPR:                            ₹3,876
Total UPR:                         ₹9,690

COMMISSION - YEAR 2:
Agent Commission (15%):            ₹1,454
Agent Reward (2%):                 ₹29
Total:                             ₹1,483

ADVANCE PREMIUM REMAINING:
Year 3 Advance:                    ₹7,410
(To be recognized on 2028-02-15)

CUMULATIVE POSITION (2 Years):
Total GWP Recognized:              ₹23,912 (Year 1 + Year 2)
Total Commission Paid:             ₹3,616
Total RI Ceded:                    ₹9,565
═══════════════════════════════════════════════════════════
```

**Year 2 monthly earning continues at**: ₹9,690 ÷ 12 = ₹807.50/month
- Company: ₹484.50
- RI: ₹323.00

---

### MONTH 26: February 2028 (Year 2 Complete, Year 3 Recognition)

**Date: 2028-02-15 (Start of Year 3)**

```
Transaction ID: TXN-2028-001
Entry Date: 2028-02-15

Move Year 3 Advance to GWP:
DR: Year 3 Advance Premium (2102)            ₹7,410
CR: Year 3 GWP (4003)                        ₹7,410

Setup Year 3 UPR:
DR: Year 3 GWP (4003)                        ₹7,410
CR: Company UPR (2201)                       ₹4,446  (60%)
CR: RI UPR (2202)                            ₹2,964  (40%)

Cede Year 3 RI Premium:
DR: RI Premium Ceded (5100)                  ₹2,964
CR: RI Premium Payable (2500)                ₹2,964

Year 3 Commission:
DR: Commission Expense (5000)                ₹1,112
CR: Agent Commission Payable (2400)          ₹1,112

Year 3 Reward:
DR: Reward Expense (5001)                    ₹22
CR: Agent Reward Payable (2401)              ₹22
```

**Year 3 monthly earning**: ₹7,410 ÷ 12 = ₹617.50/month
- Company: ₹370.50
- RI: ₹247.00

---

## CANCELLATION SCENARIO

### Policy Cancellation with Partial Refund

**Scenario Details**:
- Cancellation Date: 2026-08-20
- Policy active from: 2026-02-15 to 2026-08-20 (186 days)
- Remaining days in Year 1: 179 days
- Refund calculation: Short-rate basis (90% of pro-rata)

**Calculations**:
```
Year 1 Premium: ₹14,222
Days elapsed: 186 days
Days remaining: 179 days

Pro-rata refund for remaining period:
= ₹14,222 × (179/365) = ₹6,971.71

Short-rate refund (90% of pro-rata):
= ₹6,971.71 × 0.90 = ₹6,274.54

Less: Year 2 & 3 cancellation (100% refund):
Year 2 Advance: ₹9,690
Year 3 Advance: ₹7,410

Total Refund Amount: ₹23,374.54
GST reversal @ 18%: ₹4,207.42
Total Refund Including GST: ₹27,581.96
```

**Cancellation Event**:
```json
{
  "event_type": "POLICY_CANCELLED",
  "policy_number": "MTR/2026/000123",
  "cancellation_date": "2026-08-20",
  "cancellation_reason": "Customer request",
  "refund_details": {
    "year1_refund": 6274.54,
    "year2_refund": 9690.00,
    "year3_refund": 7410.00,
    "total_premium_refund": 23374.54,
    "gst_refund": 4207.42,
    "total_refund": 27581.96,
    "refund_mode": "bank_transfer"
  },
  "earned_period": {
    "start_date": "2026-02-15",
    "end_date": "2026-08-20",
    "days": 186
  }
}
```

---

### Flow 7: Cancellation Processing

```yaml
flow_id: "MTR-F007-policy-cancellation"
trigger_event: "POLICY_CANCELLED"
execution_time: "IMMEDIATE"

entries:
  # Stop all future earning schedules
  - sequence: 1
    action: "CANCEL_SCHEDULED_FLOWS"
    flows_to_cancel: ["MTR-F006-monthly-earning"]
    
  # Accelerate remaining earning to cancellation date
  - sequence: 2
    description: "Earn all premium up to cancellation date"
    calculation:
      days_to_earn: "days_from_last_earning_to_cancellation"
      amount_to_earn: "{{remaining_upr / remaining_days_in_year * days_to_earn}}"
    
    debit:
      account: "2201 - Company UPR"
      amount: "{{amount_to_earn * 0.60}}"
    credit:
      account: "4100 - Premium Earned - Company"
      amount: "{{amount_to_earn * 0.60}}"
      
  - sequence: 3
    debit:
      account: "2202 - RI UPR"
      amount: "{{amount_to_earn * 0.40}}"
    credit:
      account: "4101 - Premium Earned - RI Recovery"
      amount: "{{amount_to_earn * 0.40}}"
  
  # Reverse unearned portion of Year 1
  - sequence: 4
    description: "Reverse remaining Year 1 UPR (unearned portion to refund)"
    debit:
      account: "4100 - Premium Earned - Company"
      amount: "{{year1_refund * 0.60}}"
    credit:
      account: "2201 - Company UPR"
      amount: "{{year1_refund * 0.60}}"
      
  - sequence: 5
    debit:
      account: "4101 - Premium Earned - RI Recovery"
      amount: "{{year1_refund * 0.40}}"
    credit:
      account: "2202 - RI UPR"
      amount: "{{year1_refund * 0.40}}"
  
  # Release advance premiums for Year 2 & 3
  - sequence: 6
    description: "Reverse Year 2 advance premium"
    debit:
      account: "4002 - Year 2 GWP"  # If already recognized, else from 2101
      amount: "{{year2_premium}}"
    credit:
      account: "2000 - Customer Advance"
      amount: "{{year2_premium}}"
      
  - sequence: 7
    description: "Reverse Year 3 advance premium"
    debit:
      account: "2102 - Year 3 Advance Premium"
      amount: "{{year3_premium}}"
    credit:
      account: "2000 - Customer Advance"
      amount: "{{year3_premium}}"
  
  # Reverse GST on refunded premium
  - sequence: 8
    description: "Reverse GST on refunded premium"
    debit:
      account: "2301 - GST Payable"
      amount: "{{total_premium_refund * 0.18}}"
    credit:
      account: "2000 - Customer Advance"
      amount: "{{total_premium_refund * 0.18}}"
  
  # Process refund payment
  - sequence: 9
    description: "Refund to customer"
    debit:
      account: "2000 - Customer Advance"
      amount: "{{total_refund_including_gst}}"
    credit:
      account: "1001 - Bank Premium Collection"
      amount: "{{total_refund_including_gst}}"
      
  # Reverse proportionate commission (if applicable)
  - sequence: 10
    description: "Reverse commission on refunded premium"
    condition: "commission_reversal_applicable"
    debit:
      account: "2400 - Agent Commission Payable"
      amount: "{{refund_premium * commission_rate}}"
    credit:
      account: "5000 - Commission Expense"
      amount: "{{refund_premium * commission_rate}}"
```

---

### Detailed Cancellation Ledger Entries

**Date: 2026-08-20**

Assume last earning was done on 2026-07-31. Need to earn for Aug 1-20 (20 days):

```
Transaction ID: TXN-2026-CXL-001
Entry Date: 2026-08-20
Description: Policy MTR/2026/000123 cancellation processing

Step 1: Earn for Aug 1-20 (20 days)
Earning amount = ₹14,222 × (20/365) = ₹779.40
Company portion = ₹467.64
RI portion = ₹311.76

DR: Company UPR (2201)                       ₹467.64
CR: Premium Earned - Company (4100)          ₹467.64

DR: RI UPR (2202)                            ₹311.76
CR: Premium Earned - RI Recovery (4101)      ₹311.76

Step 2: Reverse Year 1 unearned premium (refund portion)
Year 1 refund: ₹6,274.54
Company portion: ₹3,764.72
RI portion: ₹2,509.82

DR: Premium Earned - Company (4100)          ₹3,764.72
CR: Company UPR (2201)                       ₹3,764.72

DR: Premium Earned - RI Recovery (4101)      ₹2,509.82
CR: RI UPR (2202)                            ₹2,509.82

Step 3: Close remaining UPR to Customer Advance
At this point UPR = unearned premium being refunded

DR: Company UPR (2201)                       ₹3,764.72
DR: RI UPR (2202)                            ₹2,509.82
CR: Customer Advance (2000)                  ₹6,274.54

Step 4: Release Year 2 Advance
DR: Year 2 Advance Premium (2101)            ₹9,690
CR: Customer Advance (2000)                  ₹9,690

Step 5: Release Year 3 Advance
DR: Year 3 Advance Premium (2102)            ₹7,410
CR: Customer Advance (2000)                  ₹7,410

Step 6: Reverse GST
DR: GST Payable (2301)                       ₹4,207.42
CR: Customer Advance (2000)                  ₹4,207.42

Step 7: Process Refund
DR: Customer Advance (2000)                  ₹27,581.96
CR: Bank - Premium Collection (1001)         ₹27,581.96

Step 8: Reverse Commission (on refunded Year 1 portion)
Commission to reverse = ₹6,274.54 × 15% = ₹941.18
Reward to reverse = ₹941.18 × 2% = ₹18.82

DR: Agent Commission Payable (2400)          ₹941.18
CR: Commission Expense (5000)                ₹941.18

DR: Agent Reward Payable (2401)              ₹18.82
CR: Reward Expense (5001)                    ₹18.82

Step 9: Reverse RI Premium (on refunded portion)
RI premium to reverse = ₹6,274.54 × 40% = ₹2,509.82

DR: RI Premium Payable (2500)                ₹2,509.82
CR: RI Premium Ceded (5100)                  ₹2,509.82
```

---

### AUGUST 2026 CANCELLATION REPORT

```
═══════════════════════════════════════════════════════════
POLICY CANCELLATION REPORT - AUGUST 2026
═══════════════════════════════════════════════════════════

Policy Number: MTR/2026/000123
Cancellation Date: 2026-08-20
Cancellation Reason: Customer request
Status: CANCELLED

POLICY ACTIVE PERIOD:
Start Date: 2026-02-15
End Date: 2026-08-20
Days Active: 186 days (51% of Year 1)

EARNED PREMIUM (Feb 15 - Aug 20):
Total Earned: ₹7,226.60 (51% of ₹14,222)
  - Company Earned: ₹4,335.96
  - RI Earned: ₹2,890.64

REFUND CALCULATION:
Year 1 Premium: ₹14,222
Less: Earned (186 days): ₹7,226.60
Pro-rata Refund (179 days): ₹6,995.40
Short-rate Refund (90%): ₹6,274.54

Year 2 Advance (Full): ₹9,690
Year 3 Advance (Full): ₹7,410
                        ---------
Total Premium Refund: ₹23,374.54
GST Reversal @ 18%: ₹4,207.42
                    ---------
TOTAL REFUND: ₹27,581.96

COMMISSION IMPACT:
Original Commission: ₹2,133 (on ₹14,222)
Commission Reversed: ₹941.18 (on ₹6,274.54 refund)
Net Commission Retained: ₹1,191.82 (on earned ₹7,947.46)

Original Reward: ₹43
Reward Reversed: ₹18.82
Net Reward Retained: ₹24.18

REINSURANCE IMPACT:
Original RI Ceded: ₹5,689
RI Premium Reversed: ₹2,509.82 (on refunded portion)
Net RI Premium: ₹3,179.18

RI Earned: ₹2,890.64
RI Unearned Reversed: ₹2,509.82

FINANCIAL IMPACT SUMMARY:
Premium Collected: ₹37,110
Less: Refund Paid: ₹27,581.96
Net Premium Retained: ₹9,528.04

Earned Premium: ₹7,226.60
Less: RI Ceded (net): ₹3,179.18
Less: Commission (net): ₹1,191.82
Less: Reward (net): ₹24.18
Less: Stamp Duty: ₹150
Less: GST (net): ₹1,430.58
                 ---------
Net Revenue to Company: ₹1,250.84

ACCOUNT BALANCES POST-CANCELLATION:
All UPR Accounts: ₹0
All Advance Premium Accounts: ₹0
Customer Advance: ₹0
Bank Balance Impact: -₹27,581.96

POLICY STATUS: CANCELLED - ALL SCHEDULES STOPPED
═══════════════════════════════════════════════════════════
```

---

## Summary Tables

### Complete Premium Journey (Normal Scenario - Full Term)

| Period | Event | Year 1 GWP | Year 2 GWP | Year 3 GWP | Advance Premium | Company Earned | RI Earned | Company UPR | RI UPR |
|--------|-------|------------|------------|------------|-----------------|----------------|-----------|-------------|--------|
| Jan 2026 | Issue | ₹14,222 | - | - | ₹17,100 | ₹0 | ₹0 | ₹0 | ₹0 |
| Feb 2026 | Start | - | - | - | ₹17,100 | ₹327 | ₹218 | ₹8,206 | ₹5,471 |
| Mar-Feb 2027 | Monthly | - | - | - | ₹17,100 | ₹711/mo | ₹474/mo | Decreasing | Decreasing |
| Feb 2027 | Y2 Start | - | ₹9,690 | - | ₹7,410 | - | - | ₹5,814 | ₹3,876 |
| Mar-Feb 2028 | Monthly | - | - | - | ₹7,410 | ₹485/mo | ₹323/mo | Decreasing | Decreasing |
| Feb 2028 | Y3 Start | - | - | ₹7,410 | ₹0 | - | - | ₹4,446 | ₹2,964 |
| Mar-Feb 2029 | Monthly | - | - | - | ₹0 | ₹371/mo | ₹247/mo | Decreasing | Decreasing |
| Feb 2029 | End | - | - | - | ₹0 | - | - | ₹0 | ₹0 |

### Key Regulatory Reports

**IRDAI Format Revenue Account (Simplified)**

```
REVENUE ACCOUNT FOR THE YEAR ENDED 2026-12-31

PREMIUMS EARNED (NET):
Gross Written Premium:                      ₹14,222
Less: Premium ceded to reinsurers:          ₹5,689
Net Written Premium:                        ₹8,533
Adjustment for change in UPR:               (₹2,356)  # 10 months earned
Net Premium Earned:                         ₹6,177

COMMISSION:
Commission paid:                            ₹2,133
Reward paid:                                ₹43
Less: Commission on RI ceded:               -
Net Commission:                             ₹2,176

OPERATING EXPENSES:
Stamp Duty:                                 ₹150
```

This comprehensive example demonstrates how a multi-year, multi-cover car insurance policy flows through the financial system from issuance through normal earning cycles, year transitions, and cancellation scenarios, all automated through configured money flows creating proper double-entry ledger entries.