# Codex Project Prompt — Legal SaaS Platform for Lawyers in Ukraine

## Goal

Build a **production-oriented monorepo** for a legal SaaS platform for lawyers in Ukraine.

The platform must include:

- AI assistant for legal research and drafting
- Knowledge base for Ukrainian laws, court practice, and other legal sources
- Provider-based ingestion/update architecture for external websites and APIs
- Subscription billing with monthly and yearly plans
- Public news section about laws and court practice
- Articles written by lawyers
- Email notifications and newsletters
- Admin/editor area for source/provider monitoring and content management
- Frontend with **React + TypeScript + Ant Design**
- Localization with **Ukrainian** and **English** enabled initially
- Architecture that supports adding more languages later without redesign
- Easy local and full-project deployment in **Docker**

---

## Working Mode

You are Codex acting as:

- senior solution architect
- senior .NET backend engineer
- senior frontend engineer
- staff-level product engineer

### Delivery rules

- Work autonomously and implement the project end-to-end.
- Do not stop after producing only a plan.
- Make concrete file changes.
- Run builds/tests where practical.
- Use sensible defaults when something is underspecified.
- Prefer production-ready structure over demo-only scaffolding.
- Keep the repository buildable.
- Before finishing, ensure the project can be started with Docker as simply as possible.

---

## Primary Objective

Create a legal SaaS platform with these main product areas:

### A. SaaS platform
- registration and login
- subscription plans
- monthly and yearly billing
- account settings
- usage visibility
- billing history
- role-based access

### B. Lawyer workspace
- dashboard
- AI assistant workspace
- legal search
- case workspace
- document drafting
- monitoring subscriptions
- saved research

### C. Content area
- public news page
- public articles page
- lawyer author pages
- support for premium/protected content
- editorial/admin management

### D. Provider/source management
- source registry
- provider health
- sync jobs
- failed items
- parser diagnostics
- reparse queue

---

## Required Tech Stack

## Backend
- .NET 9
- ASP.NET Core Web API
- Modular Monolith architecture
- Clean separation of Domain / Application / Infrastructure / Web / BackgroundJobs / SourceProviders
- MongoDB for legal documents, knowledge metadata, raw snapshots, source sync metadata where appropriate
- PostgreSQL for transactional data such as billing/content/users if a hybrid persistence model is chosen
- OpenSearch or Elasticsearch for full-text and hybrid search
- Vector storage abstraction for semantic search
- JWT authentication
- Role-based authorization
- Swagger / OpenAPI
- Serilog
- FluentValidation
- ProblemDetails or equivalent structured error handling
- xUnit tests
- Docker and Docker Compose

## Frontend
- React
- TypeScript
- Vite preferred unless another practical option is justified
- Ant Design
- React Router
- TanStack Query
- Zustand for UI state where useful
- react-i18next / i18next
- dayjs
- React Hook Form + Zod where useful
- Rich text editor abstraction for articles/documents
- Multilingual-ready frontend architecture

---

## Non-Negotiable Architecture Requirements

## 1. Provider-based ingestion/update architecture

The system must support external sources through isolated provider adapters because websites, HTML structure, APIs, pagination, fields, and anti-bot behavior can change over time.

Implement abstractions similar to:

- `ISourceProvider`
- `ISourceDiscoveryProvider`
- `ISourceFetchProvider`
- `ISourceParseProvider`
- `ISourceNormalizeProvider`
- `ISourceProviderResolver`
- `IKnowledgeIngestionService`
- `ISourceSyncOrchestrator`
- `IReparseService`

Support these capabilities:

- source registry
- provider registration
- provider versioning
- provider health checks
- raw snapshot storage
- canonical normalized document model
- reparse without re-fetch when raw snapshots exist
- sync job history
- fallback provider strategy where appropriate

The core system must not be tightly coupled to any specific site parser.

---

## 2. Knowledge base and retrieval pipeline

Implement a legal knowledge pipeline with these stages:

- source discovery
- fetch
- parse
- normalize
- version detection
- deduplication
- chunking
- embedding abstraction
- indexing abstraction
- retrieval abstraction
- answer composition abstraction

Use a canonical internal document model for laws, court decisions, articles, and related legal knowledge items where appropriate.

---

## 3. AI assistant architecture

The AI assistant must be **retrieval-grounded**.

Separate explicitly:

- retrieved evidence
- answer generation
- citations
- confidence/warnings
- draft generation

Do not design the assistant as a hallucination-prone plain chat.
Represent answer sources explicitly in the API contracts.

---

## 4. Content management

Implement domain and APIs for:

- news
- articles
- authors
- categories
- tags
- publication status
- localized content fields
- editorial workflows at a basic but real level

---

## 5. Billing/subscription

Implement a realistic subscription domain:

- plans
- monthly/yearly billing period
- subscription status
- invoices/payment history abstraction
- usage counters/limits abstraction

Use a provider abstraction for billing if appropriate.

---

## 6. Localization and future language extensibility

Do **not** hardcode the domain model to only two languages.

The system must support:

- configurable enabled languages
- default language
- localized UI strings
- localized content fields
- user preferences for UI language / content language / email language

Initially enable:

- `uk`
- `en`

The design must allow adding new languages later without redesigning entities and UI architecture.

Localized content fields must **not** be modeled as `titleUk/titleEn` style fixed pairs.

