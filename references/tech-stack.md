# Recommended Tech Stack

This document lists the technologies chosen for building LearnPath, with the rationale for each choice. All choices prioritise **developer velocity**, **type safety**, and **operational simplicity** for a small team.

---

## Frontend

| Layer | Technology | Version | Why |
|---|---|---|---|
| Framework | **Next.js** | 14 (App Router) | Full-stack in one repo, SSR/SSG, server components, built-in API routes |
| Language | **TypeScript** | 5.x | End-to-end type safety shared with backend via tRPC |
| Styling | **Tailwind CSS** | 3.x | Rapid UI development, consistent design tokens, no CSS-in-JS overhead |
| Component library | **shadcn/ui** | latest | Copy-paste accessible components, fully customisable, no runtime dependency |
| Charts / Progress | **Recharts** | 2.x | React-native charting, tree-shakeable, simple API for progress bars and radial charts |
| Calendar | **FullCalendar** | 6.x | Feature-complete calendar with drag-and-drop scheduling and iCal support |
| State management | **Zustand** | 4.x | Minimal API, no boilerplate, colocates UI state cleanly |
| Server state | **TanStack Query** | 5.x | Caching, background refetch, optimistic updates for all API calls |
| Forms | **React Hook Form** + **Zod** | latest | Performant forms with schema-driven validation shared with the API layer |
| Rich text | **TipTap** | 2.x | Markdown-friendly editor for notes and bookmarks |
| Code highlighting | **Shiki** | 1.x | Accurate, theme-consistent syntax highlighting for session code snippets |
| Testing | **Vitest** + **Testing Library** + **Playwright** | latest | Fast unit tests, accessible component tests, E2E flows |

---

## Backend / API

| Layer | Technology | Version | Why |
|---|---|---|---|
| API framework | **Next.js API Routes** | 14 | Co-located with frontend, zero extra infra |
| Type-safe RPC | **tRPC** | 11.x | Single source of truth for API types, eliminates REST/OpenAPI boilerplate |
| ORM | **Prisma** | 5.x | Type-safe DB client, migrations, schema as code |
| Validation | **Zod** | 3.x | Runtime validation + static types, reused in forms and API |
| Auth | **Auth.js (NextAuth v5)** | 5.x | First-class Next.js integration, supports credentials + OAuth (Google) |
| Background jobs | **BullMQ** | 4.x | Redis-backed queue for catalog updates, email sending, scheduled analyses |
| Emails | **Resend** + **React Email** | latest | Reliable transactional email with React-based templates |
| File storage | **AWS S3 / Cloudflare R2** | — | Profile pictures, session exports, catalog assets |

---

## AI & LLM

| Layer | Technology | Why |
|---|---|---|
| LLM orchestration | **LangChain.js** | Chains, agents, tool use, streaming — provider-agnostic |
| Primary model | **OpenAI GPT-4o** | Best reasoning + instruction following for tutoring |
| Fallback model | **OpenAI GPT-4o-mini** | Cost-efficient for high-volume or less complex tasks |
| Structured output | **Zod + OpenAI function calling** | Reliable JSON parsing for suggestions, path plans, catalog proposals |
| Vector search | **pgvector** (PostgreSQL extension) | Keep everything in one DB; suitable for catalog semantic search at this scale |
| Embeddings | **OpenAI text-embedding-3-small** | Fast, cheap, good quality for topic similarity |

---

## Database

| Technology | Purpose |
|---|---|
| **PostgreSQL 16** | Primary relational database (users, catalog, paths, progress) |
| **pgvector** | Vector embeddings for semantic topic search |
| **Redis 7** | Session cache, rate limiting, BullMQ job queues, real-time pub/sub |

### Managed services (production)
| Service | Managed option |
|---|---|
| PostgreSQL | **Supabase** (includes pgvector, auth helpers, row-level security) |
| Redis | **Upstash** (serverless Redis, HTTP API for edge environments) |

---

## DevOps & Infrastructure

| Layer | Technology | Why |
|---|---|---|
| Hosting | **Vercel** | Zero-config Next.js deploys, preview environments per PR, global CDN |
| CI/CD | **GitHub Actions** | Native GitHub integration, matrix builds, reusable workflows |
| Containerisation (local dev) | **Docker Compose** | One-command local stack: Next.js + PostgreSQL + Redis |
| IaC | **Terraform** | Manage Supabase, Upstash, Vercel projects, DNS as code |
| Observability | **OpenTelemetry** + **Axiom** | Structured logs and traces without self-hosting |
| Error tracking | **Sentry** | Frontend and backend error capture with source maps |
| Uptime monitoring | **Better Uptime** | Synthetic checks on API and UI |
| Secrets | **Doppler** | Centralised secret management synced to Vercel/GitHub environments |

---

## Development Tooling

| Tool | Purpose |
|---|---|
| **pnpm** | Fast, disk-efficient package manager |
| **Turborepo** | Monorepo build system (if frontend/backend are split into packages) |
| **ESLint** + **Prettier** | Code style and linting |
| **Husky** + **lint-staged** | Pre-commit hooks to enforce code quality |
| **Commitlint** | Enforce Conventional Commits for automated changelogs |
| **Changesets** | Version management and changelog generation |

---

## Dependency Decision Log

| Decision | Alternatives considered | Reason chosen |
|---|---|---|
| tRPC over REST | Hono, Fastify | Tighter TS integration with Next.js; no schema drift between client and server |
| Zustand over Redux | Jotai, Recoil | Simpler API; Jotai adds per-atom subscriptions not needed here |
| FullCalendar over custom | react-big-calendar | More features out of the box (drag-and-drop, external events, iCal); worth the bundle size |
| Supabase over RDS | PlanetScale, Neon | Includes auth helpers and pgvector; PlanetScale deprecated free tier |
| LangChain.js over raw SDK | Vercel AI SDK | Richer agent tooling and memory abstractions; can switch if LangChain becomes too heavy |
| pnpm over npm/yarn | Bun | Better monorepo support; Bun runtime not yet stable enough for production Next.js |

---

## Version Upgrade Policy

- **Patch versions:** auto-merged via Renovate bot after CI passes.
- **Minor versions:** reviewed monthly; merged if no breaking changes in changelog.
- **Major versions:** deliberate upgrade with dedicated PR and migration notes.
- **LLM model upgrades:** tested on a sample of session transcripts before rolling out.
