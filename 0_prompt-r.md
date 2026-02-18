# Financial Event-Driven Accounting Platform - Requirements Specification

## 1. Executive Summary

A multi-tenant, event-driven financial accounting platform that transforms business events into financial transactions through configurable money flows, generating ledger entries and enabling comprehensive financial reporting across diverse industries.

## 2. Core Concepts & Architecture

### 2.1 Conceptual Model
```
Business Event → Money Flow Rules → Ledger Entries → Financial Reports
```

**Key Entities:**
- **Business Event**: Domain-specific activity that triggers financial impact (policy issuance, order placement, ride completion)
- **Money Flow**: Configured rule set defining when and how money moves between accounts
- **Ledger**: Immutable record of all financial transactions
- **Account**: Financial entity that holds balances (customer accounts, revenue accounts, liability accounts, partner wallets)
- **Report**: Aggregated view of ledger data based on business requirements

### 2.2 Multi-Tenancy Model
- **Tenant**: Independent business entity (insurance company, e-commerce platform, partner)
- **Line of Business (LOB)**: Sub-division within tenant with distinct products/offerings
- **Product**: Specific offering with unique money flow configurations
- Complete data isolation between tenants
- Shared infrastructure with tenant-specific configurations

## 3. Functional Requirements

### 3.1 Event Ingestion & Processing

#### 3.1.1 Event Schema
```json
{
  "event_id": "unique-identifier",
  "tenant_id": "tenant-identifier",
  "lob_id": "line-of-business-id",
  "product_id": "product-identifier",
  "event_type": "POLICY_ISSUED | ORDER_PLACED | RIDE_COMPLETED | BOOKING_CREATED",
  "event_timestamp": "ISO-8601 timestamp",
  "event_data": {
    // Domain-specific data
    "policy_number": "POL-123456",
    "premium_amount": 1000,
    "policy_term": "1Y",
    "customer_id": "CUST-789",
    // ... additional fields
  },
  "metadata": {
    "source_system": "policy-management-system",
    "correlation_id": "tracking-id"
  }
}
```

#### 3.1.2 Event Capabilities
- REST API and async message queue (Kafka/RabbitMQ) ingestion
- Event validation and schema enforcement
- Event replay and reprocessing capabilities
- Idempotency handling (duplicate event detection)
- Event audit trail with full lineage

### 3.2 Money Flow Configuration Engine

#### 3.2.1 Flow Definition Structure
```yaml
flow_id: "premium-collection-flow"
tenant_id: "insurance-co-1"
product_id: "motor-insurance"
trigger_event: "POLICY_ISSUED"

rules:
  - rule_id: "gross-premium-allocation"
    sequence: 1
    condition: "event_data.premium_amount > 0"
    
    debit_account:
      account_type: "CUSTOMER_RECEIVABLE"
      account_id: "{{event_data.customer_id}}"
      
    credit_account:
      account_type: "GROSS_PREMIUM_REVENUE"
      account_id: "{{tenant_id}}_GPR"
      
    amount_calculation:
      type: "direct"
      formula: "event_data.premium_amount"
      
    timing:
      when: "IMMEDIATE" # or SCHEDULED, CONDITIONAL
      effective_date: "{{event_data.policy_start_date}}"

  - rule_id: "reinsurance-premium"
    sequence: 2
    condition: "product_config.reinsurance_enabled == true"
    
    debit_account:
      account_type: "REINSURANCE_EXPENSE"
      
    credit_account:
      account_type: "REINSURER_PAYABLE"
      account_id: "{{product_config.reinsurer_id}}"
      
    amount_calculation:
      type: "percentage"
      formula: "event_data.premium_amount * product_config.ri_rate"
      
    timing:
      when: "SCHEDULED"
      schedule: "MONTHLY"
      day_of_month: 15
```

