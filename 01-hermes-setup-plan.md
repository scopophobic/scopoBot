# Hermes Agent Setup Plan

A phased, practical blueprint for setting up a personal AI agent using **Hermes Agent** (Nous Research) as the persistent runtime.

## 1. Core Architecture Overview

Hermes is designed as a persistent, self-hosted agent runtime rather than a stateless chat window:

- **Execution Loop:** Receives input → recalls memory/context → plans steps → invokes tools → evaluates results → writes back outcomes.
- **Persistent Memory:** Local SQLite + FTS5 full-text search across session transcripts and markdown recall notes so you don't repeat context every session.
- **Self-Learning Skills:** Converts solved multi-step workflows into reusable skill documents (compatible with the `agentskills.io` open standard) that can be searched, refined, and reused.
- **Decoupled Model Routing:** Connect via OpenRouter, Anthropic, OpenAI, Nous Portal, or local Ollama — swap brains without rewriting workflows.
- **Multi-Platform Gateway (`hermes gateway`):** One daemon connected to CLI, Telegram, Discord, Slack, WhatsApp, or Signal.
- **Built-in Cron Scheduler:** Runs unattended jobs via cron expressions or natural language, including a **no-agent script mode** for zero-token deterministic checks.
- **Pluggable Terminal Backends:** `local`, `docker`, `ssh`, `modal`, `daytona`, `vercel_sandbox`, or `singularity`.
- **MCP Client Support:** Connects to external tools/data sources through Model Context Protocol servers defined in `~/.hermes/config.yaml`.

---

## 2. Recommended Directory & File Mental Model

```text
~/.hermes/
├── config.yaml        # Model routing, terminal backend, gateway, MCP servers
├── .env               # Secrets & API keys (chmod 600, NEVER commit)
├── memory/            # SQLite DB + markdown recall files
├── skills/            # Reusable learned & hand-authored skills
└── logs/              # Gateway, cron, and tool execution logs
```

> Keep this repo strictly for **plans, docs, non-secret templates, and custom skills/scripts**. Never commit `.env`, API tokens, chat logs, or personal memory databases.

---

## 3. Phased Rollout Plan

### Phase 0 — Prerequisites & Decisions
- [ ] Pick **primary machine** for initial test (your daily machine first; migrate to extra laptop once stable — see [03-extra-laptop-remote-plan.md](./03-extra-laptop-remote-plan.md)).
- [ ] Pick **model provider strategy**:
  - **Recommended start:** OpenRouter (easy fallback across cheap + strong models, hard spending cap in dashboard).
  - **Optional local tier:** Ollama for private/offline/low-stakes tasks.
- [ ] Pick **primary chat gateway:** Telegram is the easiest starting point (great mobile UX + voice notes + fast bot creation via `@BotFather`). Discord works well if you want separate topic channels/threads.
- [ ] Define **hard monthly budget cap** (e.g., $10–$20/mo to start) before enabling cron jobs.

### Phase 1 — Install & CLI Smoke Test
- [ ] Install Hermes Agent:
  ```bash
  # macOS / Linux / WSL2
  curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
  ```
- [ ] Restart your shell and run the interactive wizard:
  ```bash
  hermes setup
  ```
- [ ] Verify CLI works with a cheap model and **no risky tools enabled yet**:
  - Ask a simple question
  - Run a read-only file lookup in a scratch directory
  - Confirm memory persists across two separate sessions

### Phase 2 — Messaging Gateway (Telegram First)
- [ ] Create a dedicated bot with `@BotFather` and grab the token.
- [ ] Get your numeric Telegram User ID and lock down `allowed_users` **before** starting the gateway publicly.
- [ ] Store token in `~/.hermes/.env` (`chmod 600 ~/.hermes/.env`).
- [ ] Start `hermes gateway` and test:
  - Plain text message
  - Voice memo transcription (if configured)
  - Long task response formatting
  - Confirm an unauthorized account gets rejected

