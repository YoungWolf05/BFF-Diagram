# BFF Solution Design for Customer and Agent Portals

## 1. Components in Scope

- `Mobile Portal`
- `Web Portal`
- `CDN`
- `WAF`
- `Load Balancer`
- `API Gateway`
- `Customer BFF`
- `Agent BFF`
- `Quotation Microservice`
- `Payment Microservice`
- `Quote DB`
- `Payment DB`
- `Payment Gateway`
- `Kafka`
- `Outbox Pattern`

## 2. Architecture Diagram

```mermaid
flowchart LR
    subgraph Clients
        Mobile[Mobile Portal]
        Web[Web Portal]
    end

    subgraph Edge
        CDN[CDN]
        WAF[WAF]
        LB[Load Balancer]
        APIGW[API Gateway]
    end

    subgraph BFF Layer
        CustomerBFF[Customer BFF]
        AgentBFF[Agent BFF]
    end

    subgraph Domain Services
        QuoteSvc[Quotation Microservice]
        PaymentSvc[Payment Microservice]
    end

    subgraph QuoteDataStore[Quote DB]
        QuoteTable[(quotes)]
        QuoteOutbox[(quote_outbox)]
    end

    subgraph PaymentDataStore[Payment DB]
        PaymentTable[(payments)]
        PaymentOutbox[(payment_outbox)]
    end

    subgraph External
        PaymentGateway[Payment Gateway]
    end

    subgraph Messaging
        Kafka[Kafka]
    end

    Mobile -->|HTTPS| CDN
    Web -->|HTTPS| CDN
    CDN --> WAF
    WAF --> LB
    LB --> APIGW

    APIGW -->|/customer/*| CustomerBFF
    APIGW -->|/agent/*| AgentBFF

    CustomerBFF -->|service token + HTTP| QuoteSvc
    CustomerBFF -->|service token + HTTP| PaymentSvc
    AgentBFF -->|service token + HTTP| QuoteSvc
    AgentBFF -->|service token + HTTP| PaymentSvc

    QuoteSvc -->|single transaction| QuoteTable
    QuoteSvc -->|single transaction| QuoteOutbox

    PaymentSvc -->|single transaction| PaymentTable
    PaymentSvc -->|single transaction| PaymentOutbox

    PaymentSvc -->|authorize/capture| PaymentGateway
    PaymentGateway -->|webhook| PaymentSvc

    QuoteOutbox -->|relay publishes| Kafka
    PaymentOutbox -->|relay publishes| Kafka

    Kafka -->|payment events| QuoteSvc
```

## 3. Component Responsibilities

### 3.1 Edge Layer

| Component | Responsibility |
|-----------|----------------|
| `CDN` | Cache static assets. Forward API requests. Reduce latency. |
| `WAF` | Block OWASP Top 10 attacks, bots, and malicious payloads. |
| `Load Balancer` | Distribute traffic across API Gateway instances. Health checks. |
| `API Gateway` | Route requests. Validate JWT. Enforce rate limits. Route `/customer/*` to Customer BFF. Route `/agent/*` to Agent BFF. |

### 3.2 BFF Layer

| Component | Responsibility |
|-----------|----------------|
| `Customer BFF` | Serve customer portal. Validate customer role. Customer can only access own data. Call microservices using service token. Shape responses for mobile/web. |
| `Agent BFF` | Serve agent portal. Validate agent role. Validate on-behalf access. Call microservices using service token. Shape responses for agent UI. |

### 3.3 Domain Services Layer

| Component | Responsibility |
|-----------|----------------|
| `Quotation Microservice` | Own quote lifecycle. Calculate premium. Persist to Quote DB. Publish quote events via outbox. Consume payment events from Kafka. |
| `Payment Microservice` | Own payment lifecycle. Create payment intent. Call Payment Gateway. Handle webhooks. Persist to Payment DB. Publish payment events via outbox. |

### 3.4 Data Stores

| Database | Tables | Responsibility |
|----------|--------|----------------|
| `Quote DB` | `quotes`, `quote_outbox` | Store quote data. Outbox table holds unpublished quote events. Both written in single transaction. |
| `Payment DB` | `payments`, `payment_outbox` | Store payment data. Outbox table holds unpublished payment events. Both written in single transaction. |

### 3.5 External

| Component | Responsibility |
|-----------|----------------|
| `Payment Gateway` | Authorize and capture payments. Return result via sync response or webhook. |

### 3.6 Messaging

| Component | Responsibility |
|-----------|----------------|
| `Kafka` | Decouple services. Carry payment events to Quotation Microservice. Enable eventual consistency. |

## 4. Request Flow

### 4.1 Customer Purchase Flow

```text
1. Mobile/Web Portal sends HTTPS request
2. CDN forwards to WAF
3. WAF inspects and forwards to Load Balancer
4. Load Balancer routes to API Gateway
5. API Gateway validates JWT, checks customer role, routes to Customer BFF
6. Customer BFF validates customer owns the resource
7. Customer BFF calls Quotation Microservice (with service token) to create/get quote
8. Customer BFF calls Payment Microservice (with service token) to create payment intent
9. Payment Microservice calls Payment Gateway
10. Payment Gateway returns result or sends webhook
11. Payment Microservice persists result and publishes event to Kafka via outbox
12. Quotation Microservice consumes payment event and updates quote status
```

