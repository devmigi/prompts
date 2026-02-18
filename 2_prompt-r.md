# System Design Document: Event-Driven Financial Accounting Platform

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-13 | Architecture Team | Initial design |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Architecture Design](#3-architecture-design)
4. [Domain Model](#4-domain-model)
5. [Microservices Design](#5-microservices-design)
6. [Database Design](#6-database-design)
7. [API Design](#7-api-design)
8. [Security Architecture](#8-security-architecture)
9. [Integration Architecture](#9-integration-architecture)
10. [Deployment Architecture](#10-deployment-architecture)
11. [Monitoring & Observability](#11-monitoring--observability)
12. [Insurance-Specific Implementations](#12-insurance-specific-implementations)

---

## 1. Executive Summary

### 1.1 Purpose
Design a multi-tenant, event-driven financial accounting platform that supports diverse insurance lines of business (Motor, Health, Life, Travel, Embedded Insurance) with configurable money flows, automated ledger posting, and comprehensive reporting capabilities.

### 1.2 Scope

**In Scope:**
- Event ingestion and processing
- Configurable money flow engine
- Double-entry ledger system
- Account management
- Partner wallet management
- Financial reporting
- Admin UI for configuration
- Multi-tenant architecture
- Insurance-specific LOB support

**Out of Scope:**
- Policy management system
- Claims processing system
- Underwriting engine
- Customer portal
- Payment gateway (integration only)

### 1.3 Key Design Principles

1. **Event-Driven Architecture**: All business activities trigger events
2. **Configuration over Code**: Money flows defined as configuration, not code
3. **Multi-Tenancy**: Complete data isolation between tenants
4. **Immutability**: Append-only ledger, no deletes
5. **Idempotency**: Safe event replay and reprocessing
6. **Auditability**: Complete audit trail for compliance
7. **Scalability**: Horizontal scaling for high throughput
8. **Extensibility**: Easy onboarding of new LOBs and products

---

## 2. System Overview

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL SYSTEMS                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Policy Mgmt  │  │   Payment    │  │     CRM      │              │
│  │   System     │  │   Gateway    │  │   System     │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
└─────────┼──────────────────┼──────────────────┼─────────────────────┘
          │                  │                  │
          │ Events           │ Webhooks         │ Data
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          API GATEWAY                                 │
│              (Authentication, Rate Limiting, Routing)                │
└─────────────────────────────────────────────────────────────────────┘
          │
          ├──────────────┬──────────────┬──────────────┬──────────────┐
          ▼              ▼              ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   Event      │ │    Flow      │ │   Ledger     │ │  Account     │ │  Reporting   │
│  Ingestion   │ │  Processing  │ │   Service    │ │   Service    │ │   Service    │
│   Service    │ │   Service    │ │              │ │              │ │              │
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       │                │                │                │                │
       ▼                ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        MESSAGE BROKER (Kafka)                           │
│     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│     │ event-stream │  │  flow-events │  │ledger-events │              │
│     └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────────┘
       │                │                │                │                │
       ▼                ▼                ▼                ▼                ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   Events     │ │    Flows     │ │   Ledger     │ │  Accounts    │ │  Analytics   │
│   Database   │ │   Database   │ │   Database   │ │   Database   │ │   Database   │
│ (PostgreSQL) │ │ (PostgreSQL) │ │(PostgreSQL)  │ │ (PostgreSQL) │ │ (TimescaleDB)│
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
       │                │                │                │                │
       └────────────────┴────────────────┴────────────────┴────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          ADMIN UI SERVICE                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐     │
│  │  Tenant Mgmt     │  │  Flow Designer   │  │  Report Builder  │     │
│  │  LOB Setup       │  │  Rule Config     │  │  Dashboard       │     │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

| Layer | Technology | Justification |
|-------|------------|---------------|
| **API Gateway** | Kong / AWS API Gateway | Rate limiting, authentication, routing |
| **Backend Services** | Java 17 + Spring Boot 3.x | Enterprise-grade, mature ecosystem |
| **Message Broker** | Apache Kafka | Event streaming, high throughput |
| **Primary Database** | PostgreSQL 15+ | ACID compliance, JSON support |
| **Time-Series Data** | TimescaleDB | Efficient time-series aggregations |
| **Cache** | Redis 7+ | Session management, balance caching |
| **Search** | Elasticsearch 8+ | Transaction search, audit logs |
| **Workflow Engine** | Temporal | Scheduled flows, long-running processes |
| **Admin UI** | React 18 + TypeScript | Modern, component-based UI |
| **Container Orchestration** | Kubernetes | Scalability, deployment management |
| **Monitoring** | Prometheus + Grafana | Metrics and visualization |
| **Logging** | ELK Stack | Centralized logging |
| **Tracing** | Jaeger | Distributed tracing |

---

## 3. Architecture Design

### 3.1 Architectural Patterns

#### 3.1.1 Microservices Architecture
- **Service Decomposition**: By business capability
- **Communication**: Async (Kafka) for events, Sync (REST) for queries
- **Data Ownership**: Each service owns its database
- **API First**: OpenAPI specification for all APIs

#### 3.1.2 Event-Driven Architecture
- **Event Sourcing**: Store events as source of truth
- **CQRS**: Separate read and write models
- **Event Streaming**: Kafka for event distribution
- **Saga Pattern**: Distributed transaction management

#### 3.1.3 Multi-Tenancy Pattern
- **Approach**: Schema-per-tenant with shared infrastructure
- **Isolation**: Complete data isolation
- **Tenant Context**: Propagated through request headers
- **Scaling**: Independent scaling per tenant if needed

#### 3.1.4 Domain-Driven Design
- **Bounded Contexts**: Events, Flows, Ledger, Accounts, Reports
- **Aggregates**: Policy, Transaction, Account
- **Domain Events**: PolicyIssued, PremiumEarned, TransactionPosted
- **Ubiquitous Language**: Insurance terminology

### 3.2 System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINANCIAL PLATFORM CONTEXT                    │
│                                                                  │
│  ┌──────────────┐         ┌─────────────────────┐              │
│  │   Policy     │────────▶│  Event Ingestion    │              │
│  │ Management   │ Events  │      Service        │              │
│  │   System     │         └──────────┬──────────┘              │
│  └──────────────┘                    │                          │
│                                      │                          │
│  ┌──────────────┐                    ▼                          │
│  │   Payment    │         ┌─────────────────────┐              │
│  │   Gateway    │────────▶│  Flow Processing    │              │
│  │              │Webhooks │      Service        │              │
│  └──────────────┘         └──────────┬──────────┘              │
│                                      │                          │
│  ┌──────────────┐                    ▼                          │
│  │     Admin    │         ┌─────────────────────┐              │
│  │     Users    │────────▶│  Ledger Service     │──────┐       │
│  │              │Configure│                     │      │       │
│  └──────────────┘         └─────────────────────┘      │       │
│                                                         │       │
│  ┌──────────────┐         ┌─────────────────────┐      │       │
│  │   Partners   │────────▶│  Account Service    │◀─────┘       │
│  │              │  Query  │                     │              │
│  └──────────────┘         └──────────┬──────────┘              │
│                                      │                          │
│  ┌──────────────┐                    ▼                          │
│  │  Regulators  │         ┌─────────────────────┐              │
│  │   (IRDAI)    │────────▶│  Reporting Service  │              │
│  │              │ Reports └─────────────────────┘              │
│  └──────────────┘                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                      EVENT INGESTION SERVICE                         │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Event Receiver │  │ Event Validator│  │Event Publisher │        │
│  │  (REST/MQ)     │─▶│ (Schema Check) │─▶│   (Kafka)      │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│           │                   │                   │                 │
│           ▼                   ▼                   ▼                 │
│  ┌──────────────────────────────────────────────────────┐          │
│  │         Event Store (PostgreSQL)                     │          │
│  │  - event_id, tenant_id, event_type, payload          │          │
│  │  - idempotency_key, created_at, status               │          │
│  └──────────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼ (Kafka event-stream)
┌─────────────────────────────────────────────────────────────────────┐
│                      FLOW PROCESSING SERVICE                         │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Event Consumer │  │  Flow Engine   │  │ Rule Evaluator │        │
│  │    (Kafka)     │─▶│  (Executor)    │─▶│  (Groovy/JS)   │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│           │                   │                   │                 │
│           ▼                   ▼                   ▼                 │
│  ┌──────────────────────────────────────────────────────┐          │
│  │      Flow Configuration Store (PostgreSQL)           │          │
│  │  - flow_id, product_id, trigger_event                │          │
│  │  - rules (JSON), timing, conditions                  │          │
│  └──────────────────────────────────────────────────────┘          │
│           │                                                         │
│           └────────────────┐                                        │
│                            ▼                                        │
│  ┌────────────────────────────────────────────────┐                │
│  │    Transaction Builder                         │                │
│  │  - Creates debit/credit entries                │                │
│  │  - Validates double-entry balance              │                │
│  │  - Generates transaction_id                    │                │
│  └────────────────┬───────────────────────────────┘                │
│                   │                                                 │
│                   ▼ (Kafka ledger-events)                           │
└─────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        LEDGER SERVICE                                │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Ledger Consumer│  │  Entry Poster  │  │Balance Updater │        │
│  │    (Kafka)     │─▶│  (Validator)   │─▶│    (Cache)     │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│           │                   │                   │                 │
│           ▼                   ▼                   ▼                 │
│  ┌──────────────────────────────────────────────────────┐          │
│  │         Ledger Database (PostgreSQL)                 │          │
│  │  - entry_id, transaction_id, account_id              │          │
│  │  - debit_amount, credit_amount, entry_date           │          │
│  │  - Partitioned by: tenant_id, entry_date             │          │
│  └──────────────────────────────────────────────────────┘          │
│           │                                                         │
│           ▼                                                         │
│  ┌──────────────────────────────────────────────────────┐          │
│  │      Account Balance Cache (Redis)                   │          │
│  │  - Key: tenant:account_id                            │          │
│  │  - Value: {balance, last_updated}                    │          │
│  └──────────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       ACCOUNT SERVICE                                │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Account Manager│  │   CoA Manager  │  │  Dimension Mgr │        │
│  │   (CRUD)       │  │  (Hierarchy)   │  │  (Tags)        │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│           │                   │                   │                 │
│           ▼                   ▼                   ▼                 │
│  ┌──────────────────────────────────────────────────────┐          │
│  │         Account Database (PostgreSQL)                │          │
│  │  - account_id, tenant_id, account_type               │          │
│  │  - parent_account_id, balance_type, currency         │          │
│  │  - dimensions (JSONB)                                │          │
│  └──────────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      REPORTING SERVICE                               │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │ Report Builder │  │Query Optimizer │  │  Report Cache  │        │
│  │  (Templates)   │─▶│  (Aggregator)  │─▶│    (Redis)     │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│           │                   │                   │                 │
│           ▼                   ▼                   ▼                 │
│  ┌──────────────────────────────────────────────────────┐          │
│  │    Analytics Database (TimescaleDB)                  │          │
│  │  - Hypertables for time-series data                  │          │
│  │  - Continuous aggregates for performance             │          │
│  │  - Materialized views for common reports             │          │
│  └──────────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4. Domain Model

### 4.1 Core Domain Entities

```mermaid
erDiagram
    TENANT ||--o{ LINE_OF_BUSINESS : has
    TENANT ||--o{ ACCOUNT : owns
    TENANT ||--o{ PARTNER : has
    
    LINE_OF_BUSINESS ||--o{ PRODUCT : offers
    PRODUCT ||--o{ MONEY_FLOW : defines
    
    BUSINESS_EVENT ||--o{ MONEY_FLOW : triggers
    MONEY_FLOW ||--o{ FLOW_RULE : contains
    
    FLOW_RULE ||--o{ TRANSACTION : generates
    TRANSACTION ||--o{ LEDGER_ENTRY : contains
    
    LEDGER_ENTRY }o--|| ACCOUNT : posts_to
    ACCOUNT ||--o{ ACCOUNT : parent_child
    
    PARTNER ||--|| ACCOUNT : has_wallet
    
    TENANT {
        uuid tenant_id PK
        string tenant_name
        string tenant_type
        json settings
        timestamp created_at
    }
    
    LINE_OF_BUSINESS {
        uuid lob_id PK
        uuid tenant_id FK
        string lob_code
        string lob_name
        json config
    }
    
    PRODUCT {
        uuid product_id PK
        uuid lob_id FK
        string product_code
        string product_name
        json premium_config
        json ri_config
        json commission_config
    }
    
    BUSINESS_EVENT {
        uuid event_id PK
        uuid tenant_id FK
        string event_type
        jsonb event_data
        string idempotency_key
        timestamp event_timestamp
        string status
    }
    
    MONEY_FLOW {
        uuid flow_id PK
        uuid product_id FK
        string trigger_event
        string execution_timing
        int priority
        boolean active
    }
    
    FLOW_RULE {
        uuid rule_id PK
        uuid flow_id FK
        int sequence
        string condition
        jsonb debit_config
        jsonb credit_config
        jsonb amount_calculation
        jsonb timing_config
    }
    
    TRANSACTION {
        uuid transaction_id PK
        uuid tenant_id FK
        uuid event_id FK
        uuid flow_id FK
        date transaction_date
        string status
        decimal total_amount
    }
    
    LEDGER_ENTRY {
        uuid entry_id PK
        uuid transaction_id FK
        uuid account_id FK
        date entry_date
        date effective_date
        decimal debit_amount
        decimal credit_amount
        string currency
        jsonb dimensions
        jsonb metadata
    }
    
    ACCOUNT {
        uuid account_id PK
        uuid tenant_id FK
        string account_code
        string account_name
        string account_type
        uuid parent_account_id FK
        string balance_type
        string currency
        jsonb dimensions
        boolean is_system
    }
    
    PARTNER {
        uuid partner_id PK
        uuid tenant_id FK
        string partner_code
        string partner_name
        decimal credit_limit
        jsonb commission_config
        uuid wallet_account_id FK
    }
```

### 4.2 Domain Value Objects

```java
// Money Value Object
public record Money(
    BigDecimal amount,
    Currency currency
) {
    public Money add(Money other) { /* ... */ }
    public Money subtract(Money other) { /* ... */ }
    public Money multiply(BigDecimal factor) { /* ... */ }
}

// AccountingEntry Value Object
public record AccountingEntry(
    AccountId accountId,
    Money amount,
    EntryType entryType, // DEBIT or CREDIT
    LocalDate entryDate,
    LocalDate effectiveDate,
    Map<String, String> dimensions
) { }

// Premium Value Object (Insurance-specific)
public record Premium(
    Money basicPremium,
    Money gst,
    Money stampDuty,
    Money totalPremium,
    PremiumBreakup breakup
) { }

// Commission Value Object
public record Commission(
    Money commissionAmount,
    BigDecimal rate,
    CommissionType type, // AGENT, BROKER, PARTNER
    String recipientId
) { }

// PolicyTerm Value Object
public record PolicyTerm(
    LocalDate startDate,
    LocalDate endDate,
    Period duration,
    int termYears
) {
    public boolean isActive(LocalDate date) { /* ... */ }
    public int daysElapsed(LocalDate date) { /* ... */ }
    public int daysRemaining(LocalDate date) { /* ... */ }
}
```

### 4.3 Domain Events

```java
// Base Event
public interface DomainEvent {
    UUID eventId();
    UUID tenantId();
    LocalDateTime occurredAt();
    String eventType();
}

// Policy Events
public record PolicyIssuedEvent(
    UUID eventId,
    UUID tenantId,
    LocalDateTime occurredAt,
    String policyNumber,
    UUID productId,
    Premium premium,
    PolicyTerm term,
    Map<String, Object> policyData
) implements DomainEvent {
    @Override
    public String eventType() { return "POLICY_ISSUED"; }
}

public record PolicyCancelledEvent(
    UUID eventId,
    UUID tenantId,
    LocalDateTime occurredAt,
    String policyNumber,
    LocalDate cancellationDate,
    Money refundAmount,
    String cancellationReason
) implements DomainEvent {
    @Override
    public String eventType() { return "POLICY_CANCELLED"; }
}

public record PolicyRenewedEvent(
    UUID eventId,
    UUID tenantId,
    LocalDateTime occurredAt,
    String policyNumber,
    String renewalPolicyNumber,
    Premium renewalPremium
) implements DomainEvent {
    @Override
    public String eventType() { return "POLICY_RENEWED"; }
}

// Transaction Events
public record TransactionPostedEvent(
    UUID eventId,
    UUID tenantId,
    LocalDateTime occurredAt,
    UUID transactionId,
    List<AccountingEntry> entries
) implements DomainEvent {
    @Override
    public String eventType() { return "TRANSACTION_POSTED"; }
}

// Earning Events
public record PremiumEarnedEvent(
    UUID eventId,
    UUID tenantId,
    LocalDateTime occurredAt,
    String policyNumber,
    LocalDate earningDate,
    Money earnedAmount
) implements DomainEvent {
    @Override
    public String eventType() { return "PREMIUM_EARNED"; }
}
```

---

## 5. Microservices Design

### 5.1 Event Ingestion Service

**Responsibility**: Receive, validate, and publish business events

#### 5.1.1 API Endpoints

```yaml
openapi: 3.0.0
info:
  title: Event Ingestion API
  version: 1.0.0

paths:
  /api/v1/events:
    post:
      summary: Submit business event
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [event_type, event_data, idempotency_key]
              properties:
                event_type:
                  type: string
                  enum: [POLICY_ISSUED, POLICY_CANCELLED, POLICY_RENEWED, 
                         CLAIM_REGISTERED, PAYMENT_RECEIVED, etc.]
                event_data:
                  type: object
                idempotency_key:
                  type: string
                event_timestamp:
                  type: string
                  format: date-time
                metadata:
                  type: object
      responses:
        '202':
          description: Event accepted for processing
          content:
            application/json:
              schema:
                type: object
                properties:
                  event_id: 
                    type: string
                    format: uuid
                  status:
                    type: string
                    enum: [ACCEPTED, DUPLICATE]
        '400':
          description: Invalid event schema
        '401':
          description: Unauthorized
          
  /api/v1/events/{event_id}:
    get:
      summary: Get event status
      parameters:
        - name: event_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Event details
          content:
            application/json:
              schema:
                type: object
                properties:
                  event_id: 
                    type: string
                  status:
                    type: string
                    enum: [PENDING, PROCESSING, COMPLETED, FAILED]
                  processing_details:
                    type: object
                  
  /api/v1/events/batch:
    post:
      summary: Submit multiple events in batch
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                events:
                  type: array
                  items:
                    type: object
                  maxItems: 1000
```

#### 5.1.2 Service Components

```java
@Service
public class EventIngestionService {
    
    private final EventValidator eventValidator;
    private final EventRepository eventRepository;
    private final KafkaEventPublisher eventPublisher;
    private final IdempotencyService idempotencyService;
    
    @Transactional
    public EventResponse ingestEvent(EventRequest request) {
        // 1. Check idempotency
        if (idempotencyService.isDuplicate(request.getIdempotencyKey())) {
            return EventResponse.duplicate();
        }
        
        // 2. Validate event schema
        ValidationResult validation = eventValidator.validate(request);
        if (!validation.isValid()) {
            throw new InvalidEventException(validation.getErrors());
        }
        
        // 3. Persist event
        Event event = Event.builder()
            .eventId(UUID.randomUUID())
            .tenantId(TenantContext.getCurrentTenantId())
            .eventType(request.getEventType())
            .eventData(request.getEventData())
            .idempotencyKey(request.getIdempotencyKey())
            .status(EventStatus.PENDING)
            .createdAt(Instant.now())
            .build();
            
        event = eventRepository.save(event);
        
        // 4. Publish to Kafka
        eventPublisher.publish(event);
        
        // 5. Record idempotency
        idempotencyService.recordKey(request.getIdempotencyKey(), event.getEventId());
        
        return EventResponse.accepted(event.getEventId());
    }
}

@Component
public class EventValidator {
    
    private final Map<String, JsonSchema> schemaRegistry;
    
    public ValidationResult validate(EventRequest request) {
        JsonSchema schema = schemaRegistry.get(request.getEventType());
        if (schema == null) {
            return ValidationResult.error("Unknown event type: " + request.getEventType());
        }
        
        Set<ValidationMessage> errors = schema.validate(request.getEventData());
        return errors.isEmpty() 
            ? ValidationResult.valid() 
            : ValidationResult.invalid(errors);
    }
}

@Component
public class KafkaEventPublisher {
    
    private final KafkaTemplate<String, Event> kafkaTemplate;
    
    public void publish(Event event) {
        String topic = "event-stream";
        String key = event.getTenantId().toString();
        
        kafkaTemplate.send(topic, key, event)
            .addCallback(
                success -> log.info("Event published: {}", event.getEventId()),
                failure -> log.error("Failed to publish event: {}", event.getEventId(), failure)
            );
    }
}
```

#### 5.1.3 Database Schema

```sql
-- Event Store
CREATE TABLE events (
    event_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_data JSONB NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    event_timestamp TIMESTAMP NOT NULL,
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP,
    error_message TEXT,
    
    CONSTRAINT uk_events_idempotency UNIQUE (tenant_id, idempotency_key)
);

CREATE INDEX idx_events_tenant_type ON events(tenant_id, event_type);
CREATE INDEX idx_events_status ON events(status) WHERE status != 'COMPLETED';
CREATE INDEX idx_events_created_at ON events(created_at DESC);

-- Idempotency Tracking
CREATE TABLE idempotency_keys (
    idempotency_key VARCHAR(255) PRIMARY KEY,
    event_id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

---

### 5.2 Flow Processing Service

**Responsibility**: Execute money flows based on events and rules

#### 5.2.1 Core Components

```java
@Service
public class FlowProcessingService {
    
    private final FlowRepository flowRepository;
    private final RuleEvaluator ruleEvaluator;
    private final TransactionBuilder transactionBuilder;
    private final KafkaTemplate<String, Transaction> kafkaTemplate;
    
    @KafkaListener(topics = "event-stream", groupId = "flow-processor")
    public void processEvent(Event event) {
        try {
            // 1. Find applicable flows
            List<MoneyFlow> flows = flowRepository.findByTriggerEvent(
                event.getTenantId(),
                event.getEventType()
            );
            
            // 2. Process each flow
            for (MoneyFlow flow : flows) {
                if (flow.getExecutionTiming() == ExecutionTiming.IMMEDIATE) {
                    processFlowImmediately(event, flow);
                } else if (flow.getExecutionTiming() == ExecutionTiming.SCHEDULED) {
                    scheduleFlow(event, flow);
                }
            }
            
            // 3. Update event status
            eventRepository.updateStatus(event.getEventId(), EventStatus.COMPLETED);
            
        } catch (Exception e) {
            log.error("Failed to process event: {}", event.getEventId(), e);
            eventRepository.updateStatus(event.getEventId(), EventStatus.FAILED);
        }
    }
    
    private void processFlowImmediately(Event event, MoneyFlow flow) {
        // 1. Evaluate all rules in sequence
        List<AccountingEntry> entries = new ArrayList<>();
        
        for (FlowRule rule : flow.getRules()) {
            // Evaluate condition
            if (ruleEvaluator.evaluate(rule.getCondition(), event)) {
                // Calculate amount
                Money amount = calculateAmount(rule, event);
                
                // Resolve accounts
                AccountId debitAccount = resolveAccount(rule.getDebitConfig(), event);
                AccountId creditAccount = resolveAccount(rule.getCreditConfig(), event);
                
                // Create entries
                entries.add(new AccountingEntry(
                    debitAccount, 
                    amount, 
                    EntryType.DEBIT,
                    LocalDate.now(),
                    resolveEffectiveDate(rule, event),
                    resolveDimensions(rule, event)
                ));
                
                entries.add(new AccountingEntry(
                    creditAccount, 
                    amount, 
                    EntryType.CREDIT,
                    LocalDate.now(),
                    resolveEffectiveDate(rule, event),
                    resolveDimensions(rule, event)
                ));
            }
        }
        
        // 2. Build transaction
        Transaction transaction = transactionBuilder.build(
            event.getTenantId(),
            event.getEventId(),
            flow.getFlowId(),
            entries
        );
        
        // 3. Validate double-entry balance
        if (!transaction.isBalanced()) {
            throw new UnbalancedTransactionException(transaction);
        }
        
        // 4. Publish to ledger service
        kafkaTemplate.send("ledger-events", transaction);
    }
    
    private void scheduleFlow(Event event, MoneyFlow flow) {
        // Use Temporal workflow for scheduled execution
        WorkflowOptions options = WorkflowOptions.newBuilder()
            .setTaskQueue("scheduled-flows")
            .setWorkflowId(event.getEventId() + "-" + flow.getFlowId())
            .build();
            
        ScheduledFlowWorkflow workflow = workflowClient.newWorkflowStub(
            ScheduledFlowWorkflow.class, 
            options
        );
        
        WorkflowExecution execution = WorkflowClient.start(
            workflow::execute,
            event,
            flow
        );
    }
}

@Component
public class RuleEvaluator {
    
    private final ScriptEngine scriptEngine;
    
    public boolean evaluate(String condition, Event event) {
        if (StringUtils.isEmpty(condition)) {
            return true; // No condition means always execute
        }
        
        try {
            // Create evaluation context
            Bindings bindings = scriptEngine.createBindings();
            bindings.put("event_data", event.getEventData());
            bindings.put("tenant_id", event.getTenantId());
            
            // Evaluate condition (using Groovy or JavaScript)
            Object result = scriptEngine.eval(condition, bindings);
            return Boolean.TRUE.equals(result);
            
        } catch (ScriptException e) {
            log.error("Failed to evaluate condition: {}", condition, e);
            return false;
        }
    }
}

@Component
public class AmountCalculator {
    
    public Money calculate(FlowRule rule, Event event) {
        AmountCalculation calc = rule.getAmountCalculation();
        
        switch (calc.getType()) {
            case DIRECT:
                return extractDirectAmount(calc.getFormula(), event);
                
            case PERCENTAGE:
                Money baseAmount = extractDirectAmount(calc.getBaseField(), event);
                BigDecimal percentage = new BigDecimal(calc.getPercentage());
                return baseAmount.multiply(percentage.divide(BigDecimal.valueOf(100)));
                
            case FORMULA:
                return evaluateFormula(calc.getFormula(), event);
                
            case LOOKUP:
                return lookupAmount(calc.getLookupTable(), calc.getLookupKey(), event);
                
            default:
                throw new UnsupportedOperationException("Unknown calculation type: " + calc.getType());
        }
    }
    
    private Money evaluateFormula(String formula, Event event) {
        // Use math expression evaluator
        ExpressionParser parser = new SpelExpressionParser();
        StandardEvaluationContext context = new StandardEvaluationContext(event.getEventData());
        
        BigDecimal result = parser.parseExpression(formula)
            .getValue(context, BigDecimal.class);
            
        return new Money(result, Currency.getInstance("INR"));
    }
}
```

#### 5.2.2 Scheduled Flow Execution (Temporal)

```java
@WorkflowInterface
public interface ScheduledFlowWorkflow {
    @WorkflowMethod
    void execute(Event event, MoneyFlow flow);
}

@Component
public class ScheduledFlowWorkflowImpl implements ScheduledFlowWorkflow {
    
    private final FlowProcessingService flowProcessingService;
    
    @Override
    public void execute(Event event, MoneyFlow flow) {
        // Parse schedule configuration
        ScheduleConfig schedule = flow.getScheduleConfig();
        
        LocalDate startDate = resolveStartDate(schedule, event);
        LocalDate endDate = resolveEndDate(schedule, event);
        
        LocalDate currentDate = startDate;
        while (!currentDate.isAfter(endDate)) {
            // Wait until the scheduled date
            Workflow.await(Duration.between(Instant.now(), currentDate.atStartOfDay()));
            
            // Execute flow for this period
            flowProcessingService.processFlowForDate(event, flow, currentDate);
            
            // Move to next scheduled date
            currentDate = calculateNextDate(currentDate, schedule.getFrequency());
        }
    }
}

// Example: Monthly earning schedule
public class MonthlyEarningWorkflow implements ScheduledFlowWorkflow {
    
    @Override
    public void execute(Event event, MoneyFlow flow) {
        PolicyData policy = extractPolicyData(event);
        
        LocalDate currentMonth = policy.getStartDate().withDayOfMonth(1);
        LocalDate endMonth = policy.getEndDate().withDayOfMonth(1);
        
        while (!currentMonth.isAfter(endMonth)) {
            // Wait until month end
            LocalDate monthEndDate = currentMonth.withDayOfMonth(
                currentMonth.lengthOfMonth()
            );
            
            Workflow.await(Duration.between(Instant.now(), monthEndDate.atTime(23, 59)));
            
            // Calculate and post monthly earning
            Money monthlyEarning = calculateMonthlyEarning(policy, currentMonth);
            
            flowProcessingService.postEarning(
                event.getTenantId(),
                policy.getPolicyNumber(),
                monthEndDate,
                monthlyEarning
            );
            
            // Next month
            currentMonth = currentMonth.plusMonths(1);
        }
    }
}
```

#### 5.2.3 Database Schema

```sql
-- Money Flow Configuration
CREATE TABLE money_flows (
    flow_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    product_id UUID,
    lob_id UUID,
    flow_code VARCHAR(100) NOT NULL,
    flow_name VARCHAR(255) NOT NULL,
    trigger_event VARCHAR(100) NOT NULL,
    execution_timing VARCHAR(50) NOT NULL, -- IMMEDIATE, SCHEDULED, CONDITIONAL
    schedule_config JSONB, -- For scheduled flows
    priority INT NOT NULL DEFAULT 100,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_flows_code UNIQUE (tenant_id, flow_code)
);

CREATE INDEX idx_flows_trigger ON money_flows(tenant_id, trigger_event, active);
CREATE INDEX idx_flows_product ON money_flows(product_id);

-- Flow Rules
CREATE TABLE flow_rules (
    rule_id UUID PRIMARY KEY,
    flow_id UUID NOT NULL REFERENCES money_flows(flow_id) ON DELETE CASCADE,
    sequence INT NOT NULL,
    rule_name VARCHAR(255),
    condition TEXT, -- Groovy/JavaScript expression
    debit_config JSONB NOT NULL,
    credit_config JSONB NOT NULL,
    amount_calculation JSONB NOT NULL,
    timing_config JSONB,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_flow_rules_sequence UNIQUE (flow_id, sequence)
);

CREATE INDEX idx_flow_rules_flow ON flow_rules(flow_id, sequence);

-- Example debit_config JSONB structure:
{
  "account_type": "CUSTOMER_RECEIVABLE",
  "account_resolution": "TEMPLATE",
  "account_template": "{{tenant_id}}_CUST_REC_{{event_data.customer_id}}",
  "account_id": null  -- or direct account_id
}

-- Example amount_calculation JSONB structure:
{
  "type": "PERCENTAGE",
  "base_field": "event_data.premium_amount",
  "percentage": 40.0,
  "formula": null
}

-- Scheduled Flow Executions
CREATE TABLE scheduled_executions (
    execution_id UUID PRIMARY KEY,
    flow_id UUID NOT NULL REFERENCES money_flows(flow_id),
    event_id UUID NOT NULL REFERENCES events(event_id),
    scheduled_date DATE NOT NULL,
    execution_status VARCHAR(50) NOT NULL, -- PENDING, COMPLETED, FAILED, CANCELLED
    executed_at TIMESTAMP,
    workflow_id VARCHAR(255),
    error_message TEXT,
    
    CONSTRAINT uk_scheduled_exec UNIQUE (flow_id, event_id, scheduled_date)
);

CREATE INDEX idx_scheduled_exec_date ON scheduled_executions(scheduled_date, execution_status);
```

---

### 5.3 Ledger Service

**Responsibility**: Post accounting entries and maintain ledger integrity

#### 5.3.1 Core Components

```java
@Service
public class LedgerService {
    
    private final LedgerRepository ledgerRepository;
    private final AccountBalanceService balanceService;
    private final LedgerValidator ledgerValidator;
    
    @KafkaListener(topics = "ledger-events", groupId = "ledger-service")
    @Transactional
    public void postTransaction(Transaction transaction) {
        try {
            // 1. Validate transaction
            ValidationResult validation = ledgerValidator.validate(transaction);
            if (!validation.isValid()) {
                throw new InvalidTransactionException(validation.getErrors());
            }
            
            // 2. Post ledger entries (atomic)
            List<LedgerEntry> entries = transaction.getEntries().stream()
                .map(this::createLedgerEntry)
                .collect(Collectors.toList());
            
            ledgerRepository.saveAll(entries);
            
            // 3. Update account balances
            balanceService.updateBalances(entries);
            
            // 4. Publish transaction posted event
            publishTransactionPostedEvent(transaction, entries);
            
            log.info("Transaction posted: {} with {} entries", 
                transaction.getTransactionId(), 
                entries.size());
                
        } catch (Exception e) {
            log.error("Failed to post transaction: {}", transaction.getTransactionId(), e);
            // Publish failure event for compensation
            publishTransactionFailedEvent(transaction, e);
            throw e;
        }
    }
    
    private LedgerEntry createLedgerEntry(AccountingEntry accountingEntry) {
        return LedgerEntry.builder()
            .entryId(UUID.randomUUID())
            .transactionId(accountingEntry.getTransactionId())
            .tenantId(TenantContext.getCurrentTenantId())
            .accountId(accountingEntry.getAccountId())
            .entryDate(accountingEntry.getEntryDate())
            .effectiveDate(accountingEntry.getEffectiveDate())
            .debitAmount(accountingEntry.getEntryType() == EntryType.DEBIT 
                ? accountingEntry.getAmount().getAmount() 
                : BigDecimal.ZERO)
            .creditAmount(accountingEntry.getEntryType() == EntryType.CREDIT 
                ? accountingEntry.getAmount().getAmount() 
                : BigDecimal.ZERO)
            .currency(accountingEntry.getAmount().getCurrency().getCurrencyCode())
            .dimensions(accountingEntry.getDimensions())
            .metadata(accountingEntry.getMetadata())
            .createdAt(Instant.now())
            .build();
    }
}

@Component
public class LedgerValidator {
    
    public ValidationResult validate(Transaction transaction) {
        List<String> errors = new ArrayList<>();
        
        // 1. Check double-entry balance
        BigDecimal totalDebits = transaction.getEntries().stream()
            .filter(e -> e.getEntryType() == EntryType.DEBIT)
            .map(e -> e.getAmount().getAmount())
            .reduce(BigDecimal.ZERO, BigDecimal::add);
            
        BigDecimal totalCredits = transaction.getEntries().stream()
            .filter(e -> e.getEntryType() == EntryType.CREDIT)
            .map(e -> e.getAmount().getAmount())
            .reduce(BigDecimal.ZERO, BigDecimal::add);
            
        if (totalDebits.compareTo(totalCredits) != 0) {
            errors.add("Transaction not balanced: Debits=" + totalDebits + 
                      ", Credits=" + totalCredits);
        }
        
        // 2. Check all accounts exist
        Set<UUID> accountIds = transaction.getEntries().stream()
            .map(AccountingEntry::getAccountId)
            .map(AccountId::getValue)
            .collect(Collectors.toSet());
            
        Set<UUID> existingAccounts = accountRepository.findAllById(accountIds)
            .stream()
            .map(Account::getAccountId)
            .collect(Collectors.toSet());
            
        Set<UUID> missingAccounts = new HashSet<>(accountIds);
        missingAccounts.removeAll(existingAccounts);
        
        if (!missingAccounts.isEmpty()) {
            errors.add("Unknown accounts: " + missingAccounts);
        }
        
        // 3. Check account currency consistency
        // ... additional validations
        
        return errors.isEmpty() 
            ? ValidationResult.valid() 
            : ValidationResult.invalid(errors);
    }
}

@Service
public class AccountBalanceService {
    
    private final RedisTemplate<String, AccountBalance> redisTemplate;
    private final AccountRepository accountRepository;
    
    public void updateBalances(List<LedgerEntry> entries) {
        Map<UUID, BigDecimal> balanceChanges = new HashMap<>();
        
        // Calculate net change per account
        for (LedgerEntry entry : entries) {
            UUID accountId = entry.getAccountId();
            BigDecimal change = entry.getDebitAmount().subtract(entry.getCreditAmount());
            
            // Adjust based on account balance type
            Account account = accountRepository.findById(accountId)
                .orElseThrow(() -> new AccountNotFoundException(accountId));
                
            if (account.getBalanceType() == BalanceType.CREDIT) {
                change = change.negate();
            }
            
            balanceChanges.merge(accountId, change, BigDecimal::add);
        }
        
        // Update cache (Redis) atomically
        for (Map.Entry<UUID, BigDecimal> change : balanceChanges.entrySet()) {
            String key = "balance:" + TenantContext.getCurrentTenantId() + ":" + change.getKey();
            
            redisTemplate.opsForValue().increment(key, change.getValue().doubleValue());
        }
    }
    
    public Money getBalance(UUID accountId) {
        String key = "balance:" + TenantContext.getCurrentTenantId() + ":" + accountId;
        
        // Try cache first
        Double balance = redisTemplate.opsForValue().get(key);
        
        if (balance == null) {
            // Calculate from ledger
            balance = calculateBalanceFromLedger(accountId);
            // Cache it
            redisTemplate.opsForValue().set(key, balance);
        }
        
        Account account = accountRepository.findById(accountId)
            .orElseThrow(() -> new AccountNotFoundException(accountId));
            
        return new Money(
            BigDecimal.valueOf(balance),
            Currency.getInstance(account.getCurrency())
        );
    }
    
    private Double calculateBalanceFromLedger(UUID accountId) {
        return ledgerRepository.calculateBalance(
            TenantContext.getCurrentTenantId(),
            accountId
        );
    }
}
```

#### 5.3.2 Database Schema

```sql
-- Ledger Entries (Partitioned by tenant and date)
CREATE TABLE ledger_entries (
    entry_id UUID NOT NULL,
    transaction_id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    account_id UUID NOT NULL,
    entry_date DATE NOT NULL,
    effective_date DATE NOT NULL,
    posting_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    debit_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    credit_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    currency VARCHAR(3) NOT NULL,
    dimensions JSONB,
    metadata JSONB,
    event_id UUID,
    flow_id UUID,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (tenant_id, entry_date, entry_id)
) PARTITION BY LIST (tenant_id);

-- Create partition for each tenant (managed dynamically)
-- CREATE TABLE ledger_entries_tenant_xxx PARTITION OF ledger_entries
-- FOR VALUES IN ('tenant-uuid-xxx');

-- Indexes
CREATE INDEX idx_ledger_transaction ON ledger_entries(transaction_id);
CREATE INDEX idx_ledger_account_date ON ledger_entries(account_id, entry_date DESC);
CREATE INDEX idx_ledger_effective_date ON ledger_entries(effective_date);
CREATE INDEX idx_ledger_dimensions ON ledger_entries USING GIN (dimensions);

-- Transaction Header
CREATE TABLE transactions (
    transaction_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    event_id UUID,
    flow_id UUID,
    transaction_date DATE NOT NULL,
    transaction_type VARCHAR(100),
    status VARCHAR(50) NOT NULL,
    total_amount NUMERIC(20, 4) NOT NULL,
    description TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    posted_at TIMESTAMP
);

CREATE INDEX idx_transactions_tenant_date ON transactions(tenant_id, transaction_date DESC);
CREATE INDEX idx_transactions_event ON transactions(event_id);

-- Balance Cache (complemented by Redis)
CREATE TABLE account_balances (
    tenant_id UUID NOT NULL,
    account_id UUID NOT NULL,
    balance NUMERIC(20, 4) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    last_updated TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (tenant_id, account_id)
);

-- Period Close Tracking
CREATE TABLE period_close (
    period_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    period_type VARCHAR(20) NOT NULL, -- MONTH, QUARTER, YEAR
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    closed_at TIMESTAMP,
    closed_by UUID,
    status VARCHAR(50) NOT NULL, -- OPEN, CLOSED, LOCKED
    
    CONSTRAINT uk_period_close UNIQUE (tenant_id, period_type, period_start)
);
```

#### 5.3.3 Ledger Query API

```java
@RestController
@RequestMapping("/api/v1/ledger")
public class LedgerController {
    
    private final LedgerService ledgerService;
    
    @GetMapping("/entries")
    public Page<LedgerEntryDTO> queryEntries(
        @RequestParam(required = false) UUID accountId,
        @RequestParam(required = false) LocalDate fromDate,
        @RequestParam(required = false) LocalDate toDate,
        @RequestParam(required = false) UUID transactionId,
        @RequestParam(required = false) Map<String, String> dimensions,
        Pageable pageable
    ) {
        LedgerQuery query = LedgerQuery.builder()
            .accountId(accountId)
            .fromDate(fromDate)
            .toDate(toDate)
            .transactionId(transactionId)
            .dimensions(dimensions)
            .build();
            
        return ledgerService.query(query, pageable);
    }
    
    @GetMapping("/accounts/{accountId}/balance")
    public AccountBalanceDTO getAccountBalance(
        @PathVariable UUID accountId,
        @RequestParam(required = false) LocalDate asOfDate
    ) {
        Money balance = asOfDate == null
            ? ledgerService.getCurrentBalance(accountId)
            : ledgerService.getBalanceAsOf(accountId, asOfDate);
            
        return AccountBalanceDTO.from(balance);
    }
    
    @GetMapping("/trial-balance")
    public TrialBalanceDTO getTrialBalance(
        @RequestParam LocalDate asOfDate
    ) {
        return ledgerService.generateTrialBalance(
            TenantContext.getCurrentTenantId(),
            asOfDate
        );
    }
}
```

---

### 5.4 Account Service

**Responsibility**: Manage chart of accounts and account operations

#### 5.4.1 Core Components

```java
@Service
public class AccountService {
    
    private final AccountRepository accountRepository;
    private final AccountValidator accountValidator;
    
    @Transactional
    public Account createAccount(CreateAccountRequest request) {
        // Validate account
        accountValidator.validateCreate(request);
        
        // Generate account code if not provided
        String accountCode = request.getAccountCode() != null
            ? request.getAccountCode()
            : generateAccountCode(request.getAccountType());
        
        Account account = Account.builder()
            .accountId(UUID.randomUUID())
            .tenantId(TenantContext.getCurrentTenantId())
            .accountCode(accountCode)
            .accountName(request.getAccountName())
            .accountType(request.getAccountType())
            .parentAccountId(request.getParentAccountId())
            .balanceType(determineBalanceType(request.getAccountType()))
            .currency(request.getCurrency())
            .dimensions(request.getDimensions())
            .isSystem(false)
            .active(true)
            .createdAt(Instant.now())
            .build();
            
        return accountRepository.save(account);
    }
    
    public ChartOfAccounts getChartOfAccounts(UUID tenantId) {
        List<Account> allAccounts = accountRepository.findByTenantId(tenantId);
        
        // Build hierarchy
        Map<UUID, Account> accountMap = allAccounts.stream()
            .collect(Collectors.toMap(Account::getAccountId, a -> a));
            
        List<AccountNode> rootNodes = allAccounts.stream()
            .filter(a -> a.getParentAccountId() == null)
            .map(a -> buildAccountTree(a, accountMap))
            .collect(Collectors.toList());
            
        return new ChartOfAccounts(rootNodes);
    }
    
    private AccountNode buildAccountTree(Account account, Map<UUID, Account> accountMap) {
        List<AccountNode> children = accountMap.values().stream()
            .filter(a -> account.getAccountId().equals(a.getParentAccountId()))
            .map(a -> buildAccountTree(a, accountMap))
            .collect(Collectors.toList());
            
        return new AccountNode(account, children);
    }
    
    @Transactional
    public Account createSubAccount(UUID parentAccountId, CreateSubAccountRequest request) {
        Account parent = accountRepository.findById(parentAccountId)
            .orElseThrow(() -> new AccountNotFoundException(parentAccountId));
            
        // Sub-account inherits certain properties from parent
        return createAccount(CreateAccountRequest.builder()
            .parentAccountId(parentAccountId)
            .accountType(parent.getAccountType())
            .accountName(request.getAccountName())
            .accountCode(generateSubAccountCode(parent, request))
            .currency(parent.getCurrency())
            .dimensions(mergeDimensions(parent.getDimensions(), request.getDimensions()))
            .build());
    }
}

// Pre-configured Chart of Accounts Template
@Component
public class ChartOfAccountsTemplate {
    
    public void initializeForTenant(UUID tenantId, LOBType lobType) {
        switch (lobType) {
            case MOTOR_INSURANCE:
                initializeMotorInsuranceAccounts(tenantId);
                break;
            case HEALTH_INSURANCE:
                initializeHealthInsuranceAccounts(tenantId);
                break;
            case LIFE_INSURANCE:
                initializeLifeInsuranceAccounts(tenantId);
                break;
            // ... other LOBs
        }
    }
    
    private void initializeMotorInsuranceAccounts(UUID tenantId) {
        // ASSETS
        createAccount(tenantId, "1000", "Assets", ASSET, null);
        createAccount(tenantId, "1100", "Cash & Bank", ASSET, "1000");
        createAccount(tenantId, "1200", "Investments", ASSET, "1000");
        createAccount(tenantId, "1300", "Reinsurance Receivables", ASSET, "1000");
        
        // LIABILITIES
        createAccount(tenantId, "2000", "Liabilities", LIABILITY, null);
        createAccount(tenantId, "2100", "Premium Reserves", LIABILITY, "2000");
        createAccount(tenantId, "2101", "Unearned Premium Reserve", LIABILITY, "2100");
        createAccount(tenantId, "2102", "Advance Premium", LIABILITY, "2100");
        createAccount(tenantId, "2200", "Claim Reserves", LIABILITY, "2000");
        createAccount(tenantId, "2300", "Tax Payables", LIABILITY, "2000");
        
        // REVENUE
        createAccount(tenantId, "4000", "Revenue", REVENUE, null);
        createAccount(tenantId, "4100", "Gross Written Premium", REVENUE, "4000");
        createAccount(tenantId, "4200", "Premium Earned", REVENUE, "4000");
        createAccount(tenantId, "4300", "Investment Income", REVENUE, "4000");
        
        // EXPENSES
        createAccount(tenantId, "5000", "Expenses", EXPENSE, null);
        createAccount(tenantId, "5100", "Claims Expense", EXPENSE, "5000");
        createAccount(tenantId, "5200", "Commission Expense", EXPENSE, "5000");
        createAccount(tenantId, "5300", "RI Premium Ceded", EXPENSE, "5000");
        createAccount(tenantId, "5400", "Operating Expenses", EXPENSE, "5000");
    }
}
```

#### 5.4.2 Database Schema

```sql
-- Accounts
CREATE TABLE accounts (
    account_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    account_code VARCHAR(50) NOT NULL,
    account_name VARCHAR(255) NOT NULL,
    account_type VARCHAR(50) NOT NULL,
    parent_account_id UUID REFERENCES accounts(account_id),
    balance_type VARCHAR(20) NOT NULL, -- DEBIT, CREDIT
    currency VARCHAR(3) NOT NULL DEFAULT 'INR',
    dimensions JSONB,
    is_system BOOLEAN NOT NULL DEFAULT FALSE,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_accounts_code UNIQUE (tenant_id, account_code),
    CONSTRAINT chk_account_type CHECK (account_type IN ('ASSET', 'LIABILITY', 'EQUITY', 'REVENUE', 'EXPENSE'))
);

CREATE INDEX idx_accounts_tenant ON accounts(tenant_id, active);
CREATE INDEX idx_accounts_parent ON accounts(parent_account_id);
CREATE INDEX idx_accounts_type ON accounts(account_type);

-- Account Dimensions (for filtering)
CREATE TABLE account_dimensions (
    dimension_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    dimension_name VARCHAR(100) NOT NULL,
    dimension_values JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_dimension_name UNIQUE (tenant_id, dimension_name)
);

-- Example dimensions:
-- LOB: ["motor", "health", "life"]
-- Product: ["comprehensive-motor", "third-party", "term-life"]
-- Geography: ["mumbai", "delhi", "bangalore"]
-- Channel: ["direct", "agent", "broker", "partner"]
```

---

### 5.5 Reporting Service

**Responsibility**: Generate financial reports and analytics

#### 5.5.1 Report Types & Templates

```java
public enum ReportType {
    // Insurance Specific
    GROSS_WRITTEN_PREMIUM,
    NET_WRITTEN_PREMIUM,
    PREMIUM_EARNED,
    UNEARNED_PREMIUM_RESERVE,
    COMMISSION_REPORT,
    REINSURANCE_REPORT,
    TAX_REPORT,
    
    // Financial Statements
    TRIAL_BALANCE,
    PROFIT_AND_LOSS,
    BALANCE_SHEET,
    CASH_FLOW,
    
    // Partner Reports
    PARTNER_WALLET_STATEMENT,
    PARTNER_GWP_REPORT,
    PARTNER_COMMISSION_REPORT,
    
    // Regulatory
    IRDAI_REVENUE_ACCOUNT,
    IRDAI_BALANCE_SHEET,
    IRDAI_SCHEDULES,
    
    // Custom
    CUSTOM_REPORT
}

@Service
public class ReportingService {
    
    private final LedgerRepository ledgerRepository;
    private final AccountRepository accountRepository;
    private final ReportTemplateRepository templateRepository;
    private final ReportCache reportCache;
    
    public ReportData generateReport(ReportRequest request) {
        // Check cache first
        String cacheKey = buildCacheKey(request);
        ReportData cached = reportCache.get(cacheKey);
        if (cached != null) {
            return cached;
        }
        
        // Generate report
        ReportTemplate template = templateRepository.findByType(request.getReportType())
            .orElseThrow(() -> new ReportTemplateNotFoundException(request.getReportType()));
            
        ReportData data = switch (request.getReportType()) {
            case GROSS_WRITTEN_PREMIUM -> generateGWPReport(request);
            case UNEARNED_PREMIUM_RESERVE -> generateUPRReport(request);
            case PARTNER_WALLET_STATEMENT -> generatePartnerWalletStatement(request);
            case TRIAL_BALANCE -> generateTrialBalance(request);
            // ... other reports
            default -> throw new UnsupportedReportException(request.getReportType());
        };
        
        // Cache result
        reportCache.put(cacheKey, data, Duration.ofMinutes(15));
        
        return data;
    }
    
    // GWP Report
    private ReportData generateGWPReport(ReportRequest request) {
        LocalDate fromDate = request.getFromDate();
        LocalDate toDate = request.getToDate();
        
        // Query ledger for GWP accounts
        String query = """
            SELECT 
                COALESCE(dimensions->>'lob', 'TOTAL') as lob,
                COALESCE(dimensions->>'product', 'TOTAL') as product,
                COALESCE(dimensions->>'partner', 'TOTAL') as partner,
                SUM(credit_amount) as gwp
            FROM ledger_entries
            WHERE tenant_id = :tenantId
                AND account_id IN (
                    SELECT account_id FROM accounts 
                    WHERE tenant_id = :tenantId 
                    AND account_code LIKE '4100%'  -- GWP accounts
                )
                AND entry_date BETWEEN :fromDate AND :toDate
            GROUP BY GROUPING SETS (
                (dimensions->>'lob', dimensions->>'product', dimensions->>'partner'),
                (dimensions->>'lob', dimensions->>'product'),
                (dimensions->>'lob'),
                ()
            )
            ORDER BY lob, product, partner
        """;
        
        List<Map<String, Object>> results = jdbcTemplate.queryForList(
            query,
            Map.of(
                "tenantId", request.getTenantId(),
                "fromDate", fromDate,
                "toDate", toDate
            )
        );
        
        return ReportData.builder()
            .reportType(ReportType.GROSS_WRITTEN_PREMIUM)
            .parameters(request)
            .data(results)
            .generatedAt(Instant.now())
            .build();
    }
    
    // Partner Wallet Statement
    private ReportData generatePartnerWalletStatement(ReportRequest request) {
        UUID partnerId = request.getPartnerId();
        
        // Get partner wallet account
        Partner partner = partnerRepository.findById(partnerId)
            .orElseThrow(() -> new PartnerNotFoundException(partnerId));
            
        UUID walletAccountId = partner.getWalletAccountId();
        
        // Get opening balance
        Money openingBalance = ledgerRepository.getBalanceAsOf(
            walletAccountId, 
            request.getFromDate().minusDays(1)
        );
        
        // Get transactions
        List<LedgerEntry> entries = ledgerRepository.findByAccountAndDateRange(
            walletAccountId,
            request.getFromDate(),
            request.getToDate()
        );
        
        // Build statement
        List<WalletTransaction> transactions = entries.stream()
            .map(entry -> WalletTransaction.builder()
                .date(entry.getEntryDate())
                .description(entry.getMetadata().get("description"))
                .debit(entry.getDebitAmount())
                .credit(entry.getCreditAmount())
                .balance(calculateRunningBalance(entry))
                .build())
            .collect(Collectors.toList());
            
        // Calculate summary
        WalletSummary summary = WalletSummary.builder()
            .openingBalance(openingBalance)
            .totalDeposits(sumCredits(entries))
            .totalWithdrawals(sumDebits(entries))
            .closingBalance(ledgerRepository.getCurrentBalance(walletAccountId))
            .build();
            
        return ReportData.builder()
            .reportType(ReportType.PARTNER_WALLET_STATEMENT)
            .parameters(request)
            .data(Map.of(
                "summary", summary,
                "transactions", transactions
            ))
            .generatedAt(Instant.now())
            .build();
    }
}
```

#### 5.5.2 Analytics Database (TimescaleDB)

```sql
-- Create hypertable for time-series data
CREATE TABLE premium_analytics (
    time TIMESTAMPTZ NOT NULL,
    tenant_id UUID NOT NULL,
    lob VARCHAR(100),
    product_id UUID,
    partner_id UUID,
    geography VARCHAR(100),
    
    -- Metrics
    gwp NUMERIC(20, 4),
    nwp NUMERIC(20, 4),
    premium_earned NUMERIC(20, 4),
    upr NUMERIC(20, 4),
    commission NUMERIC(20, 4),
    ri_premium_ceded NUMERIC(20, 4),
    
    -- Dimensions
    dimensions JSONB
);

SELECT create_hypertable('premium_analytics', 'time');

-- Create continuous aggregates for performance
CREATE MATERIALIZED VIEW premium_daily
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 day', time) AS day,
    tenant_id,
    lob,
    product_id,
    SUM(gwp) as total_gwp,
    SUM(nwp) as total_nwp,
    SUM(premium_earned) as total_earned,
    AVG(upr) as avg_upr
FROM premium_analytics
GROUP BY day, tenant_id, lob, product_id;

-- Monthly aggregates
CREATE MATERIALIZED VIEW premium_monthly
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 month', time) AS month,
    tenant_id,
    lob,
    SUM(gwp) as total_gwp,
    SUM(nwp) as total_nwp,
    SUM(premium_earned) as total_earned
FROM premium_analytics
GROUP BY month, tenant_id, lob;

-- Refresh policy
SELECT add_continuous_aggregate_policy('premium_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

---

## 6. Database Design

### 6.1 Database Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   DATABASE LAYER                         │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Events DB   │  │  Flows DB    │  │ Ledger DB    │  │
│  │ (PostgreSQL) │  │ (PostgreSQL) │  │(PostgreSQL)  │  │
│  │              │  │              │  │ Partitioned  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Accounts DB  │  │ Analytics DB │  │  Cache       │  │
│  │ (PostgreSQL) │  │(TimescaleDB) │  │  (Redis)     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Complete Schema Diagram

```sql
-- =====================================================
-- TENANT & CONFIGURATION
-- =====================================================

CREATE TABLE tenants (
    tenant_id UUID PRIMARY KEY,
    tenant_code VARCHAR(50) NOT NULL UNIQUE,
    tenant_name VARCHAR(255) NOT NULL,
    tenant_type VARCHAR(50) NOT NULL, -- INSURANCE_COMPANY, PARTNER, etc.
    settings JSONB,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE lines_of_business (
    lob_id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL REFERENCES tenants(tenant_id),
    lob_code VARCHAR(50) NOT NULL,
    lob_name VARCHAR(255) NOT NULL,
    lob_type VARCHAR(100) NOT NULL, -- MOTOR, HEALTH, LIFE, TRAVEL, etc.
    config JSONB,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_lob_code UNIQUE (tenant_id, lob_code)
);

CREATE TABLE products (
    product_id UUID PRIMARY KEY,
    lob_id UUID NOT NULL REFERENCES lines_of_business(lob_id),
    product_code VARCHAR(50) NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    product_type VARCHAR(100),
    premium_config JSONB, -- Premium calculation rules
    ri_config JSONB, -- Reinsurance configuration
    commission_config JSONB, -- Commission structure
    tax_config JSONB, -- Tax configuration
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uk_product_code UNIQUE (lob_id, product_code)
);

-- =====================================================
-- COMPLETE SCHEMA CONTINUED IN NEXT MESSAGE
-- =====================================================
```

[Continuing with complete schema in next response due to length...]

Would you like me to continue with:
1. Complete database schema
2. API specifications (OpenAPI)
3. Insurance-specific LOB implementations
4. Admin UI design
5. Deployment architecture