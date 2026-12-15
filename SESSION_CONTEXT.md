# Session Context

> Living context store. Read at session start, updated as work progresses, finalized when drafting a PR. See [SESSION_WORKFLOW.md](SESSION_WORKFLOW.md) for the protocol.

## Snapshot

- **Date:** 2026-12-15
- **Branch:** `docs/housekeeping` (PR drafted, not yet merged). Last merged: PR #33 (`todo-list`).
- **Focus:** idea #1 from [docs/ideas.md](docs/ideas.md) — housekeeping. Done on this branch. The blog caption & sources work (server) is still paused after Unit 2.
- **This session:**
  - Brainstormed ideas into [docs/ideas.md](docs/ideas.md): #1–10 and #17 (UTCP server/client) from Kristijan, #11–16 added and kept. **Nothing there is accepted yet.**
  - Fixed the failing SBOM check (grype): same-major `overrides` in `mobile/package.json`, React Navigation updated within v7 (drops runtime `decode-uri-component`), and documented `.grype.yaml` ignores for build-time `tar` (needs tar 8) and `image-size` (no fix). `npm audit` locally shows only those two as High. grype is not installed locally — CI on the PR is the final check.
  - Moved `PROJECT_BRIEF.md` and `TODO.md` into `docs/` and fixed all links. The root now holds only the 9 standard files.
  - Brought `README.md`, `SECURITY.md` and `.github/dependabot.yml` in line with the post-migration setup. Marked `docs/PROJECT_BRIEF.md` as a historical document.

## Project

Agent Companion — AI agents that monitor and manage Kristijan's personal website, controlled from an Android (Expo) companion app over Supabase. Overview: [README.md](README.md) (current architecture) and [PROJECT_BRIEF.md](docs/PROJECT_BRIEF.md) (original brief, historical). Backlog: [TODO.md](docs/TODO.md).

### Where the code lives (resolved — important)

- **LOCAL** — this repo (`agent-companion`): Expo app (`mobile/`) + Supabase Edge Functions and migrations (`supabase/`). `chat-router` only **enqueues** complex tasks (e.g. blog jobs) into `agent_jobs`. **No agent code here** — `agents/` was migrated to the server.
- **SERVER** — Hetzner, `/opt/agent-companion-api` (separate git repo): the LangGraph worker that generates the article and writes the `blog` row. **All generator code lives here.**
  - Blog team: `team/blog/{state,researcher,writer,verifier,image_picker,publisher}`; orchestrator `tasks/blog_agent.py`; `team/team_lead.py`; `worker.py`.
  - Flow: `load → research → write → verify → pick_image → select_image → publish`.
  - `publisher/agent.py` builds the row and calls `table("blog").insert(row)`.
  - **Gotcha:** state survives between turns only if the field is listed in `METADATA_FIELDS` (`tasks/blog_agent.py`).
- **SITE** — `kf-portfolio` (Next.js on Vercel): renders the `blog` table; the column contract below comes from there.

### Server collaboration workflow

We discuss/research/build **locally (here)**; Kristijan copies the change to the **server** and pastes the file back for verification. Verification is always against **ground truth** (`cat` the server file) — never the draft echoed back. Claude has no server access.

## In-flight work — blog cover-image caption & sources (SERVER repo)

Populate two new Supabase `blog` columns from the article generator.

**Column contract (from `kf-portfolio`)**

- `cover_image_caption` — `text`, nullable — one-line caption under the cover image (attribution/provenance). `NULL` if none → renders as `<figcaption>`.
- `sources` — `jsonb`, nullable — ordered `{label, url}[]`, absolute URLs. `NULL`/`[]` if none → renders as a "Sources" link list after the body.
- Conventions: tags ≤ 3, lowercase (acronyms lowercase in storage — `ai`, not `AI`); source labels short/descriptive.

**Units** — status as last recorded (snapshot of 2026-07-14); the server has not been re-checked since.

- [x] **Unit 1 — model:** added `cover_image_caption: str` + `sources: list` to `BlogState` (`team/blog/state.py`). Verified.
- [x] **Unit 2 — persistence:** both written into the insert row in `publisher/agent.py` as `state.get(...) or None` (empty → SQL `NULL`, per contract); schema comment updated. Verified.
- [ ] **Unit 3 — produce `sources`** (`researcher/agent.py`, `writer/agent.py`). **Blocked on:** `cat team/skills/web_search/web_search.py` from the server. Design preference: **deterministic capture of real search-result URLs** — avoid LLM-invented links.
- [ ] **Unit 4 — produce `cover_image_caption`** (`image_picker/agent.py`) — derive from the chosen image (Unsplash `credit` vs AI-generated).
- [ ] **Unit 5 — persist across turns:** add both to `METADATA_FIELDS` (`tasks/blog_agent.py`) and the init dicts (`team/team_lead.py`).
- [ ] **Unit 6 — docs / CHANGELOG.**

Units 1–2 are safe on their own: until producers exist, both columns write `NULL` and the site renders exactly as before.

## Decisions / conventions

- Session context: **two files** — `SESSION_WORKFLOW.md` (rules) + `SESSION_CONTEXT.md` (state).
- Global standard (`~/.claude/CLAUDE.md`): required project files + their order — all nine present (checked 2026-12-15).
- The unit checklist lives both here and in `docs/TODO.md` — tick them together.
- Root holds only the 9 standard files; everything else goes in `docs/`.
- Docs describe only what can be confirmed from code or ground truth — no guessed agents or features.
- `docs/ideas.md` is a brainstorm, not a backlog: an idea counts only once it moves into `docs/TODO.md`. Ideas are not ordered or prioritised.
- `BlogState` types use bare `str` / `list` to match the file's house style; the `""`→`None` conversion happens at the DB write to honor the "NULL if none" contract.

## Next steps

**Kristijan defines the next task at session start — don't pick or assume one.** Work on a new branch off `main`. Open items, for reference only:

- **In-flight:** blog caption & sources — Units 3–6 open (status above).
- **Backlog:** [TODO.md](docs/TODO.md).
- **Ideas (not accepted):** [ideas.md](docs/ideas.md).

### Still open after the migration cleanup

- **Lead for TODO "test CodeQL, why it is failing":** `.github/workflows/codeql.yml` still analyses `python`; with `agents/` gone that job probably has no code to scan. Confirm against the failing run's log before changing anything. Noted as a known issue in `SECURITY.md` §2.
- **Unverified:** whether the server's `_validate_user_message()` guard survived the move (`SECURITY.md` §5).
- `generate_cover.py` sits in the root; it may belong to the server's blog generator. Left untouched.
- **Mobile app not run after the dependency changes** — start it once and click through the tabs (React Navigation update) before merging.
- `expo-doctor` reports 3 pre-existing issues: missing `expo-font` peer dependency, duplicate `expo-font`, `expo` / `expo-updates` a few patches behind SDK 54.
- `.grype.yaml` ignores for `tar` and `image-size` — re-check on the next Expo SDK upgrade. The same IDs are in `allow-ghsas` of `dependency-review.yml`; keep both in sync.
- Dependabot version-update PRs paused (`open-pull-requests-limit: 0`). Security-update PRs are a GitHub repo setting — check it if they should stop too.
