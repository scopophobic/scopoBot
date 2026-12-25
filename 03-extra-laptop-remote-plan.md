# Extra Laptop → Always-On Remote Agent Node

A practical plan to repurpose an extra laptop into a 24/7 home agent server that you can safely reach from the office (or anywhere on your phone).

## Why an Extra Laptop Is Actually Great

- Built-in **UPS** (the battery keeps it alive through brief power blips).
- Quiet, low power draw (~10–35W idle compared to a desktop tower).
- Already paid for — $0 monthly VPS bill while you experiment.
- Local storage and full control over private files, notes, and LAN devices.

---

## 1. Hardware Prep & OS Choice

### First, audit the laptop
Check and record these specs before installing:
- CPU model & core count
- RAM (8 GB works fine for API-backed Hermes + Docker; 16 GB+ enables comfortable multi-container or small local LLMs)
- Storage (SSD strongly recommended; check remaining health)
- Battery health (is it already swollen? If yes, remove it or replace before running 24/7!)
- Ethernet port (or USB-to-Ethernet adapter — much more reliable than Wi-Fi for servers)

### OS Options

| Option | Best When | Pros | Cons |
| --- | --- | --- | --- |
| **Ubuntu Server 24.04 LTS / Debian** (Recommended) | Dedicated agent box | Lean, rock-solid `systemd`, great Docker support, minimal idle RAM | No desktop GUI (use SSH) |
| **Ubuntu Desktop / Linux Mint** | You still want occasional local screen use | Easy setup, GUI browser if needed | Uses more RAM/power idle |
| **Windows + WSL2** | You can't wipe the laptop yet | Zero data wipe | Windows Update reboots, trickier lid/sleep & Docker persistence |
| **macOS** (if it's an extra MacBook) | Extra Apple Silicon/Intel Mac | Clean `launchd`, great perf/watt | Trickier clamshell sleep settings (`pmset`), battery limiting tools needed |

---

## 2. Physical & Power Setup (Critical for 24/7)

- **Battery protection (prevent swelling!):** Cap charge at **60–80%** using BIOS/UEFI battery threshold, `tlp` (ThinkPad/some Linux laptops), manufacturer utility, or AlDente (macOS).
- **Disable sleep on lid close:**
  - On Linux (`systemd`), edit `/etc/systemd/logind.conf`:
    ```ini
    HandleLidSwitch=ignore
    HandleLidSwitchExternalPower=ignore
    HandleLidSwitchDocked=ignore
    ```
    Then `sudo systemctl restart systemd-logind`.
  - Keep the lid **slightly cracked open** or on a cheap stand if the laptop vents heat through the keyboard.
- **Thermals & dust:** Clean vents once; place on a hard flat surface (never carpet/bed/closed drawer).
- **Networking:** Plug into router via **Ethernet** if possible; set a DHCP reservation on your router.
- **Auto-boot after power loss (bonus):** Check BIOS for `Restore on AC/Power Loss → Power On` (not all consumer laptops have this).
- **BIOS tweaks:** Enable Wake-on-LAN (WoL) if supported so another device on LAN can wake it if needed.

---

## 3. Secure Remote Access From the Office (No Port Forwarding!)

**Never open port 22 or agent ports directly on your home router.**

### Recommended Stack: Dual-Path Access

1. **Primary daily chat path (Works even on strict office Wi-Fi):**
   - **Telegram / Discord Gateway** running on the laptop.
   - Outbound HTTPS polling/WebSocket only — no inbound firewall holes, works from phone or office browser (if allowed).
2. **Primary admin / dev path (Private mesh VPN):**
   - **Tailscale** installed on the extra laptop, your phone, and your personal/allowed laptop.
   - Gives you private WireGuard-encrypted SSH, VS Code Remote-SSH, and access to private local web UIs (like a dashboard or `code-server`).
   - Enable **Tailscale SSH** or key-only OpenSSH (`PasswordAuthentication no`, `PermitRootLogin no`).

### Remote Access Alternatives Comparison

| Tool | Use Case | Firewall Friendly? | Notes |
| --- | --- | --- | --- |
| **Tailscale** (Recommended) | SSH, Remote-SSH, private web dashboards | Usually yes (falls back to DERP relays) | Easiest zero-config mesh VPN; generous free personal tier |
| **ZeroTier** | Mesh VPN alternative | Usually yes | Similar concept to Tailscale |
| **Headscale** | Self-hosted Tailscale control plane | Depends on host | Extra complexity; overkill for v1 |
| **Cloudflare Tunnel** | Exposing a private web UI over HTTPS with Zero Trust login | Yes (standard HTTPS) | Great if you want browser-only access behind SSO/OTP; mind SSH/ToS nuances |
| **Telegram/Discord Gateway** | Agent chat, voice memos, triggers, notifications | Yes (outbound only) | Zero VPN needed on office machines |

> **Office IT rule:** Respect your employer's acceptable use policy. **Do not install unauthorized VPNs or SSH tunnels on a locked-down corporate laptop.** Use Telegram/phone/personal device instead.

---

## 4. Agentic Stack on the Extra Laptop

```text
[Office / Phone]
   ├── Telegram / Discord ──────────────────┐
   └── Tailscale (SSH / VS Code / Web UI) ──┼──► [Extra Laptop — 24/7 Home Node]
                                            │       ├── ufw (deny inbound except Tailscale/LAN)
                                            │       ├── systemd: hermes gateway
                                            │       ├── Docker (isolated agent workspace)
                                            │       ├── MCP Servers (scoped, least privilege)
                                            │       ├── Cron + no-agent watchdog scripts
                                            │       ├── Optional: Ollama (small local model)
                                            │       └── Optional: code-server / tmux / zellij
                                            │
                                            └──► Cloud LLM APIs (OpenRouter / Anthropic / etc.)
```

### Key Setup Components on the Node
- **Dedicated non-root user** (e.g., `hermes` or `agent`) for running the gateway daemon.
- **Process supervision:** `systemd` user/system service with `Restart=always` and `RestartSec=10` (plus `loginctl enable-linger <user>` so user services survive logout).
- **Persistent terminal sessions:** `tmux` or `zellij` so SSH drops while commuting never kill an active CLI session.
- **Docker sandbox:** Run Hermes's `terminal.backend: "docker"` so autonomous code/shell execution stays isolated from the host OS.
- **Firewall (`ufw`):**
  - Default deny incoming, allow outgoing.
  - Allow SSH only from `tailscale0` (and optionally your trusted home LAN subnet).
- **Automatic security updates:** Enable `unattended-upgrades` (configure reboot policy carefully so it doesn't silently stay stuck).

### Optional Remote Agentic Capabilities
- **Remote coding runner:** SSH or trigger via Telegram → agent runs tests/builds/scripts on the laptop inside Docker while your main device stays clean.
- **VS Code Remote-SSH:** Edit projects hosted on the extra laptop straight from another laptop with full extensions.
- **Headless browser worker:** Playwright/Chromium in a container for scheduled checks, PDF exports, or status dashboards.
- **Local file / Obsidian mirror:** Sync non-sensitive markdown notes via Syncthing or a private git repo.
- **Home LAN helper:** Safely check router/NAS/printer/Home Assistant status on your home network while you're away.

---

## 5. Reliability, Monitoring & Backups

### Watchdogs (No-Agent / $0 Token Scripts)
Run simple shell/Python cron checks every 15–60 min that message you on Telegram **only when something breaks**:
- `hermes gateway` service not active
- Disk usage > 85%
- RAM usage > 90% sustained
- CPU temperature too high (e.g., > 85°C sustained)
- Backup older than 48 hours
- External heartbeat check (e.g., free Healthchecks.io ping — alerts you if the **entire laptop loses power or internet**!)

### Backups
Keep backups tiny and automated (daily):
- `~/.hermes/config.yaml` (sanitized copy or encrypted)
- `~/.hermes/skills/`
- SQLite memory DB (using `.backup` or `sqlite3` safe snapshot, not raw copy while busy)
- Any agent workspace repos pushed to a private GitHub repo (excluding secrets)

---

## 6. Weekend Build Checklist

### Saturday — Base Server & Access
- [ ] Audit hardware specs + inspect battery health + blow out dust
- [ ] Install Ubuntu Server LTS (or Linux choice) + connect Ethernet
- [ ] Enable charge limit (60–80%) & disable lid-close sleep
- [ ] Create dedicated user, harden SSH (keys only, no root login)
- [ ] Install Tailscale + test SSH from phone on cellular data (off home Wi-Fi!)
- [ ] Enable `ufw` firewall + `unattended-upgrades`

### Sunday — Hermes & Guardrails
- [ ] Install Docker + verify non-root container run
- [ ] Install Hermes Agent + run `hermes setup`
- [ ] Configure Telegram bot + strict `allowed_users` allowlist
- [ ] Set `terminal.backend: "docker"` with restricted workspace mount
- [ ] Enable `hermes gateway` as a `systemd` service + test reboot recovery
- [ ] Add disk/temp/service watchdog + external heartbeat ping (Healthchecks.io)
- [ ] Close lid (or crack slightly), unplug monitor, verify it works from cellular data

---

## 7. Quick Reality Check: Extra Laptop vs Office Access

- What **breaks** in real life:
  - Power outage lasting longer than battery (fix: BIOS auto-boot or smart plug + watchdog alert)
  - Home ISP hiccup (fix: Telegram reconnects automatically; Healthchecks.io tells you it dropped)
  - Swollen battery from sitting at 100% plugged in for months (fix: 60–80% charge cap!)
  - Office firewall blocking VPNs (fix: Telegram/Discord gateway stays outbound-only and unaffected)
