# Interesting Ideas & Experiments

Creative, high-leverage, and fun directions to explore once the baseline Hermes setup is running smoothly.

---

## 1. "Scout + Builder" Split-Brain Pattern

Instead of one heavy agent doing everything:
- **Scout (cheap, fast, always-on):** Lives in Telegram/Discord. Triages messages, summarizes links, classifies tasks, answers quick questions, watches cron events.
- **Builder (strong model, sandboxed):** Spun up only when a task actually needs deep reasoning, code edits, debugging, or multi-step research. Reports back with a concise diff/summary.

Why it's great: drastically lower token burn, faster replies for small stuff, cleaner separation of permissions.

---

## 2. Voice-First Pocket Capture

Turn your phone's mic into the fastest interface you own:
- Record a messy 30-second voice memo while walking.
- Hermes transcribes it (Whisper / provider audio API), splits it into:
  - Concrete **todos** (with inferred due date)
  - Raw **ideas** (tagged and filed)
  - **Questions** to research later
- Replies with a 3-line confirmation so you know nothing got lost.

---

## 3. Living Second Brain (Markdown Vault + Git)

If you use Obsidian or plain markdown notes:
- Sync your vault (Syncthing or private Git repo) to the extra laptop — **excluding sensitive folders**.
- Let Hermes run a weekly **"connection & resurfacing" pass**:
  - Surface 2 old unfinished ideas related to what you worked on this week.
  - Merge duplicate bookmarks/notes.
  - Generate a tight monthly recap of what you actually built, learned, and changed your mind about.

---

## 4. Event-Driven Triggers (Beyond Cron)

Polling every hour is boring when real events can wake the agent:
- **GitHub webhooks / Actions failures** → instant concise root-cause brief in Discord `#ci-alerts`.
- **RSS / changelog / release feeds** → only ping when a tracked keyword or breaking change appears.
- **Email label trigger** (e.g., label `agent-triage`) → read-only summary + draft reply saved (never auto-sent).
- **Home LAN / uptime events** → smart outage alerts with the last 20 lines of relevant logs attached.

---

## 5. Build Your Own Tiny MCP Tools

Because Hermes speaks MCP, every annoying personal workflow can become a tiny, focused MCP server:
- **Local project status tool:** Lists dirty git repos, unpushed commits, and active branches across your workshop directory.
- **Structured error/log condenser:** Parses noisy build/test output into compact JSON so the agent wastes zero tokens reading stack spam.
- **Bookmarks & reading queue tool:** Add/search/tag/mark-read directly from a single local SQLite file.
- **Expense / subscription ledger:** Append-only CSV/SQLite query tool for quick *"how much am I paying in SaaS this month?"* checks.

---

## 6. Local + Cloud Hybrid Routing (Privacy Tiers)

Give tasks an explicit privacy lane:
- **Tier A — Local only (Ollama on extra laptop):** Personal journals, private brainstorms, sensitive snippets, quick offline drafts.
- **Tier B — Cloud fast model:** Public news digests, boilerplate, scheduling, formatting.
- **Tier C — Cloud frontier model:** Hard debugging, architecture trade-offs, complex code generation.

Even a small quantized local model (e.g., 3B–8B depending on RAM) is surprisingly handy for classification, tagging, and summarizing private notes.

---

## 7. Sandboxed Browser Operator

Run Playwright/Chromium inside Docker on the extra laptop for chores that have no API:
- Check status pages or release dashboards and take a screenshot if changed.
- Extract structured pricing/availability tables for a comparison you're doing.
- Generate clean PDF snapshots of docs/pages for offline reading.

Rule: **read-only browser tasks first**, never store primary banking/email cookies in the agent container.

---

## 8. The Autonomy Ladder (Graduate Slowly)

Only move a workflow up a level once the previous level has been boring and trustworthy for 2+ weeks:

| Level | What the Agent Can Do | Examples |
| --- | --- | --- |
| **L0 — Read & Summarize** | Inspect approved data, report back | Morning brief, CI digest, log triage |
| **L1 — Draft & Propose** | Write drafts, PR descriptions, plans, files in `inbox/` | Email drafts, meeting notes, skill drafts |
| **L2 — Sandboxed Execute** | Run scripts, tests, builds, scrapers inside Docker | Benchmarks, code audits, PDF conversion |
| **L3 — Gated External Action** | Wait for explicit `/approve` button/reply before acting | Opening a PR, creating calendar events, running deploy checks |

---

## 9. Chaos Guardrails & Fun Quality-of-Life Features

- **Telegram `/status` & `/stop`:** One command to see running jobs/tokens today; one command to freeze everything.
- **Dry-run mode:** Test any new cron job for 3 days printing *"Would have sent: ..."* before letting it act.
- **Weekly "What Did I Ship?" retro:** Pulls your git commits across repos + daily logs every Friday evening and sends a short win list (huge morale booster).
- **Anti-procrastination sparring partner:** When you paste a big intimidating task, it breaks it into one absurdly small 10-minute first step.
- **Project graveyard check:** Once a month, gently reminds you of half-finished side projects and asks: *revive, archive, or ship a tiny v0.1?*
- **Learning companion:** Turns your saved technical articles into 3 quick quiz questions over coffee instead of letting them rot in bookmarks.
