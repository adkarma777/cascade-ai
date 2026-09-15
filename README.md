#Cascade — AI Productivity Companion

> *"Don't miss deadlines. Let agents handle it."*

A multi-agent AI productivity system that turns a plain-English goal into a fully planned, prioritized, scheduled, and continuously self-correcting project — powered by a 15-agent pipeline, your choice of Groq or Gemini as the LLM provider, and Google Calendar auto-scheduling. When the AI pipeline isn't wanted or available, **Manual Todo Mode** builds the same tracked, schedulable project by hand instead — see [Key Features](#-key-features) below.

---

## 🤖 The 15-Agent Pipeline

Every task you type goes through a live, streaming agent pipeline (`server/agents/orchestrator.js`), each step's thinking streamed to the UI in real-time over Server-Sent Events:

```
Your Input (natural language)
       │
       ▼
 [0] Preferences load        — Firestore   — day/night scheduling preference
 [1] Memory Agent            — Firestore + LLM fallback — past-project history/success rate
 [2] Evaluation Benchmark    — Firestore   — read-only load of historical quality scores
 [3] Intent Context Agent    — LLM         — category, complexity, deadline inference
 [4] Knowledge Acquisition   — LLM + web   — learning objectives, concept graph, verified resource links
 [5] Prioritization Agent    — LLM         — risk/urgency scoring
 [6] Planning Agent          — LLM         — 5-level hierarchy: Milestones→Modules→Tasks→Execution Steps
 [7] Review Agent            — LLM         — plan quality gate (up to 2 auto-revisions)
 [8] Dependency Analysis     — LLM         — topological ordering, critical path, parallel groups
 [9] Time Estimation Agent   — LLM         — multi-factor duration estimates per task
[10] Deadline Feasibility    — deterministic + LLM — hard feasibility check before any schedule is built
[11] Scheduler Agent         — deterministic + LLM — day/night-aware slot placement, avoids Calendar conflicts
[12] Google Calendar Agent   — googleapis  — creates/updates real calendar events
[13] Progress Tracking Agent — deterministic — live risk score, initial status
[14] Evaluation Benchmark    — deterministic — records this run's quality snapshot
    + Replanning Agent       — triggered automatically by the 30-min cron, or on demand — reassigns missed/overrun tasks
    + Briefing Agent         — daily cron — morning summary + focus schedule
```

---

## 🧠 Memory & Personalization

The **Memory Agent** reads `task_history` and `user_benchmarks` for the signed-in user and builds a profile (past similar projects, success rate, common failure patterns, optimal work hours) that downstream agents (Time Estimation, Scheduler) read from `context.memory`. With fewer than 5 past projects it falls back to an LLM-generated starting profile instead.

Once a user has completed at least 2 timed tasks in a category (coding, writing, research, design, debugging, revision, reading), the **Time Estimation Agent** blends its own LLM estimate with that user's real demonstrated pace for the category — 60% LLM judgment of *this* task's difficulty, 40% the user's measured speed deviation from the average. Below that sample threshold, estimates are LLM-only; there's no fake data blended in as a placeholder.

The **Evaluation Benchmark Agent** is purely deterministic (no LLM calls) — it scores every run across 7 categories (planning quality, scheduling accuracy, dependency health, estimation accuracy, knowledge quality, calendar reliability, productivity) and appends a snapshot after every pipeline run and every task completion, so the system's own quality is trackable over time.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **AI Models** | Groq (Llama 3.3 70B, default) **or** Google Gemini — user picks the provider *and* the specific model per key |
| **Backend** | Node.js + Express |
| **Database** | Firebase Firestore |
| **Auth** | Firebase Authentication (Google Sign-In) |
| **Calendar** | Google Calendar API v3 (OAuth2 read/write, free/busy lookups) |
| **Frontend** | React + Vite + Tailwind CSS |
| **Real-time** | Server-Sent Events (agent trace streaming) |
| **Scheduling** | node-cron — progress sweep every 30 min; morning briefing daily at 03:30 UTC, with a 04:30 UTC catch-up sweep |

---

## 📁 Project Structure

