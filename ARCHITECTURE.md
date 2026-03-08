# ARCHITECTURE.md

## Overview

This repository contains a production-oriented monorepo for a legal SaaS platform for lawyers in Ukraine.

The platform includes:

- AI assistant for legal research and drafting
- Legal knowledge base
- Provider-based ingestion/update architecture for external legal sources
- Subscription billing with monthly and yearly plans
- Public news and articles
- Editorial/admin tooling
- Multilingual frontend
- Docker-first local development

The system must be easy to run locally and easy to extend.

---

## High-Level Architecture

The solution should be organized into three main runtime areas:

1. **Web/API**
   - public HTTP API
   - authentication
   - content APIs
   - assistant APIs
   - admin APIs
   - billing APIs

2. **Background processing**
   - source synchronization
   - reparse jobs
   - indexing jobs
   - notifications and digests
   - maintenance jobs

3. **Frontend**
   - public marketing/content area
   - authenticated lawyer workspace
   - admin/editor area

---

## Monorepo Direction

A practical repository structure may look like this:

```text
/
  docker-compose.yml
  .env.example
  README.md
  PROMPT.md
  ARCHITECTURE.md
  DELIVERY_CHECKLIST.md

  /backend
    /src
      /LegalPlatform.Domain
      /LegalPlatform.Application
      /LegalPlatform.Infrastructure
      /LegalPlatform.Web
      /LegalPlatform.BackgroundJobs
      /LegalPlatform.SourceContracts
      /LegalPlatform.SourceOrchestrator
      /LegalPlatform.SourceProviders.Common
      /LegalPlatform.SourceProviders.Rada
      /LegalPlatform.SourceProviders.Court
      /LegalPlatform.Search
      /LegalPlatform.Tests

  /frontend
    package.json
    vite.config.ts
    /src
      /app
      /pages
      /features
      /entities
      /shared
```

This structure can be refined, but the boundaries must remain clear.

---

## Backend Architecture

### Architectural style

Use a **Modular Monolith** with clean internal boundaries.

Core internal layers:

- **Domain**
- **Application**
- **Infrastructure**
- **Web**
- **BackgroundJobs**
- **SourceContracts**
- **SourceOrchestrator**
- **SourceProviders**
- **Search**

### Layer responsibilities

#### Domain
Contains:
- aggregates
- value objects
- enums
- domain services
- business rules
- core entities

Examples:
- User
- Subscription
- Plan
- LegalDocument
- LegalDocumentVersion
- CourtDecision
- SourceDefinition
- SourceSyncJob
- NewsArticle
- LawyerArticle
- Author
- MonitoringSubscription

#### Application
Contains:
- use cases
- commands/queries
- DTOs
- validation
- orchestration interfaces
- authorization policies at application boundary

Examples:
- CreateArticle
- PublishNews
- RunSourceSync
- AskAssistant
- CreateSubscription
- UpdateLanguagePreferences

#### Infrastructure
Contains:
- persistence
- repositories
- external service adapters
- auth implementation
- email implementation
- billing provider adapters
- logging setup helpers
- raw snapshot storage
- search implementation adapters

#### Web
Contains:
- API controllers/endpoints
- Program.cs
- DI bootstrapping
- OpenAPI/Swagger
- auth configuration
- health endpoints
- ProblemDetails handling

#### BackgroundJobs
Contains:
- hosted services or job runners
- sync schedulers
- digest generation
- reindex/reparse runners
- notification dispatchers

#### SourceContracts
Contains stable contracts for external-source ingestion:
- provider interfaces
- canonical models
- fetch/parse/normalize contracts
- sync context models
- provider health models

#### SourceOrchestrator
Contains:
- orchestration of provider execution
- retry flow
- sync job lifecycle
- fallback handling
- reparse flow
- provider resolution

#### SourceProviders.*
Contains isolated adapters for specific external sources.

Examples:
- Rada provider
- Court practice provider
- Constitutional court provider later
- mock/dev providers if needed

#### Search
Contains:
- chunking
- embeddings abstraction
- indexing abstraction
- retrieval abstraction
- reranking abstraction if implemented
- answer composition support

---

## Provider-Based Ingestion Architecture

The ingestion subsystem must isolate unstable third-party source logic from the core application.

### Core principle

The core platform must never depend directly on:
- HTML selectors
- external API response shapes
- source-specific pagination rules
- source-specific anti-bot quirks

Those details belong only inside source providers.

### Required abstractions

Implement contracts similar to:

- `ISourceProvider`
- `ISourceDiscoveryProvider`
- `ISourceFetchProvider`
- `ISourceParseProvider`
- `ISourceNormalizeProvider`
- `ISourceProviderResolver`
- `IKnowledgeIngestionService`
- `ISourceSyncOrchestrator`
- `IReparseService`

### Provider workflow

A typical sync flow:

1. Source selected from source registry
2. Provider resolved
3. Discovery phase finds changed/new documents
4. Fetch phase downloads raw content
5. Raw snapshot is stored
6. Parse phase extracts structured data
7. Normalize phase maps source-specific data to canonical model
8. Version detection and deduplication
9. Chunking and indexing
10. Sync result stored in sync job history

### Required ingestion features

- source registry
- provider version
- sync cursors/state
- health checks
- raw snapshot storage
- canonical document model
- diagnostics and parse warnings
- failed item tracking
- reparse queue
- fallback provider path where practical

### Raw snapshot storage

Store raw source artifacts when practical:
- raw HTML
- raw JSON
- raw PDF bytes or files
- response metadata/checksums

This enables:
- diagnostics
- later reparsing
- parser regression testing
- source traceability

---

## Canonical Knowledge Model

All source-specific parsed data must be normalized into a stable internal model.