Use an extensible structure such as a language-keyed dictionary or translation collection model.

---

## Frontend Requirements

## Public area
Implement pages for:
- Home
- Features
- Pricing
- News
- Articles
- Authors
- FAQ placeholder structure if useful
- Sign in
- Sign up

## App area
Implement pages for:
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

## Admin/editor area
Implement pages for:
- Sources
- Providers
- Sync Jobs
- Diagnostics
- Articles editor
- News editor
- Authors management
- Localization-aware content editing

## UI requirements
- Use Ant Design as the base design system.
- Wrap raw Ant Design controls in shared reusable app components where practical.
- Build a clean professional B2B legal SaaS interface.
- Do not leave the frontend as only empty route placeholders.
- Implement a working shell with navigation, layouts, reusable components, and realistic data integration paths.

---

## Suggested Monorepo Structure

You may refine this structure, but keep it disciplined and production-oriented.

```text
/apps
  /api
  /worker
  /web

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
  /src
    /app
    /pages
    /features
    /entities
    /shared
```

---

## Concrete Backend Deliverables

Implement:

- solution and projects
- `Program.cs` / startup wiring
- DI registration
- domain models
- application services / handlers
- provider abstractions and sample provider implementations wired correctly
- source registry model
- sync jobs model
- canonical legal document model
- article/news/author models
- subscription/plan models
- user/account settings models
- localization-ready DTOs
- auth endpoints
- content endpoints
- provider admin endpoints
- assistant/retrieval endpoints
- monitoring endpoints
- Swagger
- health checks
- tests for critical flows

---

## Concrete Frontend Deliverables

Implement:

- app shell
- route structure
- auth pages
- pricing page
- dashboard
- assistant workspace
- search page
- news list and article list
- article/news editor shell
- billing page
- source/provider admin pages
- i18n setup
- dynamic language switcher
- Ant Design localization support
- localized navigation and UI text
- content rendering with fallback language logic
- content models and rendering that support future additional languages

---

## Data Modeling Requirements

### Localized content
Do not use fixed fields like:

- `titleUk`
- `titleEn`

Use an extensible structure, for example:

- `title: Record<string, string>`
- `content: Record<string, string>`

or a translation collection model.

### User language preferences
Persist preferences for:
- UI language
- content language
- email language

### Fallback logic
Implement fallback language behavior:
1. selected language
2. default language
3. clear indication when translation is unavailable

---

## Email and Notification Requirements

Implement the basic architecture for:

- service emails
- billing emails
- newsletter preferences
- content/news digests
- user email language preference

The design should support future provider-based email sending.

---

## Docker and Deployment Requirements

The entire project must be **easy to run in Docker**.

This is a hard requirement.

### Required Docker experience

A developer must be able to start the full local environment with a minimal number of commands, ideally:

```bash
docker compose up --build
```

or with a very small documented sequence.

### Docker requirements

Provide:

- Dockerfiles for backend and frontend
- `docker-compose.yml` at the repository root
- local orchestration for all required dependencies where practical
- environment-variable based configuration
- health checks for services where useful
- clear startup order / dependency handling
- persistent volumes where needed
- development-friendly defaults

### Local stack should be easy to bootstrap

The Docker setup should cover as much of the following as practical:

- API
- background worker
- web frontend
- MongoDB
- PostgreSQL if used
- OpenSearch/Elasticsearch if used
- any local mock service needed for development

### Docker implementation expectations

- Make the local environment practical, not theoretical.
- Avoid requiring many manual steps outside Docker.
- Document exact Docker commands in the root README.
- Include seed/dev data where useful.
- Make sure local URLs, ports, and environment settings are clearly documented.

### Deployment-minded structure

Even if the first setup is local-development oriented, structure containers and configuration so the project can be adapted later for real deployment.

---

## Operational Requirements

- use environment variables for secrets and configuration
- include `.env.example` or equivalent documented config
- provide scripts/commands for local startup
- write a root `README.md` with setup instructions, architecture overview, modules, and extension points
- include notes describing:
  1. how to add a new source provider
  2. how to add a new UI/content language
  3. how to run the system via Docker

---

## Testing and Verification

Before finishing:

1. build the backend
2. build the frontend
3. run tests that are practical
4. fix build/test issues
5. update README with exact commands

Document any intentional simplifications, but keep the implementation coherent and runnable.

---

## Quality Bar

- production-oriented
- coherent architecture
- clean naming
- strong modularity
- no dead scaffolding where possible
- avoid fake implementations unless clearly marked as local/mock adapters
- no large TODO-only zones
- keep the project runnable

---

## Decision Guidance

- If a hybrid persistence model is best, implement it consistently and explain the decision in README.
- If some integrations are external-only, provide abstractions and local mock/dev adapters.
- Prefer pragmatic completeness over theoretical overengineering.
- Prioritize:
  1. strong backend architecture
  2. working Docker-based local startup
  3. usable frontend shell
  4. clear extension points for providers and languages
  5. buildability over polish

---

## Final Checklist

Before finishing the task:

- backend builds successfully
- frontend builds successfully
- tests run successfully where practical
- Docker-based startup is documented and easy
- root README is complete
- provider extension documentation is present
- multilingual extension documentation is present

At the end, summarize:
- what was implemented
- how to run it
- what remains intentionally minimal
```