```
cascade/
├── server/
│   ├── index.js                          # Express server + cron (progress sweep, briefing)
│   ├── config/
│   │   ├── Llm.js                        # Groq/Gemini client factory, retries, JSON repair, cost tracking
│   │   └── firebase.js                   # Firebase Admin SDK
│   ├── agents/
│   │   ├── orchestrator.js               # Pipeline coordinator + SSE + Firestore persistence
│   │   ├── contextManager.js             # PlanningContext shape, Firestore (de)serialization, client shapes
│   │   ├── eventBus.js                   # Internal agent lifecycle events
│   │   ├── memory_agent/                 # Past-project history + success rate
│   │   ├── intent_context_agent/         # Category/complexity/deadline inference
│   │   ├── knowledge_acquisition_agent/  # Learning resources + live link verification
│   │   ├── prioritization_agent/         # Risk/urgency scoring
│   │   ├── planning_agent/               # Milestones → Modules → Tasks → Execution Steps
│   │   ├── review_agent/                 # Plan/schedule quality gate
│   │   ├── dependency_analysis_agent/    # Topological order, critical path
│   │   ├── time_estimation_agent/        # Multi-factor duration estimates
│   │   ├── deadline_feasibility_agent/   # Deterministic feasibility + reconciliation suggestions
│   │   ├── scheduler_agent/              # Day/night-aware slot placement
│   │   ├── google_calendar_agent/        # Free/busy lookup + event sync
│   │   ├── progress_tracking_agent/      # Live risk score, escalation detection
│   │   ├── replanning_agent/             # Reassigns missed/overrun tasks, re-syncs calendar
│   │   ├── evaluation_benchmark_agent/   # 7-category deterministic quality scoring
│   │   ├── briefing_agent/               # Daily morning briefing
│   │   ├── shared/                       # agentRunner, validator, logger, firestoreUtil,
│   │   │                                 # crossProjectBusySlots, taskCategory (pace classifier)
│   │   └── *_legacy.js                   # Superseded flat-schema agents, kept for reference
│   ├── routes/
│   │   ├── tasks.js                      # initiate / manual / stream / complete / archive / replan
│   │   ├── projects.js                   # Project Workspace read/write surface (steps, notes, reorder)
│   │   ├── calendar.js                   # OAuth flow + events
│   │   ├── settings.js                   # API key, scheduling preferences, onboarding flag
│   │   ├── briefings.js                  # Daily briefing endpoints
│   │   └── auth.js                       # Token verification + profile
│   └── middleware/auth.js                # Firebase token verification
│
├── client/src/
│   ├── App.jsx                           # Router + auth guard
│   ├── api/index.js                      # Typed API client
│   ├── context/AuthContext.jsx           # Firebase auth state + "switch account" flow
│   ├── hooks/useSSE.js                   # EventSource lifecycle hook
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── ManualProjectBuilder.jsx      # AI-optional: hand-build a project's modules/subtasks
│   │   ├── ProjectWorkspace.jsx          # Overview/Roadmap/Schedule/Resources/Analytics/Notes/Settings tabs
│   │   └── TaskWorkspace.jsx             # Single task detail, markdown notes, Focus Mode
│   └── components/
│       ├── Onboarding.jsx                # 4-slide first-run overlay, shown once
│       ├── Dashboard.jsx                 # Project Cards grid — the home page
│       ├── ProjectCard.jsx               # Per-project summary, archive, "let AI enhance"
│       ├── TaskInput.jsx                 # NL input → pipeline trigger
│       ├── AgentTrace.jsx                # Live SSE agent thinking panel
│       ├── ApiKeySetup.jsx               # Provider + model picker
│       ├── CalendarConnect.jsx           # Google Calendar OAuth connect/disconnect
│       ├── CalendarSyncToggle.jsx        # Per-project calendar sync on/off
│       ├── SchedulePreferences.jsx       # Working-hours window, weekend mode, daily capacity
│       ├── RoadmapTree.jsx               # Milestones → Modules → Tasks tree, drag-to-reorder
│       ├── ExecutionStepItem.jsx         # Interactive execution-step row, markdown notes
│       ├── MarkdownText.jsx              # Dependency-free renderer for task/step notes
│       ├── FocusMode.jsx                 # Distraction-free "Start Working" view + focus timer
│       ├── NextBestAction.jsx            # Continue-working suggestion card
│       ├── ResourceLink.jsx              # Renders a resource; inert text if no confident URL
│       ├── RiskMeter.jsx                 # Animated arc gauge (0–100)
│       ├── dailyBriefing.jsx             # Morning briefing card
│       ├── Breadcrumbs.jsx
│       └── Header.jsx
│
├── firestore.rules                       # Security rules (owner-only access)
├── firestore.indexes.json                # Composite indexes (queries also degrade gracefully without them)
├── firebase.json                         # Hosting (SPA rewrites, cache/security headers) + Firestore config
├── render.yaml                           # Render blueprint for the backend service
└── .gitignore
```

> `server/.env.example` and `client/.env.example` list every variable each side
> actually reads — copy them to `.env` to get started (see Local Setup below).

## 🎯 End-to-End Workflow

```text
Natural Language Task
        │
        ▼
 Memory + Benchmark (history load)
        │
        ▼
 Intent → Knowledge → Prioritization → Planning ⇄ Review
        │
        ▼
 Dependency Analysis → Time Estimation → Deadline Feasibility
        │
        ▼
 Scheduler Agent (day/night-aware, avoids Calendar conflicts)
        │
        ▼
 Google Calendar Events
        │
        ▼
 Progress Tracking (cron, every 30 min)
        │
        ├── on track ──────────────► keep going
        └── missed/overrun ───────► Replanning Agent → reschedule + re-sync Calendar
        │
        ▼
    Task Completed 🎉
```

