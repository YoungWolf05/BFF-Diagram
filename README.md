# BFF Architecture for Insurance Quotation and Payment

## Overview

This repository contains the solution design for a Backend for Frontend (BFF) architecture that integrates with Quotation and Payment microservices to support:

- **Customer Portal** - End users purchase policies directly
- **Agent Portal** - Insurance agents purchase policies on behalf of customers

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Clients
        Mobile[Mobile Portal]
        Web[Web Portal]
    end

    subgraph Identity
        IdP[Identity Provider]
    end

    subgraph Edge
        WAF[WAF]
        APIGW[API Gateway]
    end

    subgraph BFF
        CustomerBFF[Customer BFF]
        AgentBFF[Agent BFF]
    end

    subgraph Services
        UserSvc[User Service]
        QuoteSvc[Quotation Microservice]
        PaymentSvc[Payment Microservice]
    end

    subgraph UserDataStore[User DB]
        UserTable[(users)]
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

    subgraph Observability
        Logs[Log Aggregator]
        Metrics[Metrics Collector]
        Tracing[Tracing Backend]
        Alerting[Alerting]
    end

    Mobile -->|login| IdP
    Web -->|login| IdP

    Mobile -->|API request| WAF
    Web -->|API request| WAF
    WAF --> APIGW

    APIGW --> CustomerBFF
    APIGW --> AgentBFF

    CustomerBFF --> UserSvc
    CustomerBFF --> QuoteSvc
    CustomerBFF --> PaymentSvc

    AgentBFF --> UserSvc
    AgentBFF --> QuoteSvc
    AgentBFF --> PaymentSvc

    UserSvc --> UserTable

    QuoteSvc --> QuoteTable
    QuoteSvc --> QuoteOutbox

    PaymentSvc --> PaymentTable
    PaymentSvc --> PaymentOutbox

    PaymentSvc --> PaymentGateway
    PaymentGateway -->|webhook| PaymentSvc

    QuoteOutbox --> Kafka
    PaymentOutbox --> Kafka

    Kafka --> QuoteSvc

    APIGW -.->|logs| Logs
    CustomerBFF -.->|logs| Logs
    AgentBFF -.->|logs| Logs
    UserSvc -.->|logs| Logs
    QuoteSvc -.->|logs| Logs
    PaymentSvc -.->|logs| Logs

    APIGW -.->|metrics| Metrics
    CustomerBFF -.->|metrics| Metrics
    AgentBFF -.->|metrics| Metrics
    UserSvc -.->|metrics| Metrics
    QuoteSvc -.->|metrics| Metrics
    PaymentSvc -.->|metrics| Metrics

    CustomerBFF -.->|traces| Tracing
    AgentBFF -.->|traces| Tracing
    UserSvc -.->|traces| Tracing
    QuoteSvc -.->|traces| Tracing
    PaymentSvc -.->|traces| Tracing

    Metrics -.-> Alerting
    Logs -.-> Alerting
```

## Components

| Component | Type | Purpose |
|-----------|------|---------|
| Mobile Portal | Client | Mobile app for customers and agents |
| Web Portal | Client | Web app for customers and agents |
| Identity Provider | Identity | User authentication and token issuance |
| WAF | Edge | Security - block attacks |
| API Gateway | Edge | JWT validation, routing, rate limiting |
| Customer BFF | BFF | Serve customer portal |
| Agent BFF | BFF | Serve agent portal |
| User Service | Microservice | Manage user profiles |
| Quotation Microservice | Microservice | Manage quotes and premiums |
| Payment Microservice | Microservice | Manage payments |
| Payment Gateway | External | Process payments |
| Kafka | Messaging | Event-driven communication |
| Observability Stack | Observability | Logs, metrics, traces, alerting |

## Key Design Decisions

| Decision | Reason |
|----------|--------|
| Two BFFs | Different access rules for customer and agent |
| Outbox pattern | Atomic database and event operations |
| JWT validated at API Gateway | No need to call IdP on every request |
| Service-to-service tokens | Secure internal communication |
| PII masking | Compliance with data protection |
| Distributed tracing | End-to-end request visibility |

## Documentation

See [Solution-Design.md](Solution-Design.md) for the full design document including:

- Component responsibilities
- User authentication flow
- Role-based access control
- Service-to-service authentication
- Outbox pattern implementation
- Kafka event flow
- PII compliance strategy
- Observability strategy

## Files

| File | Description |
|------|-------------|
| [README.md](README.md) | This file |
| [BFF.mmd](BFF.mmd) | Mermaid diagram source |
| [Solution-Design.md](Solution-Design.md) | Full solution design document |
