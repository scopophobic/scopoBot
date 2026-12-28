# Daily-Life Workflows & Use Cases

How to turn Hermes from a cool weekend experiment into something you actually rely on every week.

The rule of thumb: **automate friction you already feel every day** — don't invent fake tasks for the agent to do.

---

## 1. Morning & Evening Rhythm

### Morning Briefing (Push to Telegram/Discord)
Triggered right before you start work (e.g., 08:30 local time):
- Weather + commute/schedule snapshot
- Top 3 open tasks pulled from your notes/todo file
- Unread high-priority notifications / GitHub mentions / PR reviews waiting on you
- Optional: 3-bullet curated digest from feeds you care about (no clickbait)

### Evening Shutdown / Wrap-Up (Optional)
Triggered near end of day (e.g., 21:00):
- Quick prompt: *"What did you finish today, and what should move to tomorrow?"*
- Logs your reply into a daily markdown note (`YYYY-MM-DD.md`)
- Flags unfinished tasks carried over more than 3 days (forces a keep / drop / delegate decision)

---

## 2. Capture-on-the-Go (Pocket Inbox)

This is usually the **highest-ROI daily habit**:

- **Voice memos while walking/commuting** → Hermes transcribes, extracts concrete tasks vs fleeting ideas, cleans up grammar, and appends to `inbox.md`.
- **Link dumping** → Forward an article, GitHub repo, or YouTube URL to your Telegram bot → it fetches/summarizes, tags it, and files it into your reading list with a 1-line "why you saved this".
- **Quick receipts / numbers / reminders** → *"Remind me Friday 10am to check electricity bill"* or *"Log gym session: push day, 45m"*.

---

## 3. Developer & Side-Project Ops

- **Repo digest:** Daily summary of new issues, PR comments, failed CI runs, or stale branches across your active repos (read-only token first).
- **Error & log triage:** Forward a stack trace or paste a weird error from your phone/office → Hermes checks docs/context and gives a concise root-cause hypothesis + next command to check.
- **Documentation & boilerplate:** Draft commit notes, PR descriptions, test checklists, or scratch migration plans from a short bullet list.
- **Dependency / release watcher:** Weekly check for important releases in your core stack (Rust/TS/Python/etc.) filtered to breaking changes only.
- **Sandboxed background tasks:** Kick off a research memo, benchmark script, or repo audit on your extra laptop from Telegram while you're in a meeting, then read the summary on the way home.

---

## 4. Learning & Research Companion

- **Deep-dive briefs:** Ask *"Compare X vs Y for my setup — pros, cons, gotchas, and a recommendation in under 300 words"*.
- **Paper / long-form distillation:** Convert long docs or articles into key takeaways, open questions, and 3 concrete experiments.
- **Weekly skill/topic quiz:** Spaced-repetition check-in on whatever you're actively learning (systems design, a language, math, etc.).
- **Decision journal:** Save major technical/personal decisions with assumptions; schedule a 30-day or 90-day reminder to check whether your assumptions held up.

---

## 5. Personal Admin & Life Ops

- **Recurring bills & renewals tracker:** Alert 7 days and 1 day before subscriptions, domains, insurance, or rent due dates.
- **Travel & errand checklists:** Reusable skills for trip packing, pre-flight docs, or weekend errands.
- **Meal / grocery helper:** Maintain a short list of meals you actually cook → *"Give me 4 weeknight dinners and a grouped grocery list"*.
- **Price / availability alerts:** Deterministic script checks a page/API periodically; only messages you when a condition actually flips.
- **Home / device health:** Alerts if your extra laptop's disk fills up, RAM stays maxed, CPU runs hot, or backups fail.

---

## 6. Suggested Starter Cron Schedule

Start with **only the first 3**. Add more only after a full week of actually reading them.

| Job | Schedule | Mode | Delivery | Cost Tier |
| --- | --- | --- | --- | --- |
| System / disk / backup watchdog | Every 6 hours | No-agent script | Telegram (on failure only) | $0 |
| Morning briefing | Weekdays 08:30 | LLM (fast model) | Telegram | Very low |
| Weekly review & stale-todo nudge | Sunday 19:00 | LLM (fast model) | Telegram + markdown log | Very low |
| Active repo CI/PR digest | Weekdays 09:00 & 18:00 | Script → LLM if changes | Discord `#dev` or Telegram | Low |
| Subscription/renewal checker | Daily 09:00 | No-agent script | Telegram (if <= 7 days) | $0 |
| Research/feed digest | Wed & Sun 10:00 | LLM (fast model) | Telegram | Low |

---

## 7. Anti-Patterns (What NOT to Do in Week 1)

- **Don't build 15 cron jobs on day one.** Alert fatigue kills personal agents faster than bugs.
- **Don't let it auto-reply to real people** (email, WhatsApp, Slack) until you fully trust prompt-injection defenses and review drafts for weeks.
- **Don't give it root/full `$HOME` access** just to save 10 minutes setting up Docker.
- **Don't chase "autonomous life OS" complexity.** A boring, reliable Telegram bot that nails 3 workflows beats a fragile 10-agent swarm you dread maintaining.
- **Don't skip silent-on-empty checks.** If there's nothing actionable to report, it shouldn't ping you.

---

## 8. Weekly Compounding Loop (15 Minutes)

Every Sunday evening:
1. Check which notifications you actually **read and acted on** — delete or mute the rest.
2. Inspect `~/.hermes/skills/` — refine any clumsy auto-generated skill or turn a repeated prompt into a crisp skill.
3. Check API spend vs value delivered.
4. Pick **one** new annoyance from the past week to automate next.
