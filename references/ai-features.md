# AI-Powered Features

This document describes all AI-driven capabilities in LearnPath and how they are implemented.

---

## 1. Onboarding Interview

### What it does
When a new user registers, the Onboarding Agent conducts a short (5–10 min) conversational interview to understand:
- Existing knowledge (self-assessed per category, confirmed with quick questions)
- Learning goals and motivations
- Available time per week and preferred session length
- Learning style (theory-heavy vs hands-on, solitary vs social)

### How it works
- The agent uses a structured prompt with a state machine that ensures all required fields are collected before ending the interview.
- It asks follow-up questions if answers are vague ("You said you know Python — have you used async/await and type hints?").
- Results are stored as a `UserProfile` and used immediately to seed the first learning path.

### Why it matters
Without this step, every user would see the same generic path. The interview makes the plan immediately personal, increasing motivation and reducing time wasted on already-known material.

---

## 2. AI-Generated Learning Path

### What it does
Takes the `UserProfile` and the full `TopicCatalog` and produces a week-by-week ordered learning plan tailored to the user.

### Algorithm (Path Planner Agent)
1. Filter out topics the user already knows.
2. Build the prerequisite DAG for remaining topics.
3. Apply topological sort to produce a valid learning order.
4. Score topics by: goal alignment + difficulty progression + balanced area coverage.
5. Pack topics into weekly blocks that fit the user's available hours.
6. Optionally: ask the LLM to reason about strategic topic ordering and write a brief rationale for each phase.

### Regeneration
The user can ask to regenerate the path at any time (e.g., after completing a phase or changing goals). The agent preserves already-completed topics and re-plans only the remaining ones.

---

## 3. Session Chatbot (Session Agent)

### What it does
Powers every interactive learning session. See [learning-sessions.md](./learning-sessions.md) for full details.

### Technical implementation
- **Provider:** OpenAI `gpt-4o` (configurable via `AI_PROVIDER` env var)
- **Streaming:** Server-Sent Events via `ReadableStream` — tokens are delivered to the frontend as they are generated
- **Context window management:** Only the last N messages are sent to the LLM; older messages are summarised and prepended as a system message to stay within token limits
- **Tool use:** The Session Agent has access to a `lookup_topic` tool that fetches up-to-date topic metadata from the catalog and can optionally retrieve a short web search snippet for very recent technologies

### Prompt architecture

```
system:
  You are an expert AI tutor for software engineers.
  [Topic metadata: {topic.label}, {topic.description}, {topic.difficulty}]
  [User profile: level {user.level}, goals {user.goals}]
  [Session type: {session.type}, current step: {session.currentStep}]
  [Instructions for current step: ...]

assistant: (conversation history)
user: (latest message)
```

---

## 4. Prompt Suggestions

### What it does
After each assistant message, the agent generates 2–4 follow-up prompt suggestions that guide the user toward the most valuable next questions.

### Implementation
- Prompt suggestions are generated as a **structured JSON array** using the `response_format: json_object` / tool call feature to avoid parsing issues.
- They are rendered as clickable chips below the assistant message.
- The suggestions consider: the current step, what has already been explained, and the user's stated level.

```typescript
// Expected format from the model
{
  "suggestions": [
    "Show me a real Redis Streams example in Python",
    "How does Redis handle memory pressure and eviction?",
    "What's the difference between LPUSH and RPUSH?"
  ]
}
```

---

## 5. Catalog Updater (Catalog Updater Agent)

### What it does
Keeps the topic catalog fresh by discovering new technologies, patterns and concepts worth learning.

### Trigger
- **Scheduled:** runs every Sunday night via a cron job (GitHub Actions or Vercel Cron)
- **Manual:** admins can trigger it from the admin panel

### Process
1. The agent is given the current catalog as context.
2. It queries a set of curated sources (Hacker News top posts, GitHub trending, release notes RSS feeds, official docs changelogs).
3. It produces a list of candidate topics in the standard `Topic` schema.
4. Candidates are saved to a `catalog_proposals` table with `status: 'pending'`.
5. An admin reviews proposals in the admin panel and approves / rejects each one.
6. Approved topics are published to the catalog immediately and become available for new learning paths.

### Sources consulted
- Hacker News top/new API
- GitHub trending (weekly, filtered by programming-related repos)
- Official docs RSS: MDN, React, Node.js, Python, Kubernetes, AWS, OpenAI…
- Community aggregators: dev.to, the Morning Paper (CS research)

---

## 6. Progress Analyser Agent

### What it does
Generates natural-language insights about a user's learning progress to keep them motivated and on track.

### Insights generated

| Insight type | Example |
|---|---|
| Milestone | "🎉 You've completed 100 % of the Databases category!" |
| Encouragement | "You're 72 % through Backend Engineering — just 8 topics to go." |
| Gap detection | "You've skipped Networking fundamentals. This might make the Cloud topics harder." |
| Pace analysis | "At your current pace you'll finish Phase 2 in 3 weeks — you're ahead of schedule!" |
| Recommendation | "You haven't studied this week. Your next scheduled session is tomorrow — don't break the streak!" |

### When it runs
- After every completed session
- On dashboard load (cached for 1 hour)
- Included in the weekly digest email

---

## 7. AI Configuration & Cost Controls

| Setting | Default | Description |
|---|---|---|
| `AI_PROVIDER` | `openai` | `openai` or `anthropic` |
| `SESSION_MODEL` | `gpt-4o` | Model used for session chatbot |
| `PLANNER_MODEL` | `gpt-4o` | Model used for path planning |
| `ONBOARDING_MODEL` | `gpt-4o-mini` | Lighter model for structured interview |
| `MAX_SESSION_TOKENS` | `4000` | Max tokens per session response |
| `MAX_CONTEXT_MESSAGES` | `20` | Messages kept in full before summarisation |

Cost is tracked per user per month. If a user's AI usage exceeds a configurable threshold, session responses are routed to a cheaper model (`gpt-4o-mini`) until the end of the billing period.

---

## 8. Privacy & Data Handling

- Session transcripts are stored encrypted at rest (AES-256).
- Users can delete all their session history from Settings → Data & Privacy.
- No session content is used to train models — `user` role is set in all OpenAI API calls, and "no training" is enforced via the API.
- The Catalog Updater Agent only queries publicly available information — no user data is sent to it.
