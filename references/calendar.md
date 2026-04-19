# Calendar & Scheduling

The calendar feature helps users turn their learning path into a realistic, sustainable schedule — and stick to it.

---

## Core Concepts

### Study Blocks
A **study block** is a reserved time slot for one or more learning sessions. Each block has:
- A date and start time
- A duration (default: 45 min)
- One or more assigned topics
- An optional reminder

### Session Queue
When a study block starts, the app opens the first scheduled session automatically. If the user completes a topic early, the remaining time in the block is offered for the next queued topic.

---

## Scheduling Workflow

### 1. Weekly Planning
The user sets their **weekly availability** during onboarding (editable in Settings):
```
Monday:     20:00 – 21:00
Wednesday:  19:30 – 20:30
Saturday:   10:00 – 12:00
```

### 2. Auto-Scheduling
Based on the learning path and weekly availability, the app automatically populates the calendar for the next 4 weeks. Topics are distributed following the path order and the user's available slots.

### 3. Manual Adjustments
Users can:
- Drag-and-drop sessions to different slots
- Add one-off study blocks outside the regular schedule
- Skip a session (moves it to the next available slot)
- Mark a topic as "already know this" to skip it entirely

---

## Calendar Views

| View | Description |
|---|---|
| **Week** | Standard weekly grid, shows all study blocks and their topics |
| **Month** | Bird's-eye view with daily totals (hours studied) |
| **Agenda** | Chronological list of upcoming sessions with topic metadata |
| **Streak** | GitHub-style contribution graph showing daily study activity |

---

## Reminders & Notifications

| Trigger | Channel | Default |
|---|---|---|
| 1 hour before a session | Browser push + email | On |
| 15 min before a session | Browser push | On |
| Streak at risk (no session today) | Browser push | On |
| Weekly summary | Email | On |
| New topics added to catalog | Email (digest) | Off |

All notifications are configurable in Settings → Notifications.

---

## External Calendar Sync

Users can sync study blocks to their external calendar:

### Export (one-way)
- **iCal feed** (`.ics` URL) — works with Google Calendar, Apple Calendar, Outlook
- Each study block appears as a calendar event with topic name and session link

### Bi-directional Sync (OAuth)
- **Google Calendar** — blocks created in LearnPath appear in Google Calendar and vice versa; deleting in Google Calendar marks the session as skipped
- **Outlook / Microsoft 365** — same behaviour via Microsoft Graph API

---

## Adaptive Rescheduling

The app monitors actual study behaviour and adapts the schedule:

- **Missed session** → automatically rescheduled to the next free slot within the week
- **Session took longer than estimated** → subsequent sessions that day are shifted forward
- **User consistently studies faster** → Path Planner Agent suggests compressing the schedule

A weekly digest email (Sunday evening) shows:
- Sessions completed vs planned
- Topics finished
- Updated ETA for completing the current path phase

---

## Scheduling Data Model

```typescript
interface ScheduledSession {
  id: string;
  userId: string;
  topicId: string;
  sessionType: "guided" | "quick-review" | "deep-dive";
  scheduledFor: string;          // ISO datetime
  durationMinutes: number;
  status: "scheduled" | "completed" | "skipped" | "rescheduled";
  linkedSessionId?: string;      // set when the session actually starts
  reminderSent: boolean;
  externalEventId?: string;      // Google/Outlook event ID for sync
  createdAt: string;
  updatedAt: string;
}

interface WeeklyAvailability {
  userId: string;
  slots: AvailabilitySlot[];
}

interface AvailabilitySlot {
  dayOfWeek: 0 | 1 | 2 | 3 | 4 | 5 | 6;  // 0 = Sunday
  startTime: string;   // "HH:MM"
  endTime: string;     // "HH:MM"
  timezone: string;    // IANA timezone, e.g. "Europe/Rome"
}
```

---

## Gamification & Streaks

| Achievement | Description |
|---|---|
| 🔥 Streak | Consecutive days with at least one completed session |
| 📅 Consistent | Completed all planned sessions in a week |
| 🚀 Ahead of schedule | Completed a path phase early |
| 💯 Area Master | Reached 100 % in a macro-area |

Streaks are shown prominently on the dashboard and the calendar streak view. Breaking a streak is forgiven once per month (a "freeze" token) to avoid discouraging users after holidays or illness.
