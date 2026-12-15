# Ideas — R&D backlog

> Brainstorm only, nothing here has been decided. Moving an idea into [TODO.md](TODO.md) is what commits us to it.
>
> **Long-term goal:** build a daily companion and use it to showcase Kristijan's engineering skills.

Sizes: **S** = one session · **M** = a few sessions · **L** = a multi-week project.

---

## Kristijan's list

### 1. Housekeeping — sort out the root `.md` files · S

- Keep only the 9 standard files in the root. Done: `PROJECT_BRIEF.md`, `TODO.md` and `ideas.md` now live in `docs/`.
- Rewrite `PROJECT_BRIEF.md`. It still says GitHub Actions runs the agents, Supabase is the only backend, and iOS is out of scope, and all three are now wrong.
- Fix the stale docs already listed in `SESSION_CONTEXT.md`: `README.md` architecture, `SECURITY.md` §1/2/5/6, `dependabot.yml`.
- **Push:** add `docs/architecture.md` with one diagram (app ↔ Supabase ↔ Hetzner worker ↔ site) as the single source for the architecture. The README then just links to it.

### 2. Global agent governance rules — source of truth · M

- One document, versioned in git, that every agent and every spawned sub-agent loads. It covers:
  - **Permissions:** what each agent may read and write (tables, APIs, the site repo).
  - **Human-in-the-loop:** which actions need approval and which run on their own. The current brief allows read-only checks only.
  - **Spawning:** who may spawn whom, max depth, budget per job, timeouts.
  - **Prompt-injection policy:** untrusted inputs (emails, web pages) are data, never instructions.
  - **Logging and audit:** every action written to an `agent_actions` table.
- **Push:** split it into a human-readable `GOVERNANCE.md` and a machine-readable `governance.yaml`. The worker enforces the YAML in code (allowlists, budgets) instead of only putting it in the prompt. That gives you real guardrails and makes a strong showcase piece.
- Kristijan is working on this in parallel.

### 3. Better UI for the app · M–L

- Design system first: tokens, dark/light theme, a shared component set. Then screen-by-screen redesign.
- **Push:** a "Today" home screen: next events, alarms, unread important mail, pending agent approvals. That one screen turns the app into a daily companion.

### 4. Daily-life features

| | Idea | Size | Notes |
| --- | --- | --- | --- |
| 4a | **Finish alarm** | S–M | The TODO already asks for a music file playing the first 8 s. Android exact alarms need the `SCHEDULE_EXACT_ALARM` permission and must survive Doze. |
| 4b | **Fix chat** | M | First find out what's broken. Then: streaming replies, markdown/code rendering, job-status cards for queued `agent_jobs`. |
| 4c | **All emails (Gmail + Outlook)** | L | Gmail API + Microsoft Graph. Read-only summary and triage agent; replies behind approval. |
| 4d | **Calendar → organizer (Google + Teams)** | L | Google Calendar API + Microsoft Graph (the same Graph auth as Outlook, so build them together). Merge both into one timeline. Feeds the "Priority setter" already in TODO. |

### 5. CI/CD with GitHub Actions · M

- This repo: lint, typecheck, tests, and the EAS build for the APK on tag.
- Server repo: tests, then deploy to Hetzner (SSH or a container registry pull).
- Fix CodeQL (it still scans `python`, and that code has left this repo).
- **Push:** this replaces the manual "copy to server, paste back" loop with real deploys. That's a big quality-of-life gain and good to show off.

### 6. Everything through Infisical · M

- One secret source for the app build, Edge Functions, the Hetzner worker and CI. Use Infisical machine identities, not long-lived tokens.
- Also the home for the OAuth tokens that mail and calendar will need.

### 7. Migrate the DB from Supabase to Hetzner · L

- Move the database onto the own server.

### 8. Desktop and iOS versions · M–L

- iOS: Expo already supports it. The cost is an Apple developer account plus signing; TestFlight replaces "local APK".
- Desktop: Expo web wrapped in Tauri or Electron, or a menu-bar companion.

### 9. Security · ongoing

- Governance enforcement (#2), Infisical (#6), CodeQL and Dependabot fixed (#5).
- Prompt-injection guards: check that `_validate_user_message()` survived the server move.
- Supabase RLS audit: every table locked to the single user.
- Hetzner hardening: firewall, SSH keys only, fail2ban, automatic updates, backups.
- **Push:** a threat model doc (`docs/threat-model.md`). It is a real showcase item for a security-minded portfolio.

### 10. Admin dashboard for all agents · L

- A UI to maintain and observe every agent across all projects, plus the MCP server (yet to be built).
- Ideas inside it: live agent and job list, logs and traces per run, cost and token usage, failure alerts, start/stop/retry, config and prompt versions, governance rules (#2) shown per agent.

---

## More ideas

### 11. Morning brief · M

- One push notification at 7:30: weather, calendar, top mails, agent results.

### 12. Approval inbox · S–M

- One screen for everything agents want to do. The brief's human-in-the-loop never got a UI.

### 13. Agent cost and failure screen · M

- Cost per job, tokens, duration and failures on one screen.

### 14. Agent memory · L

- Agents remember preferences and past decisions.

### 15. Voice input · S–M

- Speech-to-text in chat.

### 16. Case-study page on kf-portfolio · S

- Architecture, governance and security of this project.

### 17. UTCP server and client · M–L

- Universal Tool Calling Protocol: an alternative to MCP. Tools describe how to call them directly (HTTP, CLI, …), with no wrapper server in between.
- A UTCP server exposes the companion's tools; a UTCP client lets agents call them.