#### 3.2.2 Flow Configuration Features
- **Rule Engine**: Support for complex conditional logic (if-then-else, nested conditions)
- **Formula Engine**: Mathematical expressions, lookups, date calculations
- **Timing Options**: 
  - Immediate execution
  - Scheduled (daily, monthly, quarterly, annual)
  - Event-based (on policy renewal, order delivery)
  - Time-delayed (T+3 days)
- **Amount Calculations**:
  - Direct values from event data
  - Percentage/ratio-based calculations
  - Tiered/slab-based calculations
  - Lookup from rate tables
  - Proration based on time periods
- **Account Resolution**: Dynamic account mapping using templates and lookups
- **Multi-currency Support**: Currency conversion with exchange rate management

#### 3.2.3 Flow Types (Insurance Example)
1. **Premium Flows**: Gross premium → Net premium → Earned premium
2. **Reinsurance Flows**: RI premium, RI reserve, RI earning
3. **Commission Flows**: Agent commission, broker commission, partner commission
4. **Tax Flows**: GST, stamp duty, service tax
5. **Reserve Flows**: Premium reserve, claim reserve, IBNR
6. **Claim Flows**: Claim paid, claim recovered from RI
7. **Investment Flows**: Premium invested, investment income

### 3.3 Account Management

#### 3.3.1 Chart of Accounts
- **Hierarchical Structure**: Multi-level account hierarchy (Asset → Current Asset → Cash)
- **Account Types**:
  - Asset (Cash, Receivables, Investments)
  - Liability (Payables, Reserves, Unearned Premium)
  - Equity (Share Capital, Retained Earnings)
  - Revenue (Premium Income, Commission Income)
  - Expense (Claims, Commissions, Operating Expenses)
  
#### 3.3.2 Account Features
- **Sub-accounts**: Customer-specific, partner-specific, product-specific
- **Balance Types**: Debit normal, Credit normal
- **Multi-dimensional Tagging**: LOB, Product, Geography, Channel, Partner
- **Currency Support**: Multi-currency accounts with base currency conversion
- **Account Controls**: Transaction limits, approval workflows, freezing

### 3.4 Ledger System

#### 3.4.1 Double-Entry Bookkeeping
- Every transaction must balance (total debits = total credits)
- Immutable ledger entries (append-only)
- Complete audit trail with who/when/why

#### 3.4.2 Ledger Entry Schema
```json
{
  "entry_id": "unique-identifier",
  "tenant_id": "tenant-id",
  "transaction_id": "transaction-group-id",
  "event_id": "originating-event-id",
  "flow_id": "money-flow-id",
  "rule_id": "specific-rule-id",
  
  "entry_date": "2026-02-12",
  "effective_date": "2026-02-12",
  "posting_date": "2026-02-12",
  
  "account_id": "ACC-12345",
  "debit_amount": 1000.00,
  "credit_amount": 0.00,
  "currency": "INR",
  
  "dimensions": {
    "lob": "motor-insurance",
    "product": "comprehensive-motor",
    "geography": "mumbai",
    "partner": "cred",
    "policy_id": "POL-123"
  },
  
  "metadata": {
    "description": "Gross premium for policy POL-123",
    "created_by": "system",
    "created_at": "2026-02-12T10:30:00Z"
  }
}
```

#### 3.4.3 Ledger Features
- **Transaction Grouping**: Link multiple ledger entries as atomic transactions
- **Reversal Support**: Ability to reverse/correct entries with audit trail
- **Batch Processing**: Handle high-volume event processing
- **Real-time Balance Calculation**: Maintain running balances per account
- **Period Close**: Month-end, quarter-end, year-end closing processes

### 3.5 Partner Wallet & Prepayment Management

#### 3.5.1 Partner Onboarding
- **Partner Profile**: Business details, settlement terms, commission structure
- **Wallet Account**: Dedicated account per partner tracking prepayment balance
- **Credit Limit**: Optional credit facility beyond prepayment

