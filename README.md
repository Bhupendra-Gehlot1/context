# Context — Conversations that don't lose their meaning.

**Context is a real-time team chat application designed to solve a problem beyond messaging: keeping everyone on the same page.**

Conversations move fast. People join late, important questions get buried, and catching up often means scrolling through hundreds of messages.

Context makes those conversations easier to follow.

It combines real-time messaging with live presence, typing indicators, conversation summaries, and open-question tracking — helping teams stay aligned without constantly scrolling.

**[Live Demo](https://get-context.netlify.app/)

---

## What makes Context different?

Most chat applications focus on delivering messages. Context focuses on making those messages useful.

| Feature | What it does |
|---|---|
| **Real-time messaging** | Send and receive messages instantly, with persistent conversation history. |
| **Live presence** | See who's online and when participants join or leave. |
| **Typing indicators** | Know when someone is actively composing a message. |
| **Catch Me Up** | Get a concise overview of recent discussions without reading every message. |
| **Open Questions** | Automatically identify questions and keep unanswered ones visible until someone responds. |

### Catch Me Up

Joining a conversation late shouldn't mean reading everything you missed.

Catch Me Up analyzes recent messages locally and generates a structured overview covering:

- Active participants
- Main discussion topics
- Recent activity
- Unanswered questions

No external AI API or inference service is required. Summaries are generated using lightweight, deterministic message-analysis logic.

### Open Questions

Important questions frequently disappear into busy conversations.

Context identifies question-like messages and surfaces them in a dedicated view.

For example:
- "Can someone review my PR?"
- "Should we deploy this today?"
- "Who is handling the API integration?"

Questions remain visible until another participant responds, making it easier to identify discussions that still need attention.

---

## How it works

The application uses Supabase as its persistence and realtime infrastructure.

```mermaid
flowchart TD
    A[User opens Context] --> B[Choose display name]
    B --> C[Join shared conversation]
    C --> D[Send message]
    D --> E[Supabase Database]
    E --> F[Realtime Subscriptions]
    F --> G[Other connected users]

    E --> H[Message Analysis]
    H --> I[Catch Me Up]
    H --> J[Open Questions]

    C --> K[Presence Channel]
    K --> L[Online Participants]

    C --> M[Typing Activity]
    M --> N[Typing Indicators]
```

The browser handles application interactions and local message analysis, while Supabase provides persistent storage and realtime synchronization.

---

## Engineering decisions

The goal was to keep the system straightforward without introducing infrastructure that doesn't add meaningful value.

### 1. React + Vite

Context is an interactive, realtime application rather than a content-driven website.

React with Vite provides:
- Fast development and build times.
- A component-driven UI architecture.
- Straightforward client-side state management.
- No unnecessary server-side rendering complexity.

### 2. Supabase instead of custom WebSocket infrastructure

Realtime communication requires reliable synchronization, not necessarily a custom realtime server.

Supabase provides:
- PostgreSQL for persistent storage.
- Realtime subscriptions for message updates.
- Presence channels for participant tracking.
- A managed infrastructure with a usable free tier.

This keeps the application lightweight while allowing the product to focus on communication rather than infrastructure maintenance.

### 3. Local message analysis instead of external AI

Catch Me Up and Open Questions are implemented using local business logic.

This avoids:
- External API dependencies.
- Inference latency.
- Usage-based API costs.
- Additional infrastructure and failure points.

The tradeoff is that heuristic summaries are less sophisticated than LLM-generated summaries, but they remain predictable and inexpensive.

### 4. Feature-first architecture

The codebase separates application infrastructure, shared functionality, and individual product features.

```text
src/
├── app/
│   ├── routes/
│   ├── providers/
│   └── initialization/
│
├── core/
│   ├── api/
│   ├── repositories/
│   ├── services/
│   ├── models/
│   ├── constants/
│   └── utilities/
│
├── features/
│   ├── chat/
│   ├── summary/
│   ├── reminders/
│   └── presence/
│
├── shared/
│   └── reusable UI components/
│
└── assets/
```

**The separation is intentional:**

- `app/` handles application setup and routing.
- `core/` contains shared business logic and data access.
- `features/` keeps product-specific functionality together.
- `shared/` contains reusable UI components.

Repositories are responsible for communicating with Supabase, while services encapsulate business logic.

---

## Product flow

### Joining a conversation
1. Open Context.
2. Choose a display name.
3. Join the shared conversation.
4. Start participating immediately.

### Sending a message
1. Compose and send a message.
2. Persist it in Supabase.
3. Realtime subscriptions distribute the update.
4. Other connected participants receive the message.

### Catching up
1. Open the conversation.
2. Select Catch Me Up.
3. Recent messages are analyzed locally.
4. Review the generated discussion overview.

### Tracking open questions
1. A participant asks a question.
2. Local detection logic identifies the question.
3. The question appears in the dedicated panel.
4. A subsequent response allows it to be marked as answered.

---

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 19 |
| Language | TypeScript |
| Build tooling | Vite |
| Styling | Tailwind CSS v4 |
| Routing | React Router |
| Database | PostgreSQL |
| Backend services | Supabase |
| Realtime | Supabase Realtime |
| Hosting | Netlify |

---

## Running locally

### Prerequisites

- Node.js 20+
- npm
- A Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/Bhupendra-Gehlot1/context.git
cd context
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Supabase

Create a Supabase project and execute the SQL schema provided in:

```text
supabase/schema.sql
```

Enable Realtime for:
- `messages`
- `questions`

Get your project URL and anon key from Supabase Settings → API.

### 4. Configure environment variables

Create a `.env` file:

```bash
cp .env.example .env
```

Add your credentials:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 5. Start the application

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

### 6. Production build

```bash
npm run build
npm run preview
```

---

## Current product boundaries

Context currently provides a single shared conversation room with display-name-based participation.

There is no account authentication or workspace management. Conversation summaries and question detection use local heuristics rather than external AI services.

These boundaries keep the current experience focused. They should not be confused with features that have already been implemented.

---

## The idea behind Context

A conversation is more than a sequence of messages.

It's a collection of decisions, questions, updates, and ideas that people need to stay connected to.

Context explores how a lightweight communication tool can make that information easier to follow — so teams spend less time catching up and more time moving forward.

**Less scrolling. Fewer missed questions. Better shared understanding.**
