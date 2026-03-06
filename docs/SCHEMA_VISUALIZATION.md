# Medimatch – Database Schema Visualization

> Complete schema design for Admin Panel, Customer Portal, Pharmacy Portal, Surveys, Matching Engine, and Script/Quote workflows.

---

## 1. High-Level Entity Relationship Overview

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              MEDIMATCH CORE DOMAINS                                       │
├──────────────┬──────────────┬──────────────┬──────────────┬──────────────┬──────────────┤
│   AUTH &     │   SURVEY     │   PROVIDER   │   PHARMACY   │   SCRIPT &   │   MATCHING   │
│   USERS      │   BUILDER    │   MGMT       │   MGMT       │   QUOTE      │   ENGINE     │
├──────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ • Admins     │ • Surveys    │ • Providers  │ • Pharmacies │ • Scripts    │ • Matching   │
│ • Customers  │ • Questions  │ • Categories │ • Pharmacy   │ • Quotes     │   Sessions   │
│ • Pharmacy   │ • Responses  │ • States     │   Users      │ • Invitations│ • Weights    │
│   Users      │ • Versions   │ • Pricing    │ │             │ • Consents   │ • Hard       │
│ • Roles      │   │          │ • SLA        │ │             │ │             │   Filters │
│ • Audit Log  │   │          │ • Compliance │ │             │ │             │ • Penalties │
└──────────────┴──────────────┴──────────────┴──────────────┴──────────────┴──────────────┘
```

---

## 2. Mermaid ER Diagrams (by Domain)

### 2.1 Auth & Users Domain

```mermaid
erDiagram
    ADMIN_USER ||--o{ ADMIN_ROLE : "has"
    ADMIN_USER ||--o{ AUDIT_LOG : "performs"
    ADMIN_USER ||--o{ LOGIN_ATTEMPT : "has"
    
    CUSTOMER ||--o{ SCRIPT : "uploads"
    CUSTOMER ||--o{ SURVEY_RESPONSE : "submits"
    CUSTOMER ||--o{ REVIEW : "writes"
    CUSTOMER ||--o{ CONSENT_LOG : "consents"
    
    PHARMACY_USER ||--o| PHARMACY : "belongs_to"
    PHARMACY_USER ||--o{ LOGIN_ATTEMPT : "has"
    
    ADMIN_USER {
        uuid id PK
        string email UK
        string password_hash
        string role FK
        enum status
        timestamp last_login
        timestamp created_at
        timestamp updated_at
    }
    
    ADMIN_ROLE {
        uuid id PK
        string name
        json permissions
    }
    
    CUSTOMER {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        string phone
        enum status
        timestamp email_verified_at
        timestamp last_login
        timestamp created_at
        timestamp updated_at
    }
    
    PHARMACY_USER {
        uuid id PK
        uuid pharmacy_id FK
        string email UK
        string password_hash
        enum status
        timestamp last_login
        timestamp created_at
        timestamp updated_at
    }
    
    LOGIN_ATTEMPT {
        uuid id PK
        string email
        string entity_type
        uuid entity_id
        boolean success
        string ip_address
        timestamp created_at
    }
    
    AUDIT_LOG {
        uuid id PK
        uuid actor_id FK
        string actor_type
        string action
        string entity_type
        uuid entity_id
        json previous_value
        json new_value
        string reason
        string ip_address
        timestamp created_at
    }
    
    CONSENT_LOG {
        uuid id PK
        uuid customer_id FK
        string consent_type
        uuid entity_id
        boolean consented
        timestamp created_at
        string ip_address
    }
```

---

### 2.2 Categories & Survey Domain

```mermaid
erDiagram
    CATEGORY ||--o{ SURVEY : "has"
    CATEGORY ||--o{ PROVIDER_CATEGORY : "links"
    CATEGORY ||--o{ PHARMACY_CATEGORY : "links"
    
    SURVEY ||--o{ SURVEY_VERSION : "has"
    SURVEY_VERSION ||--o{ SURVEY_QUESTION : "contains"
    SURVEY_QUESTION ||--o{ SURVEY_QUESTION_OPTION : "has"
    SURVEY_QUESTION ||--o{ SURVEY_CONDITIONAL_LOGIC : "has"
    
    SURVEY_RESPONSE ||--o{ SURVEY_RESPONSE_ANSWER : "contains"
    SURVEY_RESPONSE }o--|| SURVEY_VERSION : "responds_to"
    SURVEY_RESPONSE }o--|| CUSTOMER : "by"
    
    CATEGORY {
        uuid id PK
        string name
        string slug UK
        string description
        boolean active
        int display_order
        timestamp created_at
        timestamp updated_at
    }
    
    SURVEY {
        uuid id PK
        uuid category_id FK
        string name
        string slug UK
        enum status
        timestamp created_at
        timestamp updated_at
    }
    
    SURVEY_VERSION {
        uuid id PK
        uuid survey_id FK
        int version_number
        enum status
        timestamp published_at
        timestamp archived_at
        timestamp created_at
        timestamp updated_at
    }
    
    SURVEY_QUESTION {
        uuid id PK
        uuid survey_version_id FK
        string field_key UK
        string display_label
        string helper_text
        enum question_type
        boolean required
        json validation_rules
        int display_order
        timestamp created_at
        timestamp updated_at
    }
    
    SURVEY_QUESTION_OPTION {
        uuid id PK
        uuid survey_question_id FK
        string value
        string label
        int display_order
    }
    
    SURVEY_CONDITIONAL_LOGIC {
        uuid id PK
        uuid survey_question_id FK
        string source_field_key
        string operator
        json value
        string action
        uuid target_question_id
    }
    
    SURVEY_RESPONSE {
        uuid id PK
        uuid survey_version_id FK
        uuid customer_id FK
        uuid category_id FK
        enum status
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }
    
    SURVEY_RESPONSE_ANSWER {
        uuid id PK
        uuid survey_response_id FK
        uuid survey_question_id FK
        json value
        timestamp created_at
    }
```

---

### 2.3 Provider Domain

```mermaid
erDiagram
    PROVIDER ||--o{ PROVIDER_CATEGORY : "serves"
    PROVIDER ||--o{ PROVIDER_STATE : "serves"
    PROVIDER ||--o{ PROVIDER_PRICING : "has"
    PROVIDER ||--o{ PROVIDER_SLA : "has"
    PROVIDER ||--o{ PROVIDER_SERVICE_CAPABILITY : "has"
    PROVIDER ||--o{ PROVIDER_ELIGIBILITY_CONSTRAINT : "has"
    PROVIDER ||--o{ PROVIDER_RANKING_ADJUSTMENT : "has"
    
    PROVIDER }o--o{ CATEGORY : "via"
    
    PROVIDER {
        uuid id PK
        string name
        string slug UK
        string logo_url
        enum status
        decimal performance_score
        decimal dispute_rate
        decimal completion_rate
        decimal avg_response_time_hours
        int ranking_adjustment
        timestamp created_at
        timestamp updated_at
    }
    
    PROVIDER_CATEGORY {
        uuid id PK
        uuid provider_id FK
        uuid category_id FK
        boolean active
    }
    
    PROVIDER_STATE {
        uuid id PK
        uuid provider_id FK
        string state_code
        boolean active
    }
    
    PROVIDER_PRICING {
        uuid id PK
        uuid provider_id FK
        uuid category_id FK
        decimal min_price
        decimal max_price
        string currency
    }
    
    PROVIDER_SLA {
        uuid id PK
        uuid provider_id FK
        uuid category_id FK
        string turnaround_type
        int hours
    }
    
    PROVIDER_SERVICE_CAPABILITY {
        uuid id PK
        uuid provider_id FK
        string consult_type
        boolean medicare_accepted
        json age_range
    }
    
    PROVIDER_ELIGIBILITY_CONSTRAINT {
        uuid id PK
        uuid provider_id FK
        string constraint_type
        json constraint_value
    }
    
    PROVIDER_RANKING_ADJUSTMENT {
        uuid id PK
        uuid provider_id FK
        decimal adjustment_value
        string reason
        uuid admin_id FK
        timestamp created_at
    }
```

---

### 2.4 Pharmacy Domain

```mermaid
erDiagram
    PHARMACY ||--o{ PHARMACY_STATE : "serves"
    PHARMACY ||--o{ PHARMACY_CATEGORY : "supports"
    PHARMACY ||--o{ PHARMACY_USER : "has"
    PHARMACY ||--o{ QUOTE : "submits"
    PHARMACY ||--o{ SCRIPT_INVITATION : "receives"
    
    PHARMACY {
        uuid id PK
        string name
        string slug UK
        enum status
        decimal avg_response_time_hours
        decimal win_rate
        decimal dispute_rate
        int total_invitations
        int total_quotes_submitted
        int total_quotes_won
        timestamp created_at
        timestamp updated_at
    }
    
    PHARMACY_STATE {
        uuid id PK
        uuid pharmacy_id FK
        string state_code
        boolean active
    }
    
    PHARMACY_CATEGORY {
        uuid id PK
        uuid pharmacy_id FK
        uuid category_id FK
        boolean active
    }
```

---

### 2.5 Script & Quote Domain

```mermaid
erDiagram
    SCRIPT ||--o{ SCRIPT_FILE : "has"
    SCRIPT ||--o{ SCRIPT_CONSENT : "has"
    SCRIPT ||--o{ SCRIPT_INVITATION : "generates"
    SCRIPT ||--o{ QUOTE : "receives"
    
    SCRIPT_INVITATION ||--o| QUOTE : "can_submit"
    
    SCRIPT }o--|| CUSTOMER : "uploaded_by"
    
    QUOTE }o--|| PHARMACY : "submitted_by"
    QUOTE }o--|| SCRIPT_INVITATION : "for"
    
    SCRIPT {
        uuid id PK
        string script_id UK
        uuid customer_id FK
        uuid category_id FK
        enum status
        string medication_name
        string strength
        string quantity
        int repeats
        string delivery_state
        string delivery_postcode
        timestamp expiry_at
        timestamp locked_at
        uuid locked_quote_id
        timestamp created_at
        timestamp updated_at
    }
    
    SCRIPT_FILE {
        uuid id PK
        uuid script_id FK
        string file_path
        string file_type
        int file_size_bytes
        string encryption_key
        timestamp created_at
    }
    
    SCRIPT_CONSENT {
        uuid id PK
        uuid script_id FK
        uuid customer_id FK
        string consent_type
        boolean consented
        timestamp created_at
        string ip_address
    }
    
    SCRIPT_INVITATION {
        uuid id PK
        uuid script_id FK
        uuid pharmacy_id FK
        enum status
        timestamp sent_at
        timestamp viewed_at
        timestamp expiry_at
        timestamp created_at
        timestamp updated_at
    }
    
    QUOTE {
        uuid id PK
        string quote_id UK
        uuid script_id FK
        uuid pharmacy_id FK
        uuid script_invitation_id FK
        decimal total_price
        decimal delivery_fee
        string dispatch_time
        timestamp expiry_at
        enum status
        timestamp submitted_at
        timestamp locked_at
        timestamp created_at
        timestamp updated_at
    }
```

---

### 2.6 Matching Engine Domain

```mermaid
erDiagram
    MATCHING_SESSION ||--o{ MATCHING_SESSION_PROVIDER : "evaluates"
    MATCHING_SESSION }o--|| SURVEY_RESPONSE : "from"
    MATCHING_SESSION }o--|| CATEGORY : "for"
    
    MATCHING_WEIGHT_CONFIG ||--o{ MATCHING_WEIGHT_CONFIG_HISTORY : "versioned"
    
    MATCHING_SESSION {
        uuid id PK
        string session_id UK
        uuid survey_response_id FK
        uuid category_id FK
        uuid customer_id FK
        enum status
        timestamp created_at
    }
    
    MATCHING_SESSION_PROVIDER {
        uuid id PK
        uuid matching_session_id FK
        uuid provider_id FK
        decimal eligibility_score
        decimal performance_score
        decimal price_score
        decimal turnaround_score
        decimal final_weighted_score
        int rank_position
        timestamp created_at
    }
    
    MATCHING_WEIGHT_CONFIG {
        uuid id PK
        decimal eligibility_weight
        decimal performance_weight
        decimal price_weight
        decimal turnaround_weight
        uuid updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    
    HARD_FILTER_CONFIG {
        uuid id PK
        boolean category_match_required
        boolean state_match_required
        boolean age_eligibility_check
        boolean active_provider_only
        json state_match_tooltip
        uuid updated_by FK
        timestamp updated_at
    }
    
    PERFORMANCE_PENALTY_RULE {
        uuid id PK
        string rule_type
        decimal threshold_value
        decimal penalty_percent
        uuid updated_by FK
        timestamp created_at
        timestamp updated_at
    }
```

---

### 2.7 Reviews & Activity Domain

```mermaid
erDiagram
    REVIEW }o--|| CUSTOMER : "by"
    REVIEW }o--o{ PROVIDER : "for"
    REVIEW }o--o{ PHARMACY : "for"
    
    ACTIVITY_FEED {
        uuid id PK
        string entity_type
        uuid entity_id
        string actor_type
        uuid actor_id
        string action
        string entity_type
        uuid entity_id
        json metadata
        timestamp created_at
    }
    
    REVIEW {
        uuid id PK
        uuid customer_id FK
        uuid provider_id FK
        uuid pharmacy_id FK
        uuid script_id FK
        int star_rating
        string comment
        enum status
        timestamp moderated_at
        timestamp created_at
        timestamp updated_at
    }
```

---

### 2.8 Settings & Configuration Domain

```mermaid
erDiagram
    LEGAL_CONTENT_BLOCK {
        uuid id PK
        string block_key UK
        string content
        text content_html
        timestamp updated_at
    }
    
    EMAIL_TEMPLATE {
        uuid id PK
        string template_key UK
        string subject
        text body_html
        text body_text
        timestamp updated_at
    }
    
    SCRIPT_RETENTION_POLICY {
        uuid id PK
        int retention_days
        timestamp updated_at
        uuid updated_by FK
    }
    
    PASSWORD_RESET_TOKEN {
        uuid id PK
        string email
        string entity_type
        uuid entity_id
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp created_at
    }
```

---

## 3. Cross-Domain Relationship Map

```mermaid
flowchart TB
    subgraph Auth
        ADMIN_USER
        CUSTOMER
        PHARMACY_USER
    end
    
    subgraph Content
        CATEGORY
        SURVEY
        SURVEY_RESPONSE
    end
    
    subgraph Providers
        PROVIDER
    end
    
    subgraph Pharmacy
        PHARMACY
    end
    
    subgraph Scripts
        SCRIPT
        QUOTE
        SCRIPT_INVITATION
    end
    
    subgraph Matching
        MATCHING_SESSION
    end
    
    CUSTOMER --> SURVEY_RESPONSE
    SURVEY_RESPONSE --> MATCHING_SESSION
    CATEGORY --> SURVEY
    CATEGORY --> PROVIDER
    CATEGORY --> PHARMACY
    CATEGORY --> SCRIPT
    
    CUSTOMER --> SCRIPT
    SCRIPT --> SCRIPT_INVITATION
    PHARMACY --> SCRIPT_INVITATION
    SCRIPT_INVITATION --> QUOTE
    PHARMACY --> QUOTE
    SCRIPT --> QUOTE
    
    PROVIDER --> MATCHING_SESSION
```

---

## 4. State Machine Diagrams

### 4.1 Survey State Machine

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published: publish
    Published --> Archived: archive
    Published --> Published: clone_to_new_version
```

### 4.2 Script State Machine

```mermaid
stateDiagram-v2
    [*] --> Uploaded
    Uploaded --> UnderReview: admin_review
    UnderReview --> InvitingQuotes: approve
    InvitingQuotes --> Locked: customer_selects_quote
    InvitingQuotes --> Expired: timeout
    Locked --> Fulfilled: pharmacy_fulfills
    Locked --> Disputed: customer_dispute
    InvitingQuotes --> Cancelled: admin_cancel
    Uploaded --> Cancelled: admin_cancel
```

### 4.3 Quote State Machine

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Locked: customer_selects
    Submitted --> NotSelected: customer_selects_other
    Submitted --> Expired: timeout
    Submitted --> Cancelled: script_cancelled
    Locked --> Fulfilled: pharmacy_fulfills
    Locked --> Disputed: dispute_raised
```

### 4.4 Provider State Machine

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Paused: admin_pause
    Active --> Suspended: admin_suspend
    Paused --> Active: admin_activate
    Suspended --> Active: super_admin_approve
```

---

## 5. Index Strategy for Performance

| Table | Index | Purpose |
|-------|-------|---------|
| `audit_log` | `(entity_type, entity_id)`, `(actor_id, created_at)`, `(created_at)` | Audit queries, filtering |
| `survey_response` | `(customer_id, status)`, `(category_id, completed_at)` | Dashboard, reports |
| `script` | `(customer_id, status)`, `(status, expiry_at)` | Customer dash, expiry checks |
| `quote` | `(script_id)`, `(pharmacy_id, status)`, `(status, expiry_at)` | Quote comparison, pharmacy dash |
| `script_invitation` | `(pharmacy_id, status)`, `(script_id)` | Pharmacy invitations |
| `matching_session_provider` | `(matching_session_id)`, `(provider_id)` | Matching logs |
| `login_attempt` | `(email, entity_type, created_at)` | Lockout logic |

---

## 6. Suggested Implementation Order

1. **Phase 1 – Auth & Core**
   - `admin_user`, `admin_role`, `customer`, `pharmacy_user`, `pharmacy`
   - `audit_log`, `login_attempt`, `consent_log`, `password_reset_token`

2. **Phase 2 – Content & Survey**
   - `category`, `survey`, `survey_version`, `survey_question`, `survey_question_option`
   - `survey_response`, `survey_response_answer`, `survey_conditional_logic`

3. **Phase 3 – Providers**
   - `provider`, `provider_category`, `provider_state`, `provider_pricing`
   - `provider_sla`, `provider_service_capability`, `provider_eligibility_constraint`

4. **Phase 4 – Script & Quote**
   - `script`, `script_file`, `script_consent`

5. **Phase 5 – Invitations & Quotes**
   - `script_invitation`, `quote`

6. **Phase 6 – Matching**
   - `matching_session`, `matching_session_provider`
   - `matching_weight_config`, `hard_filter_config`, `performance_penalty_rule`

7. **Phase 7 – Reviews & Settings**
   - `review`, `activity_feed`
   - `legal_content_block`, `email_template`, `script_retention_policy`

---

## 7. Key Concurrency & Integrity Rules

| Scenario | Rule | Implementation |
|----------|------|----------------|
| Provider edit lock | Second admin sees banner | `provider_edit_lock` table with `locked_by`, `locked_at` |
| Quote locking | Atomic transaction | DB transaction + lock row |
| Script expiry | Validate before selection | Check `expiry_at > NOW()` in query |
| Survey publish | Lock structure | `survey_version.status = 'published'` prevents edits |
| Duplicate quote | Prevent | Unique constraint on `(script_invitation_id, pharmacy_id)` |

---

## 8. Master Entity Map (Simplified)

Single-page view of core entities and how they connect:

```mermaid
flowchart LR
    subgraph Users
        A[AdminUser]
        C[Customer]
        P[PharmacyUser]
        PH[Pharmacy]
    end

    subgraph Content
        CAT[Category]
        S[Survey]
        SV[SurveyVersion]
        SQ[SurveyQuestion]
    end

    subgraph Responses
        SR[SurveyResponse]
        M[Provider]
    end

    subgraph ScriptFlow
        SCR[Script]
        SI[ScriptInvitation]
        Q[Quote]
    end

    subgraph Matching
        MS[MatchingSession]
        MSP[MatchingSessionProvider]
    end

    CAT --> S --> SV --> SQ
    C --> SR
    SV --> SR
    SR --> MS
    MS --> MSP
    M --> MSP

    C --> SCR
    CAT --> SCR
    SCR --> SI
    PH --> SI
    SI --> Q
    PH --> Q
    SCR --> Q
```

---

*Generated from Medimatch specification. Use for schema design and implementation planning.*
