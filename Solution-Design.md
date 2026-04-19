# BFF Solution Design for Customer and Agent Portals

## 1. Components in Scope

| Component | Type |
|-----------|------|
| Mobile Portal | Client |
| Web Portal | Client |
| Identity Provider | Identity |
| WAF | Edge |
| API Gateway | Edge |
| Customer BFF | BFF |
| Agent BFF | BFF |
| User Service | Microservice |
| Quotation Microservice | Microservice |
| Payment Microservice | Microservice |
| User DB | Database |
| Quote DB | Database |
| Payment DB | Database |
| Payment Gateway | External |
| Kafka | Messaging |

## 2. Architecture Diagram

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

    Mobile -->|login| IdP
    Web -->|login| IdP

    Mobile -->|API request| WAF
    Web -->|API request| WAF
    WAF --> APIGW

    APIGW -->|validate JWT and route| CustomerBFF
    APIGW -->|validate JWT and route| AgentBFF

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
```

## 3. Component Responsibilities

### 3.1 Identity Provider

| Responsibility |
|----------------|
| Authenticate users with username and password |
| Enforce MFA for agents |
| Issue access tokens and refresh tokens |
| Provide public keys for JWT validation |

### 3.2 Edge Layer

| Component | Responsibility |
|-----------|----------------|
| WAF | Block attacks, SQL injection, XSS, rate limiting |
| API Gateway | Validate JWT, route to BFFs, load balance |

### 3.3 BFF Layer

| Component | Responsibility |
|-----------|----------------|
| Customer BFF | Serve customer portal and enforce customer-only access |
| Agent BFF | Serve agent portal and enforce agent delegation rules |

### 3.4 Microservices

| Component | Responsibility |
|-----------|----------------|
| User Service | Manage user profiles for customers and agents |
| Quotation Microservice | Manage quote lifecycle and premium calculation |
| Payment Microservice | Manage payment intent and payment gateway integration |

### 3.5 Databases

| Database | Tables | Purpose |
|----------|--------|---------|
| User DB | users | Store customer and agent profiles |
| Quote DB | quotes, quote_outbox | Store quotes and outbox events |
| Payment DB | payments, payment_outbox | Store payments and outbox events |

### 3.6 External

| Component | Responsibility |
|-----------|----------------|
| Payment Gateway | Authorize and capture payments |

### 3.7 Messaging

| Component | Responsibility |
|-----------|----------------|
| Kafka | Carry events between microservices |

## 4. User Authentication

### 4.1 Login Flow

| Step | Action |
|------|--------|
| 1 | User opens Mobile or Web Portal |
| 2 | Portal redirects to Identity Provider |
| 3 | User enters username and password |
| 4 | Agent enters MFA code |
| 5 | IdP validates credentials |
| 6 | IdP returns access token and refresh token |
| 7 | Portal stores tokens securely |

### 4.2 API Call Flow

| Step | Action |
|------|--------|
| 1 | Portal sends request with Bearer token |
| 2 | WAF inspects and forwards request |
| 3 | API Gateway validates JWT using IdP public keys |
| 4 | API Gateway routes to correct BFF based on role |
| 5 | BFF extracts user claims and validates access |

### 4.3 Token Contents

| Claim | Description |
|-------|-------------|
| sub | User ID |
| role | customer or agent |
| aud | Audience |
| exp | Expiry time |
| iss | Issuer URL |

### 4.4 Customer vs Agent

| Aspect | Customer | Agent |
|--------|----------|-------|
| MFA | Optional | Mandatory |
| Role | customer | agent |
| Access | Own data only | Delegated customer data |

## 5. Role Based Access

### 5.1 API Gateway Level

| Check | Description |
|-------|-------------|
| JWT signature | Validate using IdP public keys |
| JWT expiry | Reject expired tokens |
| Role | Route based on role claim |

### 5.2 BFF Level

| BFF | Check |
|-----|-------|
| Customer BFF | Customer can only access own quotes and payments |
| Agent BFF | Agent can only access delegated customers |

## 6. User Service

### 6.1 Purpose

The User Service manages user profile data separately from the Identity Provider.

| Data | Description |
|------|-------------|
| Customer profile | Name, email, phone, address |
| Agent profile | Name, email, agency ID, permissions |
| Delegation | Which agents can access which customers |

### 6.2 Why Separate from IdP

| Reason |
|--------|
| IdP handles authentication only |
| User Service handles business data |
| Cleaner separation of concerns |
| User Service can be called by BFFs for profile data |

### 6.3 User Service Endpoints

| Endpoint | Purpose |
|----------|---------|
| GET /users/{id} | Get user profile |
| PUT /users/{id} | Update user profile |
| GET /agents/{id}/customers | Get customers delegated to agent |
| POST /agents/{id}/customers | Delegate customer to agent |

## 7. Service-to-Service Authentication

### 7.1 How It Works

| Step | Action |
|------|--------|
| 1 | BFF authenticates to IdP using client credentials |
| 2 | BFF receives service token |
| 3 | BFF calls microservice with service token |
| 4 | Microservice validates service token |
| 5 | Microservice checks caller is allowed BFF |

### 7.2 User Context

BFF passes user context as headers:

| Header | Value |
|--------|-------|
| X-User-Id | User ID from JWT |
| X-User-Role | customer or agent |
| X-Agent-Id | Agent ID if agent |

## 8. Outbox Pattern

### 8.1 How It Works

| Step | Action |
|------|--------|
| 1 | Service starts database transaction |
| 2 | Service writes business data |
| 3 | Service writes event to outbox table |
| 4 | Transaction commits |
| 5 | Relay reads outbox and publishes to Kafka |

### 8.2 Outbox Tables

| Database | Outbox Table |
|----------|--------------|
| Quote DB | quote_outbox |
| Payment DB | payment_outbox |

## 9. Kafka Events

### 9.1 Topics

| Topic | Publisher | Consumer |
|-------|-----------|----------|
| quote-events | Quotation Microservice | Future consumers |
| payment-events | Payment Microservice | Quotation Microservice |

### 9.2 Key Events

| Event | Meaning |
|-------|---------|
| PaymentAuthorized | Payment succeeded |
| PaymentFailed | Payment failed |

## 10. Request Flows

### 10.1 Customer Purchase Flow

| Step | Action |
|------|--------|
| 1 | Customer logs in via IdP |
| 2 | Portal sends request with token to WAF |
| 3 | WAF forwards to API Gateway |
| 4 | API Gateway validates JWT and routes to Customer BFF |
| 5 | Customer BFF validates customer owns the resource |
| 6 | Customer BFF calls User Service for profile |
| 7 | Customer BFF calls Quotation Microservice for quote |
| 8 | Customer BFF calls Payment Microservice for payment |
| 9 | Payment Microservice calls Payment Gateway |
| 10 | Payment Microservice publishes event to Kafka |
| 11 | Quotation Microservice consumes event and updates quote |

### 10.2 Agent Purchase Flow

| Step | Action |
|------|--------|
| 1 | Agent logs in via IdP with MFA |
| 2 | Portal sends request with token to WAF |
| 3 | WAF forwards to API Gateway |
| 4 | API Gateway validates JWT and routes to Agent BFF |
| 5 | Agent BFF calls User Service to check delegation |
| 6 | Agent BFF validates agent can act for customer |
| 7 | Agent BFF calls Quotation Microservice for quote |
| 8 | Agent BFF calls Payment Microservice for payment |
| 9 | Payment Microservice calls Payment Gateway |
| 10 | Payment Microservice publishes event to Kafka |
| 11 | Quotation Microservice consumes event and updates quote |

## 11. Network Boundaries

| Zone | Components |
|------|------------|
| Public | WAF, API Gateway |
| Private | BFFs, Microservices, Databases, Kafka |

## 12. Why No Separate Load Balancer

| Reason |
|--------|
| API Gateway handles load balancing to BFF instances |
| Cloud WAF services include load balancing |
| Reduces unnecessary components |
| Simpler architecture |

## 13. PII Compliance

### 13.1 What is PII

PII (Personally Identifiable Information) includes:

| Data Type | Examples |
|-----------|----------|
| Identity | Name, NRIC, passport number, date of birth |
| Contact | Email, phone number, address |
| Financial | Bank account, credit card number |
| Insurance | Policy number, health information |

### 13.2 PII in This System

| Component | PII Stored |
|-----------|------------|
| User Service | Name, email, phone, address |
| Quotation Microservice | Customer name, DOB, address, vehicle info |
| Payment Microservice | Masked card number, billing address |

### 13.3 Data Protection at Rest

| Control | Implementation |
|---------|----------------|
| Database encryption | Enable TDE (Transparent Data Encryption) |
| Field-level encryption | Encrypt sensitive fields like NRIC, DOB |
| Key management | Use cloud KMS (AWS KMS, Azure Key Vault) |
| Access control | Database users with least privilege |

### 13.4 Data Protection in Transit

| Control | Implementation |
|---------|----------------|
| HTTPS | TLS 1.2 or higher for all traffic |
| Internal TLS | mTLS between microservices |
| Certificate management | Auto-rotate certificates |

### 13.5 Data Minimization

| Control | Implementation |
|---------|----------------|
| Collect only needed data | Do not ask for unnecessary PII |
| Mask in responses | Return masked NRIC, masked card number |
| Mask in logs | Never log full PII |
| Mask in Kafka events | Use IDs, not full PII in events |

### 13.6 PII Masking Examples

| Field | Raw Value | Masked Value |
|-------|-----------|--------------|
| NRIC | S1234567A | ****567A |
| Email | john@example.com | j***@example.com |
| Phone | 91234567 | ****4567 |
| Card | 4111111111111111 | ************1111 |

### 13.7 Access Control

| Control | Implementation |
|---------|----------------|
| Authentication | All users must authenticate via IdP |
| Authorization | Role-based access at BFF level |
| Data ownership | Customers access own data only |
| Delegation | Agents access only delegated customers |
| Audit | Log all PII access |

### 13.8 Audit Logging

| Event | Data Logged |
|-------|-------------|
| PII viewed | User ID, resource ID, timestamp |
| PII updated | User ID, resource ID, fields changed, timestamp |
| PII exported | User ID, resource ID, reason, timestamp |
| Login | User ID, IP address, timestamp, success/fail |

### 13.9 Audit Log Storage

| Requirement | Implementation |
|-------------|----------------|
| Immutable | Write-once storage, no deletes |
| Retention | Keep for regulatory period (e.g., 7 years) |
| Separate storage | Audit logs in separate database |
| Access restricted | Only compliance team can access |

### 13.10 Data Retention

| Data Type | Retention Period | Action After |
|-----------|------------------|--------------|
| Active customer | Indefinite | N/A |
| Inactive customer | 7 years | Anonymize or delete |
| Payment records | 7 years | Archive then delete |
| Audit logs | 7 years | Archive then delete |

### 13.11 Right to Deletion

| Step | Action |
|------|--------|
| 1 | Customer requests deletion |
| 2 | Verify customer identity |
| 3 | Check if data can be deleted (legal holds) |
| 4 | Delete from User Service |
| 5 | Anonymize in Quotation and Payment |
| 6 | Log deletion event |

### 13.12 Payment Data (PCI-DSS)

| Control | Implementation |
|---------|----------------|
| No card storage | Never store full card number |
| Tokenization | Use Payment Gateway tokens |
| Hosted payment page | Redirect to Payment Gateway for card entry |
| Mask card number | Store only last 4 digits |

### 13.13 PII Compliance Checklist

| Area | Control | Status |
|------|---------|--------|
| Encryption at rest | Database TDE enabled | Required |
| Encryption in transit | TLS 1.2+ everywhere | Required |
| Field encryption | Sensitive fields encrypted | Required |
| Masking in logs | PII masked in all logs | Required |
| Masking in responses | PII masked in API responses | Required |
| Access audit | All PII access logged | Required |
| Data minimization | Only needed PII collected | Required |
| Right to deletion | Deletion process implemented | Required |
| Retention policy | Data retention enforced | Required |
| Payment tokenization | No card storage | Required |

### 13.14 PII Flow in Architecture

| Step | PII Handling |
|------|--------------|
| Portal to WAF | HTTPS encrypted |
| WAF to API Gateway | HTTPS encrypted |
| API Gateway to BFF | Internal TLS |
| BFF to Microservice | Internal TLS, PII in body |
| Microservice to DB | Encrypted connection, encrypted storage |
| Microservice to Kafka | No raw PII, use IDs only |
| Logs | PII masked before logging |

## 14. Summary of Design Decisions

| Decision | Reason |
|----------|--------|
| No CDN for API calls | CDN is for static assets only |
| No separate Load Balancer | API Gateway handles load balancing |
| Separate IdP from User Service | IdP for auth, User Service for business data |
| JWT validated locally at API Gateway | No need to call IdP on every request |
| Two BFFs | Different access rules for customer and agent |
| Outbox pattern | Atomic database and event operations |
| Kafka for events | Decouple microservices |
| User Service | Centralized user and delegation data |
| Encryption at rest | Protect PII in databases |
| Encryption in transit | Protect PII over network |
| PII masking | Never expose full PII in logs or responses |
| Audit logging | Track all PII access for compliance |
| Payment tokenization | Avoid storing card data |