Suggested concepts:
- LegalDocument
- LegalDocumentVersion
- CourtDecision
- KnowledgeChunk
- Citation
- SourceReference
- ContentLocalization
- DocumentMetadata

Keep source-specific metadata available in a flexible metadata field where appropriate, but ensure retrieval and app logic use canonical fields.

---

## Search and AI Assistant

### Retrieval-first principle

The assistant must be built as a retrieval-grounded system.

Do not design the assistant as plain unrestricted chat.

### Flow

1. User sends a query
2. Retrieval service finds relevant documents/chunks
3. Search results are reranked if implemented
4. Evidence set is assembled
5. Answer composer generates structured response
6. Response includes:
   - answer
   - citations
   - confidence/warnings
   - evidence metadata
   - optional draft output

### Response contract should support

- evidence list
- law references
- court practice references
- content snippets
- warnings if evidence is weak
- explicit source provenance

---

## Persistence Strategy

A hybrid model is acceptable if implemented coherently.

### Suggested split

#### MongoDB
Use for:
- source definitions
- sync jobs
- legal document metadata
- raw snapshot metadata
- chunk metadata
- flexible ingestion-related data
- assistant conversation artifacts where document-style storage helps

#### PostgreSQL
Use for:
- users
- roles
- subscriptions
- plans
- payment history abstractions
- authors/editorial metadata if relational workflows are preferred
- application transactional data

#### OpenSearch / Elasticsearch
Use for:
- full-text search
- filtering
- hybrid retrieval inputs

#### Vector storage abstraction
Use a clear abstraction for embeddings so implementation can evolve later.

Document the chosen approach in README and keep usage consistent.

---

## Billing Architecture

Implement subscription concepts:

- Plan
- BillingPeriod
- Subscription
- SubscriptionStatus
- Invoice / PaymentRecord abstraction
- UsageCounter / UsageLimit

Even if payment gateway integration is initially mocked, keep a provider abstraction for future extension.

Suggested abstraction:
- `IBillingProvider`
- `IBillingWebhookHandler`
- `IUsagePolicyService`

---

## Content Architecture

### Main content types
- News
- Articles
- Authors
- Categories
- Tags

### Editorial states
- Draft
- Review
- Published
- Archived

### Content access
Support:
- public content
- premium/protected content
- author pages
- editorial/admin workflows

---

## Localization Architecture

The system must support multilingual growth without redesign.

### Initial enabled languages
- uk
- en

### Key rule
Do not model localized data as:
- `titleUk`
- `titleEn`

Use an extensible structure such as:
- `Record<string, string>`
- translation collection entities

### Localization layers

1. **UI localization**
   - menus
   - buttons
   - labels
   - errors
   - statuses

2. **Content localization**
   - article titles/content
   - news titles/content
   - pricing text
   - public site text if stored as content

3. **User preferences**
   - UI language
   - content language
   - email language

### Fallback strategy

For localized content:
1. selected language
2. default language
3. explicit indication that translation is unavailable

---

## Frontend Architecture

### Stack
- React
- TypeScript
- Ant Design
- React Router
- TanStack Query
- Zustand
- react-i18next / i18next
- dayjs
- React Hook Form + Zod

### Frontend structure

```text
/frontend/src
  /app
    /providers
    /router
    /layouts
  /pages
    /public
    /auth
    /dashboard
    /assistant
    /search
    /cases
    /documents
    /monitoring
    /billing
    /news
    /articles
    /settings
    /admin
    /editor
  /features
  /entities
  /shared
    /api
    /ui
    /i18n
    /config
    /hooks
```

### Required UI zones

#### Public
- Home
- Features
- Pricing
- News
- Articles
- Authors
- Sign in / Sign up

#### App
- Dashboard
- Assistant
- Search
- Cases
- Documents
- Monitoring
- Billing
- Settings
- News
- Articles

#### Admin/Editor
- Sources
- Providers
- Sync jobs
- Diagnostics
- Articles editor
- News editor
- Authors management

### Ant Design usage rule
Ant Design should be the foundation, but reusable shared components should wrap raw controls when beneficial.

Examples:
- AppPageHeader
- AppTable
- StatusTag
- SectionCard
- EntityDrawer
- ConfirmActionButton

### i18n rule
Frontend must be multilingual-ready.
The language switcher must be dynamic and driven by supported language configuration, not hardcoded only for two fixed languages.

---

## Authentication and Authorization

Implement:
- registration
- login
- JWT auth
- role-based access

Suggested roles:
- User
- Author
- Editor
- Admin

Frontend and backend should both respect access boundaries.

---

## Email and Notifications

Support architecture for:
- service emails
- billing emails
- newsletter preferences
- content digests
- email language preference

Use provider abstraction for sending mail if practical.

---

## Docker-First Development

This is a hard requirement.

The project should be easy to start with:

```bash
docker compose up --build
```

### Docker requirements
- Dockerfiles for backend and frontend
- root docker-compose.yml
- service dependencies included where practical
- environment-variable based configuration
- health checks where helpful
- development-friendly defaults
- README with exact commands

### Local environment should cover
- API
- worker/background jobs
- web frontend
- MongoDB
- PostgreSQL if used
- OpenSearch/Elasticsearch if used
- local/mock adapters if needed

---

## Documentation Requirements

Repository must contain:
- README.md
- PROMPT.md
- ARCHITECTURE.md
- DELIVERY_CHECKLIST.md

README should describe:
- modules
- architecture decisions
- startup steps
- Docker steps
- extension points
- how to add a new source provider
- how to add a new language

---

## Definition of Done

The implementation is considered complete only if:

- backend builds
- frontend builds
- practical tests pass
- Docker startup is documented and usable
- provider extension path is documented
- multilingual extension path is documented
- repo is coherent and runnable
