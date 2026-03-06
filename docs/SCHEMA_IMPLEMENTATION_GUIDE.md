# Medimatch Schema Implementation Guide

> How to implement and link all schemas in a manageable way.

---

## 1. Domain Boundaries & Module Structure

Organize the schema into **bounded contexts** to keep it manageable:

```
prisma/
├── schema.prisma          # Main schema (or split by domain)
└── migrations/

domains/
├── auth/                  # Admin, Customer, Pharmacy users
├── content/               # Categories, Surveys
├── provider/              # Telehealth providers
├── pharmacy/              # Pharmacies
├── script/                # Scripts, Invitations, Quotes
├── matching/              # Matching engine
└── shared/                # Audit, Settings, Notifications
```

---

## 2. Linking Strategy

### 2.1 Polymorphic vs Explicit FKs

| Use Case | Approach | Example |
|----------|----------|---------|
| Audit log (actor can be admin/customer) | Polymorphic `actor_type` + `actor_id` | `actor_type: 'AdminUser'`, `actor_id: uuid` |
| Review (for provider OR pharmacy) | Two optional FKs | `provider_id?`, `pharmacy_id?` |
| Activity feed | Polymorphic `entity_type` + `entity_id` | Generic event log |
| Most other relations | Explicit FK | `script.customer_id` → `customer.id` |

### 2.2 Soft Delete vs Hard Delete

- **Soft delete**: `AdminUser`, `Customer`, `Provider`, `Pharmacy` → use `deleted_at`
- **Hard delete**: `AuditLog`, `LoginAttempt` → never delete (compliance)
- **Archive**: `SurveyVersion` → `archived_at` instead of delete

### 2.3 Versioning Strategy

| Entity | Versioning | How |
|--------|------------|-----|
| Survey | Yes | `SurveyVersion` with `version_number` |
| Matching Weights | Yes | `MatchingWeightConfigHistory` |
| Email Templates | No | Overwrite, keep in audit |
| Legal Content | No | Overwrite, keep in audit |

---

## 3. Critical Foreign Key Dependencies

```
Category (root for content)
  ├── Survey
  ├── ProviderCategory
  ├── PharmacyCategory
  └── Script

Customer (root for customer actions)
  ├── SurveyResponse
  ├── Script
  ├── Review
  └── ConsentLog

SurveyResponse (bridge to matching)
  └── MatchingSession

Script (root for script flow)
  ├── ScriptFile
  ├── ScriptConsent
  ├── ScriptInvitation
  └── Quote

ScriptInvitation (bridge pharmacy ↔ script)
  └── Quote (one quote per invitation)
```

---

## 4. Unique Constraints for Data Integrity

```sql
-- Prevent duplicate quotes per invitation
UNIQUE (script_invitation_id, pharmacy_id) ON quote

-- Prevent duplicate survey responses per customer/session (if needed)
UNIQUE (survey_version_id, customer_id, session_token) ON survey_response

-- One active matching config
UNIQUE (is_active) WHERE is_active = true ON matching_weight_config

-- Provider edit lock
UNIQUE (provider_id) WHERE locked_at > NOW() ON provider_edit_lock
```

---

## 5. Transaction Boundaries

| Operation | Tables Involved | Transaction Required |
|-----------|-----------------|----------------------|
| Quote selection (lock) | `quote`, `script`, other `quote` rows | Yes – atomic |
| Script cancellation | `script`, `quote`, `script_invitation` | Yes |
| Survey publish | `survey_version`, `survey_question` (lock) | Yes |
| Provider bulk pause | `provider` (multiple rows) | Yes |
| Add user + send invite | `admin_user`, `audit_log`, email queue | Yes |

---

## 6. Recommended Prisma Schema Split (Optional)

For very large schemas, use Prisma's multi-file schema (Prisma 5+):

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// Import domain schemas
```

Then in `schema/auth.prisma`:

```prisma
model AdminUser {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String   @map("password_hash")
  roleId       String   @map("role_id")
  status       AdminStatus @default(ACTIVE)
  lastLoginAt  DateTime? @map("last_login_at")
  createdAt    DateTime @default(now()) @map("created_at")
  updatedAt    DateTime @updatedAt @map("updated_at")

  role         AdminRole @relation(fields: [roleId], references: [id])
  auditLogs    AuditLog[]
  loginAttempts LoginAttempt[]

  @@map("admin_users")
}

enum AdminStatus {
  ACTIVE
  DEACTIVATED
  LOCKED
}
```

---

## 7. Migration Order (Resolve Dependencies)

1. `admin_role` (no deps)
2. `admin_user` (depends: admin_role)
3. `category` (no deps)
4. `customer` (no deps)
5. `pharmacy` (no deps)
6. `pharmacy_user` (depends: pharmacy)
7. `survey`, `survey_version` (depends: category)
8. `survey_question`, `survey_question_option` (depends: survey_version)
9. `provider` (no deps)
10. `provider_category`, `provider_state`, etc. (depends: provider, category)
11. `survey_response`, `survey_response_answer` (depends: survey_version, customer)
12. `matching_session`, `matching_session_provider` (depends: survey_response, provider)
13. `script` (depends: customer, category)
14. `script_file`, `script_consent` (depends: script)
15. `script_invitation` (depends: script, pharmacy)
16. `quote` (depends: script, pharmacy, script_invitation)
17. `review` (depends: customer, provider?, pharmacy?)
18. `audit_log`, `login_attempt`, `consent_log` (depends: various)
19. `matching_weight_config`, `hard_filter_config`, `performance_penalty_rule`
20. `legal_content_block`, `email_template`, `script_retention_policy`

---

## 8. Quick Reference: Entity Count by Domain

| Domain | Entities | Main Bridge Tables |
|--------|----------|---------------------|
| Auth | 6 | `audit_log`, `login_attempt` |
| Content | 9 | `survey_response` → matching |
| Provider | 8 | `provider_category`, `provider_state` |
| Pharmacy | 4 | `pharmacy_category`, `pharmacy_state` |
| Script | 5 | `script_invitation` → quote |
| Matching | 5 | `matching_session_provider` |
| Settings | 6 | — |

**Total: ~43 core tables** (excluding junction tables and history tables)

---

*Use this guide alongside `SCHEMA_VISUALIZATION.md` for implementation.*