#### 3.5.2 Prepayment Flow
```
Partner Deposits ₹10,00,000 (advance)
  DR: Partner_Wallet_Cash
  CR: Partner_Wallet_Liability

Each Policy Issued (Premium ₹1,000)
  DR: Partner_Wallet_Liability
  CR: Gross_Premium_Revenue
  
Commission Accrual (10% = ₹100)
  DR: Commission_Expense
  CR: Partner_Commission_Payable

Commission Settlement (monthly)
  DR: Partner_Commission_Payable
  CR: Partner_Wallet_Liability (adds back to balance)
```

#### 3.5.3 Partner Dashboard Requirements
- **Real-time Balance**: Current wallet balance, pending settlements
- **GWP Tracking**: Daily, monthly, quarterly GWP by product
- **Commission Summary**: Earned, accrued, paid commission
- **Policy Register**: All policies issued with status and premium
- **Transaction History**: All debits/credits to wallet
- **Reconciliation Reports**: For partner's internal accounting
- **Low Balance Alerts**: Notifications when balance falls below threshold

### 3.6 Reporting Engine

#### 3.6.1 Standard Reports (Insurance)
1. **Gross Written Premium (GWP)**: By LOB, product, partner, period
2. **Net Written Premium (NWP)**: GWP - RI Premium
3. **Earned Premium**: Premium earned based on time elapsed
4. **Unearned Premium Reserve**: Future liability for unexpired policies
5. **Commission Reports**: By agent, broker, partner, product
6. **Tax Reports**: GST collected, stamp duty paid
7. **Reinsurance Reports**: RI premium, RI reserve, RI earning
8. **Trial Balance**: All accounts with debit/credit balances
9. **P&L Statement**: Revenue, expenses, profit/loss
10. **Balance Sheet**: Assets, liabilities, equity

#### 3.6.2 Report Features
- **Time Dimensions**: Daily, weekly, monthly, quarterly, annual, custom date ranges
- **Drill-down**: From summary to transaction-level detail
- **Comparison**: YoY, MoM, budget vs actual
- **Visualization**: Charts, graphs, trends
- **Export**: PDF, Excel, CSV
- **Scheduled Reports**: Auto-generate and email
- **Custom Reports**: Query builder for ad-hoc analysis

#### 3.6.3 Report Query Engine
- **Dimension-based Filtering**: LOB, product, geography, partner, etc.
- **Metric Calculations**: Sum, average, count, running totals, growth rates
- **Date Intelligence**: MTD, QTD, YTD, same period last year
- **Materialized Views**: Pre-aggregated data for performance

### 3.7 Regulatory & Compliance

#### 3.7.1 Audit Requirements
- Complete audit trail for all transactions
- User action logs (who created/modified configurations)
- Data retention policies (7-10 years for financial data)
- Immutable ledger (no deletion, only reversal)

#### 3.7.2 Financial Controls
- **Maker-Checker**: Approval workflow for high-value transactions
- **Reconciliation**: Daily reconciliation of accounts
- **Period Locking**: Prevent changes to closed periods
- **Balance Verification**: Automated checks for zero-balance verification

#### 3.7.3 Regulatory Reporting
- **Statutory Returns**: IRDAI returns for insurance (Revenue Account, Balance Sheet)
- **Tax Filing**: GST returns, TDS returns
- **Compliance Reports**: Solvency margin, investment compliance

## 4. Non-Functional Requirements

### 4.1 Performance
- **Event Processing**: Handle 10,000+ events per second
- **Ledger Posting**: Sub-second latency for real-time flows
- **Report Generation**: Standard reports within 5 seconds
- **Concurrent Users**: Support 1,000+ concurrent users
- **Data Volume**: Scale to billions of ledger entries

### 4.2 Reliability
- **Availability**: 99.9% uptime SLA
- **Data Durability**: Zero data loss (replicated storage)
- **Transaction Integrity**: ACID compliance for ledger operations
- **Disaster Recovery**: RPO < 1 hour, RTO < 4 hours