---

## 🚀 Local Setup

### Prerequisites
- Node.js 18+
- A **Groq** API key and/or a **Google Gemini** API key (either works; users can also supply their own key per-account in the app)
- A Google Cloud project with **Calendar API** and **Firebase** enabled
- Firebase project with **Firestore** and **Authentication** (Google provider) enabled

### 1. Clone & Install

```bash
git clone https://github.com/YOUR_USERNAME/cascade.git
cd cascade

# Install backend
cd server && npm install

# Install frontend
cd ../client && npm install
```

### 2. Configure Backend

```bash
cd server
cp .env.example .env
```

Fill in `.env`:

```env
GROQ_API_KEY=           # console.groq.com (default provider — fast + free tier)
GEMINI_API_KEY=         # Google AI Studio → Get API Key (fallback provider)
GOOGLE_CLIENT_ID=       # Cloud Console → APIs & Services → Credentials
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:5000/api/calendar/callback
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=  # From Service Account JSON
FIREBASE_PRIVATE_KEY=   # From Service Account JSON (include quotes)
CLIENT_URL=http://localhost:5173
PORT=5000
```

Every variable above is actually read by the server — auth is stateless (Firebase ID
tokens verified per-request in `middleware/auth.js`), so there is no session secret.

### 3. Configure Frontend

```bash
cd client
cp .env.example .env
```

Fill in `.env`:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_API_URL=http://localhost:5000
```

### 4. Google Cloud Setup

In [Google Cloud Console](https://console.cloud.google.com):

1. Enable **Google Calendar API**
2. Create **OAuth 2.0 credentials** (Web application type)
3. Add authorized redirect URIs:
   - `http://localhost:5000/api/calendar/callback` (dev)
   - `https://your-deployed-url/api/calendar/callback` (prod)
4. Add authorized JavaScript origins:
   - `http://localhost:5173` (dev)
   - `https://your-project.web.app` (prod)

### 5. Firebase Setup

