# DELIVERY_CHECKLIST.md

## Final Delivery Checklist

Use this checklist before considering the repository complete.

---

## 1. Repository Structure

- [ ] Root repository structure is organized and coherent
- [ ] `README.md` exists at repo root
- [ ] `PROMPT.md` or equivalent project instruction file exists
- [ ] `ARCHITECTURE.md` exists
- [ ] `DELIVERY_CHECKLIST.md` exists
- [ ] `.env.example` exists or configuration is clearly documented

---

## 2. Backend

### Solution and structure
- [ ] .NET 9 solution created
- [ ] Projects are separated by responsibility
- [ ] Domain/Application/Infrastructure/Web boundaries are clear
- [ ] Source contracts and source provider projects exist
- [ ] Background job project exists if required by implementation

### API and platform features
- [ ] `Program.cs` is configured correctly
- [ ] Dependency injection registration is implemented
- [ ] Auth endpoints exist
- [ ] Content endpoints exist
- [ ] Assistant/retrieval endpoints exist
- [ ] Admin/provider endpoints exist
- [ ] Monitoring endpoints exist
- [ ] Swagger/OpenAPI works
- [ ] Health checks exist
- [ ] Structured error handling exists

### Domain and persistence
- [ ] Subscription domain exists
- [ ] Content domain exists
- [ ] Source/provider domain exists
- [ ] Localization-aware models exist
- [ ] Chosen persistence model is implemented consistently
- [ ] Repository/data access layer is wired correctly

---

## 3. Provider-Based Source Architecture

- [ ] Provider abstractions are implemented
- [ ] Source registry exists
- [ ] Source sync orchestration exists
- [ ] Provider resolution exists
- [ ] Provider health model exists
- [ ] Raw snapshot storage strategy exists
- [ ] Canonical normalized document model exists
- [ ] Reparse flow exists or is scaffolded realistically
- [ ] Sync job history exists
- [ ] Failed item/diagnostics path exists
- [ ] At least sample providers are wired correctly

---

## 4. Search and AI Assistant

- [ ] Retrieval abstraction exists
- [ ] Indexing abstraction exists
- [ ] Chunking abstraction exists
- [ ] Embedding abstraction exists
- [ ] Assistant response contracts include evidence/citations
- [ ] Assistant flow is retrieval-grounded by design
- [ ] Response model supports warnings/confidence when applicable

---

## 5. Frontend

### App structure
- [ ] React + TypeScript app created
- [ ] Ant Design integrated
- [ ] Router configured
- [ ] Query/data layer configured
- [ ] Shared UI/component layer exists
- [ ] App shell and layouts are implemented

### Pages
- [ ] Public pages exist
- [ ] Auth pages exist
- [ ] Dashboard page exists
- [ ] Assistant page exists
- [ ] Search page exists
- [ ] Billing page exists
- [ ] News and articles pages exist
- [ ] Admin/provider pages exist
- [ ] Editor/content pages exist

### UI quality
- [ ] Navigation works
- [ ] Pages are not only empty placeholders
- [ ] Shared layouts/components are reused
- [ ] Integration paths to backend are clear and practical

---

## 6. Localization

- [ ] i18n is configured
- [ ] Ukrainian is enabled
- [ ] English is enabled
- [ ] Language switcher exists
- [ ] Ant Design locale switching works
- [ ] Localized UI strings are implemented
- [ ] Localized content model is extensible
- [ ] Fallback language logic exists
- [ ] User language preferences are modeled
- [ ] Architecture supports future languages without redesign

---

## 7. Billing and SaaS Features

- [ ] Plans exist
- [ ] Monthly/yearly billing concept exists
- [ ] Subscription status model exists
- [ ] Usage/limits model exists
- [ ] Billing page/UI exists
- [ ] Payment history abstraction exists
- [ ] Billing provider abstraction exists if appropriate

---

## 8. Content and Editorial Features

- [ ] News model exists
- [ ] Article model exists
- [ ] Author model exists
- [ ] Categories/tags exist
- [ ] Publication states exist
- [ ] Public content pages exist
- [ ] Editor/admin content pages exist
- [ ] Premium/protected content path is considered

---

## 9. Email and Notifications

- [ ] Basic email architecture exists
- [ ] Newsletter preferences exist
- [ ] Email language preference exists
- [ ] Notification/digest path exists or is realistically scaffolded

---

## 10. Docker and Local Startup

### Docker artifacts
- [ ] Backend Dockerfile exists
- [ ] Frontend Dockerfile exists
- [ ] Root `docker-compose.yml` exists
- [ ] Required local services are included where practical
- [ ] Health checks are configured where useful
- [ ] Volumes are configured where useful

### Startup quality
- [ ] Local environment can be started with a minimal set of commands
- [ ] `docker compose up --build` works or documented minimal variant exists
- [ ] Ports and URLs are documented
- [ ] Environment variables are documented
- [ ] Seed/dev data is provided where useful

---

## 11. Verification

Run these before finishing:

- [ ] Backend build completed successfully
- [ ] Frontend build completed successfully
- [ ] Practical tests executed
- [ ] Build/test issues fixed
- [ ] README updated with exact commands actually used

---

## 12. Documentation Quality

README must include:

- [ ] Project overview
- [ ] Architecture summary
- [ ] Module descriptions
- [ ] Local setup
- [ ] Docker setup
- [ ] Environment configuration
- [ ] How to add a new source provider
- [ ] How to add a new language
- [ ] Known minimal areas or limitations

---

## 13. Final Summary

Before marking the task complete, provide a concise summary containing:

- [ ] What was implemented
- [ ] How to run the system
- [ ] What remains intentionally minimal
- [ ] What extension points already exist