### 4.3 Security
- **Multi-tenancy Isolation**: Complete data segregation
- **Authentication**: SSO, OAuth 2.0, MFA support
- **Authorization**: Role-based access control (RBAC)
- **Encryption**: Data at rest (AES-256) and in transit (TLS 1.3)
- **PII Protection**: Masking/tokenization of sensitive data
- **API Security**: Rate limiting, API key management

### 4.4 Scalability
- **Horizontal Scaling**: Add nodes for increased throughput
- **Database Partitioning**: Partition by tenant and date
- **Caching**: Redis/Memcached for frequently accessed data
- **Async Processing**: Queue-based processing for non-real-time flows

## 5. Use Case Examples

### 5.1 Insurance Company - Motor Insurance
**Event**: Policy Issued
**Money Flows**:
1. Gross Premium: Customer → Revenue (₹10,000)
2. RI Premium: Expense → Reinsurer (₹2,000)
3. Agent Commission: Expense → Agent (₹1,000)
4. GST: Customer → Tax Liability (₹1,800)
5. Stamp Duty: Expense → Government (₹100)
6. Premium Reserve: Revenue → Liability (₹8,000 - unearned)

### 5.2 Partner - CRED (Loan Insurance)
**Setup**: CRED deposits ₹50,00,000 advance

**Daily Operations**:
- 500 policies issued @ ₹200 each = ₹1,00,000 premium
- Commission @ 15% = ₹15,000

**Partner Queries**:
- "What's my current wallet balance?" → ₹49,00,000 (after deducting ₹1,00,000)
- "Show me GWP for last month" → ₹30,00,000
- "How much commission earned this month?" → ₹4,50,000
- "When will commission be credited?" → 15th of next month

### 5.3 E-commerce Platform - Order Payments
**Event**: Order Placed
**Money Flows**:
1. Payment Received: Customer → Cash (₹1,500)
2. Revenue Recognition: Deferred Revenue → Revenue (on delivery)
3. Marketplace Fee: Merchant Revenue → Platform Revenue (10%)
4. Shipping Charge: Customer → Logistics Partner (₹50)
5. TDS Deduction: Merchant Payable → TDS Payable (1%)

## 6. System Integration

### 6.1 Integration Points
- **Policy Management System**: Source of policy events
- **Payment Gateway**: Payment confirmations
- **Core Banking**: Fund transfers, settlements
- **Tax Systems**: GST filing, TDS returns
- **CRM**: Customer and partner data
- **BI/Analytics**: Data warehouse for advanced analytics

### 6.2 API Requirements
- RESTful APIs for event submission and queries
- Webhook support for real-time notifications
- Batch upload APIs for bulk data
- GraphQL for flexible reporting queries

## 7. Technology Recommendations

### 7.1 Architecture
- **Microservices**: Event ingestion, flow processing, ledger, reporting as separate services
- **Event-Driven**: Apache Kafka for event streaming
- **Database**: PostgreSQL (ledger) + TimescaleDB (time-series data) + MongoDB (configurations)
- **Cache**: Redis for balance caching
- **Search**: Elasticsearch for transaction search

### 7.2 Development
- **Language**: Java/Kotlin or Python for backend
- **Framework**: Spring Boot or FastAPI
- **Frontend**: React or Angular for dashboards
- **Workflow**: Temporal or Apache Airflow for scheduled flows

## 8. Success Metrics

- **Accuracy**: 100% balanced ledger (debits = credits)
- **Timeliness**: 95% of reports generated within SLA
- **Adoption**: Number of tenants, LOBs, products onboarded
- **Volume**: Events processed, ledger entries created
- **User Satisfaction**: Partner dashboard usage, report downloads

---

**Next Steps**: 
1. Detailed data model design
2. API contract specifications
3. Flow configuration DSL definition
4. Security and compliance framework
5. Pilot tenant onboarding plan