In [Firebase Console](https://console.firebase.google.com):

1. **Authentication** → Sign-in method → Enable **Google**
2. Add `localhost` and your production domain to Authorized domains
3. **Firestore** → Create database (production mode)
4. Deploy security rules: `firebase deploy --only firestore:rules`
5. **Deploy composite indexes — required:** `firebase deploy --only firestore:indexes`
   The *agents* (Memory, Evaluation Benchmark, Knowledge Acquisition cache) deliberately
   avoid needing an index — they filter on one field and sort in memory. But the two
   list endpoints behind the home page, `GET /api/projects` and `GET /api/tasks`, page
   with `.where('userId').orderBy('createdAt').limit(50)`, which Firestore cannot serve
   without the `tasks` composite index. Skip this step and the dashboard fails with
   `FAILED_PRECONDITION: The query requires an index`.
   These two can't use the in-memory trick the agents use: dropping `.orderBy` would make
   `.limit(50)` return an arbitrary 50 documents rather than the newest 50, and sorting
   those in memory would silently show the wrong projects. Keeping the index is correct;
   the alternative is an unbounded read of every task a user owns.
6. **Project Settings** → Service Accounts → Generate new private key → save JSON
7. **Project Settings** → Your apps → Add Web App → copy config values

### 6. Run Locally

```bash
# Terminal 1 — Backend
cd server && npm run dev

# Terminal 2 — Frontend
cd client && npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### 7. Run the Tests

```bash
cd server && npm test
```

**381 tests, all passing.** They run on Node's built-in test runner (`node --test`,
no test framework dependency) and are fully hermetic — every agent's pure logic is
covered without touching the network, Firestore, or an LLM, so the suite needs no
`.env` and no API key to run.

---

## 🌐 Deployment

The repo ships with a Render blueprint for the backend and a Firebase Hosting
config for the frontend.

### Backend → Render

1. Push the repo to GitHub
2. [render.com](https://render.com) → **New** → **Blueprint** → connect the repo —
   Render reads `render.yaml` and creates the service automatically
3. Fill in the `sync: false` environment variables in the Render dashboard
   (they're intentionally not stored in the repo)
4. Set `GOOGLE_REDIRECT_URI` to `https://<your-render-url>/api/calendar/callback`
   and `CLIENT_URL` to your deployed frontend origin
5. Add that same redirect URI to the OAuth client in Google Cloud Console —
   it must match exactly or the Calendar connect flow fails

> On Render's free tier the service spins down after ~15 minutes of inactivity.
> Since the progress sweep and briefing are `node-cron` jobs inside the server
> process, they only fire while the service is awake — use a paid instance if you
> need the autonomous replanning to run reliably around the clock.

### Frontend → Firebase Hosting

```bash
npm install -g firebase-tools
firebase login

cd client && npm run build
cd .. && firebase deploy --only hosting
```

Set `VITE_API_URL` to your Render URL **before** building — Vite inlines env vars
at build time, so changing it afterwards has no effect without a rebuild.

Deploy the Firestore rules and indexes too, if you haven't already:

```bash
firebase deploy --only firestore:rules,firestore:indexes
```

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Natural Language Input** | Type tasks exactly as you'd say them |
| **Manual Todo Mode** | Bypass the 15-agent pipeline entirely and hand-build a project (title, modules, subtasks) via **"Add manually →"** — stays usable offline or when the API quota is exhausted, with a one-click **"Let AI enhance this"** upgrade path once you're ready |
| **First-Run Onboarding** | A 4-slide overlay walks brand-new users through the pipeline, Calendar sync, and quick-start tips — shown once, never again after dismissal |
| **Live Agent Trace** | Watch each of the 15 agents think in real-time (SSE streaming) |
| **Bring Your Own Key** | Use the shared quota, or add a personal Groq/Gemini key and pick the exact model |
| **Verified Resource Links** | Every learning resource URL is actually checked (HEAD/GET) before being shown — dead or hallucinated links are blanked instead of shipped |
| **Day/Night Scheduling Preference** | Choose whether new tasks get scheduled into an early (7–19), balanced (9–21), or late/night (12–24) working-hours window |
| **Weekend Scheduling Modes** | Four presets — skip weekends, light (50%), full parity, or weekend-heavy (150%, for users whose main work time *is* the weekend) |
| **User-Defined Daily Capacity** | A 0.5–12h/day stepper replaces the old one-size-fits-all 2h/day assumption, feeding both the scheduler and its feasibility checks |
| **Calendar-Aware Scheduling** | The scheduler reads your real Google Calendar free/busy blocks and places tasks around your existing commitments |
| **Cross-Project Conflict Detection** | The scheduler also checks your *other* Cascade projects' scheduled slots, so two concurrent projects can't silently double-book the same hour |
| **Priority-Weighted Within-Day Ordering** | Same-day tasks are deterministically ordered critical → high → medium → low (buffer/review always last), not left to whatever order the dependency sort produced |
| **Historical Pace Calibration** | Time estimates blend the LLM's judgment with your own demonstrated speed per task category, once enough completed history exists |
| **Per-Project Calendar Sync Toggle** | Opt individual projects in or out of Google Calendar syncing, independent of the global connection |
| **Automatic Missed-Task Reassignment** | A 30-minute sweep detects overrun/at-risk tasks and automatically reschedules them, re-syncing Google Calendar — no manual intervention needed (a manual "Reschedule now" button is also available) |
| **Project Workspace** | Dashboard → Project Workspace → Task Workspace navigation with Overview, Roadmap, Schedule, Resources, Analytics, Notes and Settings tabs |
| **Drag-to-Reorder Subtasks** | Manually override the AI's task order within a module via native drag-and-drop — the Dashboard's "Continue Working" suggestion picks it up too |
| **Markdown Notes** | Task- and step-level notes support `**bold**`, `*italic*`, `` `code` ``, links, and bullet lists |
| **Focus Timer** | Starting a step in Focus Mode marks it in-progress and times your actual working session; completing it reports real elapsed minutes instead of only deriving duration from timestamps |
| **Switch Google Account** | A one-click "Use a different Google account" flow on the login page, no sign-out detour required |
| **Archive (Soft-Delete)** | Removing a project from the Dashboard preserves its Firestore history for the Memory Agent instead of hard-deleting it |
| **Risk Score (0–100)** | Live, recalculated score per project from the gap between time-elapsed and work-completed |
| **Deterministic Feasibility Gate** | A hard deadline is checked against real available capacity before any LLM ever proposes a schedule — infeasible plans get an honest, task-grounded reconciliation suggestion instead of a fabricated one |
| **7-Category Benchmarking** | Every run's planning quality, scheduling accuracy, dependency health, estimation accuracy, and more are scored and tracked over time |
---

# 💡 Why Cascade?

Unlike traditional task managers, **Cascade acts as an intelligent productivity partner**.

It doesn't simply record tasks—it understands user intent, learns from past behavior, creates personalized execution strategies, schedules work automatically around your real calendar, your own day/night rhythm, and your weekend availability, catches itself when a task is missed, and continuously adapts plans until the goal is achieved. And when you'd rather skip the AI entirely, Manual Todo Mode gives you the same tracked, schedulable project without it.

> **From natural language → to intelligent execution → to successful completion.**
