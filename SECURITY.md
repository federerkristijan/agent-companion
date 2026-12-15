# Security

> The agents now run on a separate server repo (Hetzner). This file covers **this repo only**: the mobile app, the Supabase Edge Functions and the GitHub workflows.

## 1. SBOM Pipeline (`.github/workflows/sbom.yml`)

Runs on every pull request to `main`. Covers the mobile app (npm).

| Step | Tool | What it does |
|---|---|---|
| Generate SBOM | [syft](https://github.com/anchore/syft) via `anchore/sbom-action` | Produces a CycloneDX JSON bill of materials for `mobile/` |
| Vulnerability scan | [grype](https://github.com/anchore/grype) | Scans the SBOM, fails on HIGH+ |
| npm audit | npm built-in | Audits production deps only (`--omit=dev --audit-level=high`); non-blocking (`continue-on-error`) |
| Secret scan | [trufflehog](https://github.com/trufflesecurity/trufflehog) | Detects verified secrets committed to the repo |
| Upload artifacts | `actions/upload-artifact` | Saves `sbom-npm.cdx.json` |

**Key decisions:**
- Grype installed directly via install script — gives human-readable table output in CI logs.
- `npm audit --omit=dev` — dev tooling vulnerabilities are not runtime risk.
- The SBOM is uploaded as an artifact even on failure (`if: always()`).

---

## 2. CodeQL (`.github/workflows/codeql.yml`)

- Runs on PRs to `main` and weekly (Monday 09:00 UTC).
- Languages: `javascript-typescript` (mobile, Edge Functions).
- Catches injection, insecure patterns, and common OWASP issues via static analysis.
- **Known issue:** the workflow still lists `python`, but the Python agents have moved to the server repo. Tracked in `docs/TODO.md` ("test CodeQL, why it is failing").

---

## 3. Dependency Review (`.github/workflows/dependency-review.yml`)

- Runs only on pull requests.
- Blocks merge if any new dependency introduces a HIGH or CRITICAL CVE.
- Accepted build-time advisories (`tar` via Expo CLI, `image-size` via Metro) are listed in `allow-ghsas`, mirroring `.grype.yaml`. Keep both lists in sync.

---

## 4. Dependabot (`.github/dependabot.yml`)

Configured for two ecosystems, `npm` (`/mobile`) and `github-actions` (`/`), with weekly grouped updates.

**Paused:** `open-pull-requests-limit: 0` stops Dependabot from opening version-update PRs. Raise the limit to re-enable. Dependabot *security* update PRs are controlled separately in the GitHub repo settings.

---

## 5. Prompt Injection Guard (`supabase/functions/chat-router/index.ts`)

Every user chat message passes through `chat-router` before it reaches an LLM. It rejects:

- Messages longer than 4 000 characters
- Common injection phrases (`ignore previous instructions`, `forget your`, `you are now`, `new instructions:`, `system prompt`, `disregard …`), matched by `INJECTION_RE`

Rejected messages never reach the LLM or the `agent_jobs` queue.

The server worker had its own guard (`_validate_user_message()`) before the migration. Whether it still exists on the server has not been verified.

---

## 6. Workflow Hardening

Every workflow follows these rules:

**SHA-pinned actions** — tags are mutable and can be hijacked. All `uses:` references are pinned to a full 40-character commit SHA with the tag noted in a comment:
```yaml
uses: actions/checkout@34e114876b0b11c390a56381ad16ebd13914f8d5 # v4
```

**Least-privilege permissions** — `permissions: read-all` at the top level; each job declares only what it needs:
```yaml
permissions: read-all

jobs:
  my-job:
    permissions:
      contents: read
      security-events: write
```

---

## 7. GitHub Settings (manual, per repo)

- **Secret scanning** — Settings → Security → Secret scanning → Enable
- **Push protection** — Settings → Security → Secret scanning → Push protection → Enable
- **Branch protection on `main`** — require SBOM and dependency-review checks to pass before merge

---

## Checklist for onboarding a new contributor

- [ ] Copy `.github/workflows/sbom.yml`, `codeql.yml`, `dependency-review.yml`
- [ ] Copy `.github/dependabot.yml`
- [ ] Enable secret scanning + push protection in GitHub repo settings
- [ ] Set branch protection requiring SBOM and dependency-review checks
- [ ] Ensure every user input that reaches an LLM passes an injection guard (see §5)
