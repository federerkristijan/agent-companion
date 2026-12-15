# Agent Companion

An AI-powered multi-agent system that monitors and manages a personal website, with an Android companion app as the control interface.

## Architecture

```
Android App (Expo)
    ↕ Supabase Realtime
Supabase (Postgres + Edge Functions)
    chat-router (Deno) — injection guard, classifies intent (chat / search / blog)
        ├── chat   → GPT-4o reply, optional image generation
        ├── search → Tavily web search + GPT-4o reply
        └── blog   → enqueued in the `agent_jobs` table
Hetzner server (separate repo: agent-companion-api)
    worker.py — polls `agent_jobs`
    → Blog team (LangGraph): research → write → verify → pick image → publish
    → writes the `blog` row, rendered by the site (Next.js on Vercel)
```

## Agents

| Agent | Role | Trigger |
|---|---|---|
| chat-router | Injection guard, classifies intent, handles chat and search | Supabase DB webhook → Edge Function |
| Blog team | Research, write, verify, pick image, publish | `agent_jobs` row → server worker |

## Companion App

Android app (Expo) — distributed via Google Play internal testing.

**Screens:**
- **Home** — dashboard with quick-action cards and app version
- **Chat** — send instructions and receive agent replies (Supabase Realtime)
- **Calendar** — Google Calendar and Gmail events with reminders
- **Alarms** — recurring alarms with day-of-week selection

## Stack

- **Agents** — Python, LangGraph, on a Hetzner server (separate repo)
- **AI** — OpenAI (GPT-4o, GPT-4o-mini for intent classification, gpt-image-1); Tavily for web search
- **Chat router** — Supabase Edge Function (Deno/TypeScript)
- **Database** — Supabase (Postgres + Realtime)
- **Mobile** — Expo (React Native, Android)
- **Site** — Next.js on Vercel

## Structure

```
mobile/                 # Expo companion app
supabase/
  functions/
    chat-router/          # Edge Function — intent classifier and chat handler
    generate-image/       # Edge Function — image generation
    suggest-image-prompt/ # Edge Function — image prompt suggestions
  migrations/             # DB schema
.github/workflows/        # Security checks (SBOM, CodeQL, dependency review)
docs/                     # Project brief, TODO, ideas
```

## Setup

### Supabase Edge Function secrets
Set these in the Supabase dashboard under Project Settings → Edge Functions:
- `OPENAI_API_KEY`
- `TAVILY_API_KEY`

### Supabase Database Webhook
Create a webhook in the Supabase dashboard under Database → Webhooks:
- Table: `messages`, Event: `INSERT`
- URL: `https://<project-ref>.supabase.co/functions/v1/chat-router`
- HTTP method: POST