### 4.2 Agent Purchase Flow

```text
1. Mobile/Web Portal sends HTTPS request
2. CDN forwards to WAF
3. WAF inspects and forwards to Load Balancer
4. Load Balancer routes to API Gateway
5. API Gateway validates JWT, checks agent role, routes to Agent BFF
6. Agent BFF validates agent can act on behalf of customer
7. Agent BFF calls Quotation Microservice (with service token) to create/update quote
8. Agent BFF calls Payment Microservice (with service token) to create payment intent
9. Payment Microservice calls Payment Gateway
10. Payment Gateway returns result or sends webhook
11. Payment Microservice persists result and publishes event to Kafka via outbox
12. Quotation Microservice consumes payment event and updates quote status
```

## 5. Role Based Access

RBAC is not a separate service. It is enforced at two layers:

### 5.1 API Gateway

- Validate JWT signature and expiry
- Check token has required role for route
- `/customer/*` requires `customer` role
- `/agent/*` requires `agent` role
- Apply rate limits

### 5.2 BFF

- `Customer BFF`: customer can only access own quotes and payments
- `Agent BFF`: agent can only access customers within permitted agency or delegation

## 6. Service-to-Service Authentication

BFFs call microservices using service tokens, not user tokens.

```text
BFF authenticates to identity provider using client credentials
BFF receives service access token with audience = quotation-api or payment-api
BFF sends Authorization: Bearer <service-token> to microservice
Microservice validates token, checks client_id is customer-bff or agent-bff
Microservice rejects all other callers
```

This ensures:

- Microservices are not publicly accessible
- Only trusted BFFs can call them
- User identity is passed as context, not as auth

## 7. Outbox Pattern

The outbox is a table inside the same database as the service data.

### 7.1 How It Works

```text
1. Service starts DB transaction
2. Service writes business data (quote or payment)
3. Service writes event to outbox table in same transaction
4. Transaction commits
5. Outbox relay reads outbox table
6. Outbox relay publishes event to Kafka
7. Outbox relay marks event as published
```

### 7.2 Why It Matters

Without outbox:

- DB commit can succeed but Kafka publish can fail
- Results in inconsistent state

With outbox:

- DB commit and event creation are atomic
- Relay retries until Kafka publish succeeds
- Guarantees eventual delivery

### 7.3 Outbox Table Location

| Database | Outbox Table | Business Table |
|----------|--------------|----------------|
| Quote DB | `quote_outbox` | `quotes` |
| Payment DB | `payment_outbox` | `payments` |

The outbox table **must** be in the same database as the business table. This is what makes the pattern work.

### 7.4 Outbox Relay

The relay is a background process that:

1. Polls the outbox table for unpublished events
2. Publishes each event to Kafka
3. Marks the event as published (or deletes it)
4. Retries on failure

The relay can be:

- A background thread in the same service
- A separate sidecar process
- A CDC-based connector (e.g., Debezium)

## 8. Kafka Event Flow

Kafka carries events between services.

### 8.1 Topics

| Topic | Publisher | Consumer |
|-------|-----------|----------|
| `quote-events` | Quotation Microservice | (future consumers) |
| `payment-events` | Payment Microservice | Quotation Microservice |

### 8.2 Key Events

| Event | Meaning |
|-------|---------|
| `PaymentAuthorized` | Payment succeeded. Quote can be marked as purchased. |
| `PaymentFailed` | Payment failed. Quote remains unpurchased. |

### 8.3 Consumer Rules

- Partition by `quoteId` for ordering
- Consumer must be idempotent
- Use dead-letter topic for poison messages

## 9. Network Boundaries

```text
Public Internet
    |
    v
  CDN (public)
    |
    v
  WAF (public edge)
    |
    v
  Load Balancer (public edge)
    |
    v
  API Gateway (public edge, terminates auth)
    |
    v
  -------- private network boundary --------
    |
    v
  Customer BFF / Agent BFF (private)
    |
    v
  Quotation Microservice / Payment Microservice (private)
    |
    v
  Quote DB / Payment DB (private)
    |
    v
  Kafka (private)
```

Only CDN, WAF, Load Balancer, and API Gateway are exposed publicly.

Everything else is internal only.

## 10. Summary of Corrections Made

| Original Issue | Correction |
|----------------|------------|
| RBAC shown as separate service | Removed. RBAC is a capability inside API Gateway and BFFs. |
| Outbox shown as separate component | Removed. Outbox is a table inside Quote DB and Payment DB. |
| Kafka shown with database symbol | Changed to regular node. Kafka is a message broker. |
| Load Balancer placed after API Gateway | Moved before API Gateway. LB distributes to APIGW instances. |
| Kafka pushing quote events to Payment Microservice | Removed. Payment service does not need quote events. |
| Missing service-to-service auth | Added. BFFs use service tokens to call microservices. |
