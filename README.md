# HelixDesk

> A multi-tenant IT service desk: companies sign in through their own SSO, employees raise tickets, agents work them against SLAs, and team leads watch live dashboards.

🚧 **Status: early development.** This README describes the target design. Each feature is ticked off in the [roadmap](#roadmap) only once it is built, tested and merged.

<!-- Badges go here once CI exists (Week 2): build, coverage, Sonar quality gate -->

---

## Why this project

HelixDesk is a small, realistic take on an enterprise service desk. The domain gives every piece of the stack a real job:

- **Enterprise SSO** (Auth0 + SAML) because each customer company signs in with its own identity provider.
- **Redis caching** because ticket lists and dashboards are read-heavy.
- **Background jobs** (BullMQ) because SLA timers, emails and AI triage shouldn't slow down requests.
- **DynamoDB** for the audit trail, which is append-only and high-volume, next to **MySQL** for relational ticket data.

## Tech stack (planned)

| Area | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Redux Toolkit, RTK Query, React Router, SCSS modules, Vite |
| API | Node.js 20, NestJS, TypeORM, MySQL 8, Redis, BullMQ, Socket.IO |
| Auth | Auth0 (OIDC for the SPA, SAML enterprise connections), JWT guards, RBAC |
| Other services | Python FastAPI triage classifier, Java Spring Boot reporting service (Gradle) |
| Data | MySQL (tickets), Redis (cache, queues), DynamoDB (audit log) |
| Testing | Jest, Vitest, React Testing Library, Supertest, Testcontainers, Cucumber, Pact, Playwright, k6 |
| DevOps | Docker, GitHub Actions, Terraform, Google Cloud Run, Helm / OpenShift |
| Observability | pino logs → Elasticsearch + Kibana, New Relic APM, OpenTelemetry |

## Architecture

<!-- Replace with a diagram once the API and web app exist -->

The NestJS API is the core. Anything slow (SLA timers, emails, AI triage, audit writes) is pushed to BullMQ workers so requests stay fast. Browsers sign in through Auth0, which federates to each company's own identity provider over SAML.

## Repository layout

A pnpm workspaces monorepo, so everything lives behind one link.

```
helixdesk/
├─ apps/
│  ├─ web/            # React + Redux Toolkit (Vite)
│  ├─ api/            # NestJS + TypeORM
│  ├─ worker/         # BullMQ workers
│  ├─ triage-svc/     # Python FastAPI classifier
│  └─ reporting-svc/  # Java Spring Boot + Gradle
├─ packages/          # shared types and configs
├─ infra/             # docker-compose, terraform, helm
└─ docs/              # ADRs, devlog, runbook
```

## Run locally

_Coming in Week 2._ The goal is two commands:

```bash
docker compose -f infra/docker-compose.yml up -d
pnpm dev
```

## Roadmap

- [ ] Monorepo skeleton and branch protection
- [ ] NestJS API with health check
- [ ] MySQL + Redis in Docker Compose, TypeORM migrations
- [ ] React app with Redux Toolkit and routing
- [ ] First unit tests and GitHub Actions CI
- [ ] Ticket domain model and CRUD API with Swagger docs
- [ ] Ticket state machine and SLA calculator (TDD)
- [ ] Auth0 login, roles, tenant isolation, SAML via Keycloak
- [ ] Employee portal and agent console
- [ ] BullMQ SLA timers, notifications, Redis-cached dashboard, WebSockets
- [ ] Component and API tests with Testcontainers
- [ ] Cloud deployment, logging and monitoring
- [ ] Triage service, DynamoDB audit log, Java reporting service

## Docs

- `docs/adr/`: architecture decision records
- `docs/devlog.md`: what I built and learned each day

## License

MIT
