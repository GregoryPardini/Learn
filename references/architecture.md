# Technical Architecture

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client (Browser)                         │
│                    React SPA  +  PWA shell                      │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTPS / WebSocket
┌──────────────────────────────▼──────────────────────────────────┐
│                         API Gateway                             │
│               (Next.js API Routes / tRPC)                       │
└────┬───────────────┬──────────────┬───────────────┬─────────────┘
     │               │              │               │
 ┌───▼───┐      ┌────▼────┐   ┌────▼────┐    ┌─────▼────┐
 │ Auth  │      │  Core   │   │  AI     │    │ Catalog  │
 │Service│      │  API    │   │ Service │    │ Service  │
 └───┬───┘      └────┬────┘   └────┬────┘    └─────┬────┘
     │               │              │               │
     └───────────────┴──────┬───────┴───────────────┘
                            │
              ┌─────────────▼──────────────┐
              │         PostgreSQL          │
              │  (users, paths, progress,  │
              │   sessions, catalog)        │
              └─────────────┬──────────────┘
                            │
              ┌─────────────▼──────────────┐
              │           Redis             │
              │  (session cache, rate limit,│
              │   real-time pub/sub)        │
              └────────────────────────────┘
```

---

## Frontend

| Technology | Purpose |
|---|---|
| **Next.js 14** (App Router) | Full-stack framework, SSR, routing |
| **React 18** | UI component library |
| **TypeScript** | Type safety across the stack |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Accessible component primitives |
| **Recharts** | Progress dashboards and charts |
| **FullCalendar** | Calendar and scheduling view |
| **Zustand** | Client-side state management |

### Key Pages

```
/                   Landing page
/register           Onboarding (registration + AI interview)
/dashboard          Progress overview, streak, next sessions
/path               Visual learning path (timeline/DAG view)
/catalog            Full topic catalog with filters
/session/:topicId   Active chatbot learning session
/calendar           Schedule future sessions
/settings           Profile, preferences, integrations
```

---

## Backend

### API Layer
- **Next.js API Routes** + **tRPC** for type-safe end-to-end RPC
- REST endpoints where needed for third-party integrations (calendar, webhooks)

### Core Services

| Service | Responsibility |
|---|---|
| `AuthService` | JWT authentication, OAuth (Google), session management |
| `UserService` | Profile CRUD, preferences |
| `PathService` | Generate, store, update learning paths |
| `ProgressService` | Record completed sessions, calculate percentages |
| `SessionService` | Manage chatbot session state and history |
| `CatalogService` | CRUD for topics, categories, prerequisites |
| `CalendarService` | Scheduling, reminders, calendar sync |

### AI Service
A dedicated micro-service (or Next.js route group) that wraps all LLM calls:
- Uses **LangChain.js** for chain orchestration
- Supports **OpenAI** (default) and **Anthropic** via env-driven provider selection
- Streaming responses via `ReadableStream` / Server-Sent Events
- All prompts stored in `src/agents/prompts/*.md` (version-controlled)

---

## Database Schema (simplified)

```sql
-- Users & auth
users (id, email, hashed_password, created_at)
user_profiles (user_id, known_topics[], goals[], weekly_hours, session_duration, learning_style)

-- Catalog
areas (id, name, description, icon)
categories (id, area_id, name, description)
topics (id, category_id, label, difficulty, estimated_minutes, prerequisites[], added_at, updated_at)

-- Learning paths
learning_paths (id, user_id, generated_at, is_active)
path_phases (id, path_id, week_number, topic_ids[])

-- Progress
topic_progress (id, user_id, topic_id, status, completed_at)   -- status: not_started|in_progress|completed

-- Sessions
sessions (id, user_id, topic_id, started_at, ended_at, rating)
session_messages (id, session_id, role, content, created_at)

-- Calendar
scheduled_sessions (id, user_id, topic_id, scheduled_for, duration_minutes, reminder_sent)
```

---

## Data Flow: Starting a Learning Session

```
1. User clicks "Start session" on a topic
2. Frontend POSTs to /api/sessions  →  SessionService creates a session record
3. Frontend opens SSE stream to /api/sessions/:id/stream
4. AI Service loads system prompt + topic metadata + user profile
5. LLM generates introduction  →  streamed to frontend token-by-token
6. User reads / asks follow-up  →  message POSTed back, LLM responds
7. On session end  →  ProgressService marks topic as completed
8. Progress Analyser Agent recalculates percentages and dashboard stats
```

---

## Deployment

| Environment | Platform |
|---|---|
| Development | Local Docker Compose (`docker-compose.dev.yml`) |
| Staging | Vercel (frontend + API) + Supabase (Postgres) + Upstash (Redis) |
| Production | Same as staging, separate project |

### Environment Variables

```
DATABASE_URL=
REDIS_URL=
OPENAI_API_KEY=
AI_PROVIDER=openai          # openai | anthropic
NEXTAUTH_SECRET=
NEXTAUTH_URL=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

---

## Security Considerations

- All API routes protected by JWT middleware
- Rate limiting on AI endpoints (Redis token bucket)
- Input sanitisation before passing user content to LLM
- Topic catalog updates require admin role
- LLM responses do not execute code on the server
