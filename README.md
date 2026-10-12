# OpenCode Bug Bounty Agents

Backup of a multi-agent **authorized bug bounty orchestration system** built for
[OpenCode](https://opencode.ai/docs). Three cooperating roles — **Team Lead**,
**Junior** (executor), **SME** (planner / verifier) — run a strict, evidence-driven
workflow: recon → test planning → execution → independent verification → validated
reporting with human approval.

> Authorized testing only. Every agent contract requires explicit scope and program
> rules, treats target-controlled content as untrusted data, and never equates a
> signal with a vulnerability.

---

## Architecture

```text
Operator (Telegram: bot-general / bot-approve / bot-report / bot-ask-input)
   ▲
   │  ONLY Team Lead talks to the operator
Team Lead (primary agent — owns queue, time budget, briefs, dispatch, severity)
   ├── Junior (subagent — deep recon + executes ONE test case at a time)
   └── SME   (subagent — test planning, first-pass validation, doubt resolution)
```

Supporting / legacy phases (still kept for reference):

```text
Orchestrator → Asset Discovery → Target Selector → Deep Recon
→ Detection → Exploitation → Bypass → Report Validator → Report Writer → Coverage Auditor
```

### Engagement state machine

```text
ENGAGEMENT → RECON I → TOP-4 QUEUE → SINGLE-TARGET RECON → SME PLAN
→ JUNIOR EXECUTE → SME VERIFY → FINDING → REPORT VALIDATOR
→ HUMAN APPROVAL → REPORT → COVERAGE AUDIT
```

Only **one active target** at a time. Blocked targets go to `resting`, next `pending`
target is promoted. Injection-class tests run **last per target** (highest WAF-block risk).

---

## Agent inventory (28 files)

### Core team (active workflow)

| File | Role | Model |
|---|---|---|
| `team-lead.md` | Primary agent. Owns engagement end-to-end, dispatches Junior/SME, reproduces findings, calculates CVSS, requests approval. | `opencode/deepseek-v4-flash-free` |
| `junior.md` | Testing workhorse. Deep recon + executes test cases, logs evidence bundles (request/response + negative control). | `opencode/deepseek-v4-flash-free` |
| `sme.md` | Subject-matter expert. Drafts rationale-backed test cases, first-pass finding validation, answers escalated doubts. | `antigravity/claude-sonnet-4-6` |
| `sme-fallback.md` | Auto-generated fallback for `sme.md` (do not hand-edit; regenerate via `scripts/generate_fallback_agent.py`). | `codex/gpt-5.6` |
| `bugbounty.md` | Long-running headless research/orchestration prompt (recon → validation → evidence → reporting). | model-agnostic |

### Planning & execution workers

| File | Purpose |
|---|---|
| `bb-orchestrator.md` | Team Lead orchestrator variant (full authorized workflow state machine). |
| `sme-planner.md` | Builds application model + prioritized TODOs (ID, objective, rationale, priority, stop condition). |
| `sme-verifier.md` | Independently verifies Junior output (action occurred, evidence matches, control supports claim). |
| `junior-executor.md` | Moderate-cost execution worker (PLAN → ACTION → OBSERVE → RECORD → VERIFY). |
| `recon-strategist.md` | Recon I + focused Recon III planning, top-4 recommendation. |
| `recon-executor.md` | Executes approved recon only, records assets/tech/controls/blocks. |
| `application-researcher.md` | Builds selected-target application model (workflows, roles, auth, endpoints, state transitions). |
| `target-selector.md` | Ranks assets, returns ACTIVE + QUEUED 2–4 + HOLD. |
| `coverage-auditor.md` | Audits planned/executed/verified/blocked/skipped + remaining gaps. |

### Phase agents (5-phase lifecycle)

| File | Phase | Purpose |
|---|---|---|
| `orchestrator.md` | 1–5 | Master orchestrator, delegates via `task` tool, Supabase-backed state, Telegram updates. |
| `asset-discovery.md` | 1 | Broad, shallow catalog of every in-scope asset. |
| `deep-recon.md` | 3 | Deep enumeration of ONE selected asset (endpoints, params, auth flows). |
| `detection.md` | 4 | High-volume fingerprinting from response deltas. |
| `exploitation.md` | 4 | Confirms flagged candidates with existing tooling, escalates to bypass on WAF block. |
| `bypass.md` | 4 | WAF/filter bypass only (max 5 mutations, then rotate target). |
| `report-validator.md` | 5 | 4-stage gate: technical validation → reportability → severity → coverage audit. |
| `report-writer.md` | 5 | Drafts final HackerOne/Bugcrowd/Intigriti submission. |

### Model-specific variants

| File | Purpose |
|---|---|
| `sme-claude.md` / `sme-gpt.md` | Claude primary / GPT-5.6 fallback SME. |
| `teamlead-gemini.md` / `teamlead-gpt.md` | Gemini primary / GPT-5.6 fallback Team Lead workers. |
| `report-gemini.md` / `report-gpt.md` | Gemini fallback / GPT-5.6 primary report validators. |

---

## Requirements

- **OpenCode** (agents run as OpenCode primary/subagent definitions — no build step).
- **MCP servers** referenced in frontmatter: `memory`, `secretctl`, `mitmproxy`,
  `playwright`, `chrome-devtools`, `poc-capture-mcp`, `bot-general`, `bot-approve`,
  `bot-report`, `bot-ask-input`, `gh-runner`, `bugbounty-report-mcp`, `man-mcp-server`.
- **Python 3.10+** only if you use the referenced helper scripts
  (`scripts/scope_check.py`, `scripts/generate_fallback_agent.py` — not included in this backup).
- No `npm install` / `pip install` required for the agents themselves — this repo
  intentionally contains **only prompt definitions** (Markdown), no dependencies.

## Installation

```bash
# 1. Clone
git clone https://github.com/<OWNER>/opencode-bugbounty-agents.git
cd opencode-bugbounty-agents

# 2. Environment (placeholders only — never commit real secrets)
cp .env.example .env
# then edit .env with your model names, Telegram bot tokens, chat ID, sessions

# 3. Register agents in OpenCode
# Option A — global agents (recommended for reuse):
#   cp team-lead.md junior.md sme.md sme-fallback.md ~/.config/opencode/agents/
# Option B — per-project agents:
#   mkdir -p .opencode/agents && cp *.md .opencode/agents/
# Restart OpenCode / run /agents refresh so frontmatter (name, mode, model,
# tools, mcp, permission) is picked up.

# 4. Provide secrets at runtime via vault (never plaintext in prompts):
#   secretctl secret_set H1_SESSION_USER_A '<session>'
# Junior/SME pull sessions with: secret_get_field H1_SESSION_USER_A
```

### MCP setup (summary)

| MCP | Purpose | Notes |
|---|---|---|
| `memory` | Persistent `queue:*`, `testcases:*`, `findings:*` state | Backed locally or by Supabase (`SUPABASE_URL` / `SUPABASE_ANON_KEY`). |
| `secretctl` | Session/token vault | Only channel for credentials. |
| `mitmproxy` | Capture / fuzz / replay flows | Junior's primary evidence source. |
| `playwright` / `chrome-devtools` | SPA flows, DOM/XSS confirmation | Use `evaluate_script` to prove execution, not just reflection. |
| `poc-capture-mcp` | Terminal/browser PoC recordings | Strengthens triager acceptance. |
| `bot-general` / `bot-approve` / `bot-report` / `bot-ask-input` | Telegram ops | `bot-approve` is the ONLY submission gate — no auto-submit. |
| `bugbounty-report-mcp` | CVSS + HackerOne/Bugcrowd/Intigriti rendering | Validates findings before drafting. |
| `gh-runner` | Heavy async scans in GitHub Actions | Keeps rate limits off the local host. |

## Usage

1. Start an engagement via **Team Lead** with program ID + scope document.
2. Team Lead writes `context/<target>_brief.md` once per target (scope, rate limits,
   destructive-action policy) — every Junior/SME dispatch re-reads it.
3. Junior runs deep recon → SME drafts prioritized, rationale-backed test cases →
   Junior executes one `tc_id` at a time → SME validates → Team Lead reproduces,
   scores CVSS, and requests **`bot-approve`** before anything is submitted.
4. Report Validator runs the 4-stage gate; Coverage Auditor reports remaining gaps.

Key operator rules enforced by the prompts:

- Re-read the brief every dispatch (sessions are stateless per dispatch).
- Log every request; one shallow probe ≠ `done`.
- Every finding needs request/response **plus a benign negative control**.
- Injection tests last; max 5 bypass mutations before rotating the target.
- Never contact the operator from Junior/SME — only Team Lead does.

---

## Security & sanitization notes

- Secret scan run before upload — **no hardcoded tokens, API keys, or sessions found**.
- `.env*` files are **not committed**; only `.env.example` with `YOUR_*_HERE` placeholders is tracked.
- Runtime artifacts are excluded via `.gitignore` and were **deleted before push**:
  `mitm_mcp_traffic.db`, `*.db*`, `*.sqlite*`, `*.dump`, `*.log`, `outputs/`, `evidence/`, `context/*_brief.md`.
- Heavy directories are excluded and **reinstalled, not committed**:
  `node_modules/`, `__pycache__/`, `.venv/`, `venv/` — see Installation above.
- If you ever leak a secret: rotate it immediately, purge history
  (`git filter-repo` / BFG), and force-push — do not just delete the file in a new commit.

## GitHub practices followed

- Clean history: single-purpose initial commit, no secrets, no binaries, no DB dumps.
- `.gitignore` covers env, DBs, logs, OS/editor files, Node/Python caches, OpenCode local state.
- `.env.example` documents every `$VAR` referenced in frontmatter (`TEAM_LEAD_*`,
  `SME_*`, `JUNIOR_*`, `REPORT_VALIDATOR_*`, `H1_SESSION_*`, Telegram, Supabase).
- Token used for upload was **never committed**; remote URL stripped of credentials after push.
- Private-by-default recommended; make public only after a second secret review.

---

## License

Internal backup — no license file included. Add one (e.g. MIT) before sharing publicly.