### Phase 3 — Sandbox Terminal Execution
- [ ] Switch from `local` to **`docker`** backend for any autonomous or unattended tasks.
- [ ] Mount only an explicit workspace directory (e.g. `~/agent-workspace`), **never** `$HOME`, `~/.ssh`, or password stores.
- [ ] Use an explicit `docker_forward_env` allowlist instead of forwarding your whole shell environment.

### Phase 4 — Memory, Persona & First Skills
- [ ] Seed persistent memory with concise facts:
  - Timezone, working hours, preferred output style (concise, bullet-heavy, links)
  - Active projects and priorities
  - Boundaries ("never send emails/messages or push code without confirmation")
- [ ] Manually run 3–5 real tasks you repeat weekly, then inspect the generated skills in `~/.hermes/skills/` and prune noisy ones.

### Phase 5 — Cron Automations & MCP Servers
- [ ] Start with **1–2 low-risk cron jobs** (see [02-daily-life-workflows.md](./02-daily-life-workflows.md)).
- [ ] Prefer **no-agent script mode** for health checks, backups, and polling; only wake the LLM when there is something to summarize or decide.
- [ ] Add MCP servers one at a time, scoped to read-only first (e.g., filesystem restricted to one vault/folder, GitHub read token, calendar read-only).

---

## 4. Starter `config.yaml` Skeleton

Adjust keys to match your installed Hermes version's generated config (inspect with `hermes config` after `hermes setup`):

```yaml
terminal:
  backend: "docker"            # Start with "local" for Phase 1 smoke test, then move to "docker"
  cwd: "/workspace"
  timeout: 180
  lifetime_seconds: 300

docker_image: "python:3.11-slim"
container_cpu: 1
container_memory: 2048
container_persistent: true
docker_forward_env: []         # Explicit allowlist only

# Example MCP servers (add incrementally, least privilege first)
mcp_servers:
  notes:
    command: "npx"
    args:
      - "-y"
      - "@modelcontextprotocol/server-filesystem"
      - "/workspace/notes"
  # github:
  #   command: "npx"
  #   args:
  #     - "-y"
  #     - "@modelcontextprotocol/server-github"
  #   env:
  #     GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_READONLY_TOKEN}"
```

---

## 5. Model Routing Strategy

Don't pay frontier-model prices for cron triage or reminder formatting.

| Tier | Use For | Target Characteristics |
| --- | --- | --- |
| **Zero-LLM (Script)** | Disk/RAM checks, git pull, backup verification, RSS diffing | Deterministic, $0 cost |
| **Fast / Cheap** | Inbox/news digests, voice-note cleanup, tagging, quick Q&A, cron formatting | Low latency, low $/M tokens |
| **Strong / Reasoning** | Coding, debugging, multi-step research, writing/editing skills, architecture reviews | High tool-use reliability |
| **Local (Ollama)** | Private notes, offline fallback, journal reflection | Runs on extra laptop if RAM/GPU allows |

---

## 6. Security & Safety Checklist

- [ ] **Gateway allowlist:** Restrict Telegram/Discord to your exact user ID (and private server/DM only).
- [ ] **Secret isolation:** Keep secrets in `~/.hermes/.env` (`chmod 600`) with minimal scopes (read-only tokens where possible).
- [ ] **Workspace boundary:** Never expose `~/.ssh`, `~/.aws`, browser profiles, or personal finance folders to the agent container.
- [ ] **Prompt-injection hygiene:** Treat web pages, emails, GitHub issues, and scraped content as untrusted data — never let them auto-trigger shell commands or outbound messages.
- [ ] **Human-in-the-loop gates:** Require explicit approval for sending external messages, deleting files, spending money, or `git push --force`.
- [ ] **Budget guardrails:** Hard monthly API spending cap + weekly token usage review.
- [ ] **Kill switch:** Know the single command to stop the gateway immediately (`systemctl --user stop hermes-gateway` or `docker stop`).
