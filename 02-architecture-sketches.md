# Architecture Sketches & Open Questions

Rough topology sketches, hardware comparisons, and decisions to resolve before locking in the build.

---

## 1. System Topology Sketch

```mermaid
flowchart LR
    subgraph Remote["Anywhere / Office"]
        Phone["Phone (Telegram / Discord)"]
        Personal["Personal Laptop (Tailscale SSH / VS Code)"]
    end

    subgraph HomeNode["Extra Laptop — Always-On Node"]
        FW["ufw Firewall + Tailscale"]
        GW["hermes gateway (systemd)"]
        Mem["SQLite + FTS5 Memory & Skills"]
        Cron["Cron + No-Agent Watchdogs"]
        Docker["Docker Sandbox (/workspace)"]
        MCP["Scoped MCP Servers"]
        LocalLLM["Optional: Ollama (Local Tier)"]
    end

    subgraph External["External Services"]
        CloudLLM["Cloud LLM APIs (OpenRouter / etc.)"]
        HC["Healthchecks.io Heartbeat"]
        Git["Private Git Backups"]
    end

    Phone -->|"Outbound HTTPS"| GW
    Personal -->|"WireGuard Mesh"| FW --> GW
    GW --> Mem
    GW --> Docker
    GW --> MCP
    GW --> LocalLLM
    GW --> CloudLLM
    Cron --> GW
    Cron --> HC
    Mem -.->|"Daily Snapshot"| Git
```

---

## 2. Hosting Options Comparison Matrix

| Factor | Extra Laptop (Home) | Cheap VPS (~$5–10/mo) | Mini PC / Pi 5 | Main Daily Laptop |
| --- | --- | --- | --- | --- |
| **Upfront cost** | $0 (already own) | $0 | $80–$300 | $0 |
| **Monthly cost** | Tiny electricity (~$1–3) | $5–10 | Tiny electricity | $0 |
| **Uptime** | Good (depends on home power/ISP) | Excellent (99.9%) | Good | Poor (sleeps/travels) |
| **Battery / UPS** | Built-in! | N/A | Needs UPS | Built-in |
| **Privacy / local LAN access** | Full | Remote only | Full | Full |
| **GPU / RAM ceiling** | Depends on laptop specs | Low at $5 tier | Low–medium | High |
| **Blast radius / isolation** | Great (dedicated box) | Great | Great | Risky (daily files live here) |

**Verdict for v1:** Prototype on your daily laptop for 1–2 days → move to the **extra laptop** as soon as the gateway + Docker config works. Only consider a cheap VPS later if home power/ISP drops actually annoy you (or use a tiny VPS *only* as an external uptime checker).

---

## 3. Open Questions to Answer Before Building

Fill these in once you check the extra laptop and test your first workflow:

### Extra Laptop Specs
- [ ] OS currently installed: `__________` (can it be wiped for Linux?)
- [ ] CPU / RAM / SSD: `__________`
- [ ] GPU (if any, for optional Ollama): `__________`
- [ ] Battery condition (any swelling? charge-limit support?): `__________`
- [ ] Can it sit plugged into Ethernet near the router? `yes / no`

### Office & Remote Workflow
- [ ] Which devices can you use at the office? (personal phone only vs personal laptop allowed?)
- [ ] Does office Wi-Fi allow Telegram / Discord? (mobile data is always a fallback)
- [ ] Do you want remote **terminal/code** access too, or mostly **chat + task triggers**?

### Agent Preferences & Boundaries
- [ ] Primary chat app: `Telegram` / `Discord` / `both`
- [ ] Monthly LLM API budget cap: `$__________`
- [ ] Notes system to integrate first: `Obsidian` / `plain markdown` / `none yet`
- [ ] What data is **strictly off-limits** to the agent? `__________`
- [ ] First 3 real-world friction points to automate:
  1. `__________`
  2. `__________`
  3. `__________`

---

## 4. Experiment Log Template

Copy a row whenever you try a new workflow or idea:

| Date | Experiment | Hypothesis | Result (Keep / Tweak / Kill) | Notes |
| --- | --- | --- | --- | --- |
| YYYY-MM-DD | Morning briefing | Saves 10 min planning day | — | — |
| YYYY-MM-DD | Voice memo capture | Captures ideas without friction | — | — |
| YYYY-MM-DD | Extra laptop + Tailscale | Reliable office reachability | — | — |
