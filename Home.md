# ⚒️ ForgeC2 — Feature Tour

**中文版：[功能介绍（中文）](Home-zh)**

**ForgeC2** is a self-hosted, open-source **command and control (C2) framework** for authorized red team operations and adversary simulation. It ships as a **single binary** with an embedded web console, so there is nothing to deploy besides one executable.

- **Source & releases:** https://github.com/r0si/forgec2
- **Public landing:** https://r0si.github.io/forgec2/
- **License:** MIT
- **Built with:** Go 1.26, Gin, GORM, PostgreSQL, React + Vite
- **Database:** PostgreSQL (only supported backend since v2.8)
- **Default port:** 8000 (HTTP console, HTTPS self-signed on first boot)

> Use only with explicit written permission from the system owner. This wiki describes the framework; nothing here authorizes scanning anyone's systems.

## At a glance

| | ForgeC2 |
|---|---|
| Packaging | one binary, embedded web UI |
| Web console | built in (React + Vite) |
| Implant tasks | 223 |
| Transports | 9, plus QUIC/UDP/SMB P2P |
| Payload factory | in-browser, server-side cross-compile |
| AI copilot | built in |
| Update path | signed, in-app, rolls back on failure |
| License | MIT |

---

## 0. Quick start

Pull the published container image — no local Go/Node toolchain or source build needed:

```bash
docker pull ghcr.io/r0si/forgec2:edge
```

Prepare a writable `/data/config.yaml` from [`config.example.yaml`](https://github.com/r0si/forgec2/blob/main/config.example.yaml), persist `/data` for the database and keys, and set `FORGEC2_DATA_DIR=/data`. The image targets Linux amd64 (use Linux containers on Docker Desktop). Keep TLS enabled and restrict the console to localhost or a trusted management network.

---

## 1. Architecture

```
                    ┌─────────────────────────────────────────────────────────────┐
  Operators ───────►│ ForgeC2 Server (one binary, one port 8000)                  │
                    │                                                             │
                    │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
                    │  │   Web UI     │  │   REST API   │  │   Beacon        │  │
                    │  │ React + Vite │  │  Gin + WS    │  │   endpoints     │  │
                    │  │  (embedded)  │  │    + AI      │  │                 │  │
                    │  └──────────────┘  └──────────────┘  └─────────────────┘  │
                    │                                                             │
                    │ PostgreSQL · plugins · scripting · OPSEC rules              │
                    │ build queue ──► cross-compiled implants                     │
                    └──────────────────────────────┬──────────────────────────────┘
                                                   │
                 HTTP(S) · WSS · gRPC · mTLS · H2C · TCP · DNS · ICMP · SSH
                                                   │
                    ┌──────────────────────────────▼─────────────────────────────┐
                    │ Windows / Linux / macOS implants  (+ P2P mesh)             │
                    └────────────────────────────────────────────────────────────┘
```

### How the pieces fit together

- **The server binary** embeds the React console (`internal/webdist/dist` via Go `embed`), the REST API, the beacon endpoints, the payload build queue, and the plugin runtime — all in one process, listening on one port.
- **PostgreSQL** is the only supported backend (SQLite support was removed in v2.8). All migrations are versioned and applied at startup; security-sensitive handlers are guarded by static gates in the frontend check suite (route-auth, tenant-scope, owner-scope, tx-queries, error-sanitization, and more).
- **Payload generation** is server-side: the factory cross-compiles implants in the build queue, then serves the finished artifact only after the build job completes.
- **WebSocket** carries the live console state (online agents, task pushes, notifications). When the public gateway blocks it, the console shows `Offline` immediately (verified by a health probe) and polls for data instead of hanging.
- **AI copilot** sits next to the API: it can query agents, compose plans, and author plugins through gated tools.

---

## 2. The operator console (all 40 sidebar pages)

The console ships 43 routed pages. Organised by workstream:

### Operations

- **Dashboard** — engagement overview: agent counts by status, fleet map, recent events, system metrics.
- **Beacons** (`/agents`) — the implant fleet table with per-agent detail pages: files, interactive shell (xterm), persistence manager, screen capture, token lab, traffic view, task history.
- **Listeners** — create/edit/disable listener profiles per transport, with generated endpoint strings.
- **Events** (`/events`) — the engagement timeline: check-ins, task results, privilege events, photores. Each entry links to the agent.
- **Traffic** — per-agent traffic inspection with payload placement.
- **Payload generator** — profiles, formats (EXE/DLL/PS1/ELF/macOS), icons, persistence options, module selection, build queue, artifact download.
- **Infrastructure** — ACME (Let's Encrypt) provisioning, certificate management, and the domain fronting UI.
- **DNS** — DNS listener + zone records.
- **Domain fronting** — front domain list and health probes (a TLS-intercepting CDN doll).

### Dominate & penetrate

- **Automation rules** — event-triggered actions: create tasks, set sleep, notify, run macros, webhooks.
- **Macros** — multi-step command pipelines with per-step retry.
- **Scripting** — JavaScript (goja) automation scripter with a sandbox.
- **Toolkit** — drop-in operator tooling.
- **Scanner** — port/service scanning orchestrated through agents.
- **Tokens** — token steal / make / revert lab.
- **OPSEC** — environment profiles and the guardrails that compile into generated agents (kill-date, working hours).
- **Lateral movement**, **privilege escalation**, **pivoting** — the red-team workbench.
- **Loot** — the collected evidence vault.
- **Credentials** — a credential store with dedup keys, vault and hashes view.
- **BloodHound** — ingestion and query UI for BloodHound collector output.
- **Attack planner** — MITRE ATT&CK coverage map and operation flow.
- **Campaigns** — multi-agent engagements with deadlines made enforceable.
- **Chat** — operator-to-operator chat.
- **AI** — the copilot, knowledge base, attachments, and approval flows.
- **Reports** — generated report packager (exportable bundle with hashes).
- **Assets** — asset management.
- **Integrations** — webhook / notification delivery.
- **Settings** — users, roles (custom), security, TLS, profiles, backups.
- **Tags / Groups / Autotag** — agent labeling and grouping (with creator attribution).
- **Phishing** — templates, campaigns, captures, and the public landing pages.
- **Circuit breaker** — kill-switch for outbound probing.
- **Cloud** — cloud credential collection.
- **NTLM relay** — relay status and sessions.
- **Topology** — network map.
- **Proxy chains** — multi-hop fronting.

### Information design

- **Dark and light themes**, fully localized (English / 中文), WCAG-aware (labels, roles, focus rings), no page overflows at mobile widths, and visual regression baselines checked in CI against the real UI.

---

## 3. Payload factory in depth

- **Registration secrets minted server-side**: a sealed row in the DB binds to the first agent that registers with it. Injection happens via `-ldflags`, so the secret never appears in plaintext on the build line. Also available as a CLI: `mint-reg-secret` (can bind to a tenant so the agent lands in that tenant).
- **Formats**: Windows EXE/DLL, PowerShell, Linux ELF, macOS binaries, shellcode, Donut, one-liners, and a .NET assembly pipeline. Custom icons and JPG double-extension disguise included.
- **Module inclusion** (`docs/AGENT_MODULES.md`): build agents with only the modules you need — e.g. `core` for the minimal implant — trimming payload size and attack surface.
- **TLS fingerprint (JA3/JA4)**: an optional per-build setting. `stable` (default) keeps the fixed Chrome Auto ClientHello; `randomize per connection` hands out a real browser profile on every handshake, and a full profile name (`chrome`, `firefox`, `safari`, `edge`, `ios`, `android`, `360`, `qq`) pins one. JA3 and JA4 are both derived from the same hello, so one option moves both hashes — a client cannot randomize one while keeping the other stable.
- **Artifact signing**: ECDSA code-signing flow with a pluggable key.
- **Benign import spraying** to blend PE artifacts into their environment.
- **mTLS payload stagers** presenting a client certificate embedded in the stager; the fetch is auth-gated (beacon key required) and never serves payloads to unauthenticated callers.
- Build jobs are queued, auditable, and support rollback if a build errors out.

---

## 4. Transports (9 + P2P)

| Transport | Status | Notes |
|---|---|---|
| HTTP(S) | Core | The default path for every platform |
| TCP | Core | Raw socket listener |
| DNS | Hardened | DoH/DoT fields, fragmented queries |
| WSS | Hardened | Persistent WebSocket, binary frames, keepalive |
| gRPC | Hardened | `grpcs://` TLS + keepalive; mTLS with a client CA |
| SSH | Experimental | Credentials and host-key pinning |
| ICMP | Hardened | Envelopes split across Echo payloads |
| UDP | Experimental | One datagram per beacon |
| QUIC | Experimental | TLS 1.3, ALPN `h3`/`fc2`, stream-framed |
| mTLS / H2C | Experimental | Selector only on the generate form |
| SMB P2P | Hardened | Windows named pipe / Unix socket |

- **Malleable profiles** shape URI, headers, body transforms and response jitter per deployment.
- **Per-build TLS fingerprint profiles** randomize observable JA3/JA4 surface.
- **P2P mesh** chains agents through parent/child relations (SMB named pipes on Windows, Unix sockets on Linux).
- **External C2** via Discord/Slack bridges for exfil-free control channels.

---

## 5. Post-exploitation task library (223 tasks)

One shared registry spec table drives both teamserver and agent, so what the console shows is exactly what the agent can run. Representative groups:

- **Access** — shell, PowerShell, execute-assembly, BOF, PowerPick, PE/CLR loading, token steal/make/revert, credentials, mimikatz, kerberoast, DCSync.
- **Lateral** — WMI, WinRM, PsExec, pass-the-hash, pass-the-ticket, SMB/TCP relay, SOCKS5, port forwarding, NTLM relay.
- **Persistence** — registry, scheduled tasks, startup, WMI, services, COM hijack, IFEO.
- **Evasion** — AMSI/ETW bypass, VEH unhooking, hardware breakpoints, sleep masks, sandbox detection.
- **Surveillance** — screenshots, live screen, window-titled keylogging, recording, clipboard, remote input.
- **Recon** — cookie export, VPN/WiFi credentials, port scanning, process tree, OS/domain discovery.
- **File transfer** — per-chunk HMAC-chained transfers with replay and reorder detection; a rejected chunk never resets the chain (poisoned-transfer guard).
- **Workflows** — multi-step pipelines across agents with step-level retry and macro support.

The full per-task × per-OS matrix (including C-implant deltas) lives in [`docs/CAPABILITY_MATRIX.md`](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md) and is generated from the task registry — the table in the repo is always in sync with what the code actually ships.

---

## 6. AI copilot

- **Provider-agnostic**: DeepSeek, OpenAI, Claude, or any OpenAI-compatible model, configured in Settings.
- **Context-window budgeting** keeps long engagements within model limits.
- **Four gated tools** let the assistant author plugins end-to-end:
  - `create_plugin` (write, approval required) — writes manifest + entry, validates, registers; never executes.
  - `run_plugin` (write, approval required) — executes command plugins.
  - `update_plugin` — rewrites the entry of an assistant-authored package, patch-bumps version, re-registers.
  - `delete_plugin` (destructive, approval required) — unregisters it.
- **Knowledge base**: uploads are chunked, encrypted at rest, and indexed by **blinded HMAC tokens** (the DB never stores plaintext for the index) with **trigram (pg_trgm) indexed LIKE search** on PostgreSQL, and **IDF-weighted ranking** that surfaces the distinctive term first.
- **Attachment IDOR protection** and tenant scoping throughout.

---

## 7. OPSEC and operations safety

- **OPSEC rules** compiled into generated agents: kill-date, working-hours, environment checks (threat score, honeypot signals).
- **Circuit breakers** that stop outbound probing when targets look burned.
- **Two-man approval** for dangerous task types, with the approver forced to differ from the creator.
- **Soft-locking agent conflicts** and **idempotency keys** on task creation so one action can't become two on retry.
- **Hash-chained audit log** (`auditEntryHash`, `PrevHash` → `EntryHash`): detects **partial** tampering (one row edited, one row removed, a link rewritten). The hash is unkeyed and the algorithm public, so it deliberately does **not** claim to detect a full rewrite — that would need a keyed MAC or an external anchor. Purges leave a marker record; verification accepts a discontinuity only at the window start when the id sequence has a gap; exports stream NDJSON with every hashed field plus both hashes for offline verification.
- **Read-only demo** ships with a narrowly-scoped observer role and a read-only gateway: business writes, beacon endpoints, and WebSocket upgrades are rejected there.

### Login log: who signed in, from where

`/audit` has a second tab, **Login log**, that answers the question the full audit stream buries:
who authenticated, from which IP and region, when, and with what result.

- **Columns**: time (RFC3339, UTC), user, IP, **region** — country plus the city the provider resolved
  (`中国 · 北京`), or `Local / LAN` for loopback — result, details, with a user-substring filter, a
  success/failed filter and server-side pagination.
- **Export page CSV** downloads the visible page (time, user, action, IP, country, city, result, details)
  with the same quoting and spreadsheet-formula neutralisation as the audit export, under a timestamped
  filename so two exports in a day cannot overwrite each other.
- **24-hour rollup** above the table: successes, failures, distinct source IPs, and a per-region
  `failed/ok` chip, so a credential-spray attempt is visible without reading every row. The rollup is
  advisory: a failed aggregate logs a warning and never hides the event list.
- **The audit chain stays the source of truth.** The endpoint requires `audit.read` and is tenant-scoped
  like the audit page; it returns only `login`, `login_failed` and `logout` rows (an allowlist, not a
  pattern), so a future audit action cannot leak into an authentication view.
- **Countries live in a separate cache table** (`login_geos`, keyed by IP, seven-day TTL) and **not on
  the audit row**: the audit log is a hash chain, so rewriting a row after insert to attach a country
  would break the chain it exists to protect. Resolution is also kept off the request path — the panel
  reads the cache, queues misses, and a single rate-limited background worker fills them in, labelled
  `Unknown (resolving)` until it does.
- **Opt-in egress.** Country lookup requires `server.geoip_enabled: true`; it tries ip-api.com, then
  ip.zxinc.org (UTF-8, no shared quota, which keeps the feature usable on networks that cannot reach the
  first), then ip.taobao.com, backs a refusing provider off for two minutes, and makes no call at all
  when the flag is off. The **same chain** resolves an agent's check-in IP for the console's
  country/coordinate columns; only ip-api.com publishes coordinates, so a fallback answer updates
  country and city without moving the agent's map marker.
- **Visible on the public demo.** The demo observer holds `audit.read`, so the Audit page and its Login log
  are part of the tour: every visitor can see sign-in records (time, user, IP, country), including other
  visitors' and the operator's. That is a deliberate trade-off for a demo whose observability is the point.

---

## 8. Supply chain & updates

- **Signed releases** (Ed25519) with a published verifying key; tag builds fail closed without the signing key.
- **Cross-compiled release archives** (Linux/Windows × amd64/arm64) with `.sha256`, detached `.sig`, and an SBOM.
- **Verifiable hot updates**: the server downloads the matching asset, verifies checksum and signature, snapshots the database, restarts through a generated restarter, and records the outcome in `.update/last`. A boot that fails to come up healthy rolls back to the previous binary. Concurrent updates get `409`.
- **13 CI jobs**: vet, golangci-lint (with gosec, pinned to the `v2.14.0` binary), govulncheck, gitleaks, the race detector, Windows agent-logic tests, fuzzing, the C-implant build, Docker, API smoke, Go agent E2E, the frontend gates, and live UI E2E.
- **Static gates** — a set of custom structural checks in CI (route-auth, tenant-scope, owner-scope, tx-queries, error-sanitization, command separators, task docs, MITRE coverage, runtime paths, docker context, nav permissions, discarded results, HTTP status, guarded clients, goroutine recovery, test stdio, etag, docs drift). Each exists because that bug class shipped once by hand.
- **Coverage ratchets** on both sides (Go and frontend), raised in the same change that adds tests, and a first-paint bundle budget that prevents route chunks from leaking back into the entry.

---

## 9. Multi-tenancy & roles

- Every operator asset is **tenant-scoped by default**; scoping goes through a relationship when the table has no tenant column (agent status events, one-shot tasks via the agent; scripts, phishing assets, workflows via the creator), and never by identity alone.
- **Custom roles** define the exact permission set; the sidebar hides what a role cannot use.
- A **permission gate** scans every server file — a new mutating route cannot ship without a permission/role check or a documented public exception.
- The built-in roles (`admin`, `user`, `demo-observer`) are the defaults; the demo ships a narrow read-only role so public lookers never get write access.
- Handover bundles (`summary.md`, `timeline.md`, `tasks.csv`, `audit.ndjson`, `agents.json`, `credentials.json`, `iocs.json`, `plugins.json`, `MANIFEST.json`) are per-member SHA-256'd by a hashing writer; signing is opt-in, and `signature.valid` is deliberately kept distinct from `trusted`.

---

## 10. Configuration & deployment

Everything lives in one YAML file — [`config.example.yaml`](https://github.com/r0si/forgec2/blob/main/config.example.yaml) is the reference:

| Key | Purpose |
| --- | --- |
| `server.port` / `server.tls_enabled` | Listen address and TLS termination (self-signed cert auto-generated on first boot) |
| `server.allowed_origins` / `cookie_domain` | Cross-host / cross-domain deployment |
| `implant.default_interval` / `default_jitter` | Beacon cadence defaults |
| `implant.default_skip_tls` | Agent skip-TLS from build time |
| `ai.provider` / `api_key` / `model` | AI assistant backend |
| `rate_limit.login.*` | Auth brute-force protection |
| `server.geoip_enabled` | Opt-in country lookup for sign-in IPs (and beacon IPs): contacts ip-api.com, then ip.zxinc.org, then ip.taobao.com. Off by default — no outbound call when disabled |

Secrets (JWT, beacon key, loot/ext-c2/backup/credential/CSRF keys) are generated on first boot, persisted to the same file with `0600` permissions, and can be reloaded without restart from the console (`reload` command); unknown keys survive console saves (a save never deletes keys it doesn't know).

Deployments:

- **Docker**: the published `ghcr.io/r0si/forgec2:edge` image (`docker-compose.yml` in the repo) or the release archives.
- **Bare metal**: the single binary plus PostgreSQL.
- **Reverse proxy**: the server binds a configurable address and terminates TLS itself; fronting with nginx is optional and covered in [`docs/DEPLOY.md`](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md).

### Backups & logs (operator knowledge)

- The server's built-in backup is SQLite-only and refuses to run under PostgreSQL, so the demo backs up with `pg_dump` — see [`deploy/demo/README.md`](https://github.com/r0si/forgec2/blob/main/deploy/demo/README.md) for the scripted command and cron line.
- Container logs are capped by docker (`max-size 10m × 3`); the nginx gateway's own access/error logs are covered by a shipped logrotate policy (`deploy/demo/logrotate.conf`).

---

## 11. Plugin authoring

Plugins (command / hook / report) are packages with a `manifest.yaml` + an entry file, supporting interpreters: python, python3, powershell, pwsh, bash, sh, go, wasm.

- Scaffold one valid by construction: `go run ./cmd/plugin-init -name <name> -type <command|hook|report> -interpreter <interp> -dir <dir>`
- Validate and execute: `go run ./cmd/plugin-check <dir> -run`
- Sign: `PLUGIN_SIGNING_KEY=<seed> go run ./cmd/sign-plugin <dir>` (`-gen` to create a key)
- The AI copilot can author plugins end-to-end with the four gated tools described above.
- Full contract: [`docs/PLUGIN_AUTHORING.md`](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md) and the JSON schema in [`docs/schemas/plugin-manifest.schema.json`](https://github.com/r0si/forgec2/blob/main/docs/schemas/plugin-manifest.schema.json).

---

## 12. How it compares

| | **ForgeC2** | Sliver | Mythic | Havoc | Cobalt Strike |
|---|---|---|---|---|---|
| **Packaging** | One binary, embedded web UI | Server + CLI client | Docker Compose stack | Teamserver + Qt client | Java teamserver + desktop client |
| **Web console** | ✅ built in | ❌ | ✅ | ❌ (Qt desktop) | ❌ (desktop) |
| **Transports** | 9 built in + QUIC/UDP/SMB P2P | mTLS, WireGuard, HTTP(S), DNS | via installable C2 profiles | HTTP(S), SMB, External C2 | HTTP(S), DNS, SMB, TCP |
| **Payload builds** | Server-side cross-compile | Server-side Go compile | Per-agent containers | Teamserver | Artifact Kit add-on |
| **AI copilot** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Update path** | Signed, in-app, rolls back | Manual replace | `mythic-cli` check only | Manual | Vendor updater |
| **License** | MIT | GPL-3.0 | BSD-3-Clause | GPL-3.0 | Commercial |

*Structural comparison as of October 2026, taken from each project's public documentation. It compares packaging and delivery, not tradecraft or detection rates.*

---

## Learn more

- [README](https://github.com/r0si/forgec2/blob/main/README.md) — quick start and architecture
- [Deployment](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md) — bare metal, Docker, TLS, upgrades
- [Command reference](https://github.com/r0si/forgec2/blob/main/docs/COMMAND_REFERENCE.md) — every task type and its parameters
- [Capability matrix](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md) — per-task × per-OS availability
- [Plugin authoring](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md) — manifest, tiers, and signing
- [Plugin tiers](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_TIERS.md) — quotas and sandboxing
- [Agent modules](https://github.com/r0si/forgec2/blob/main/docs/AGENT_MODULES.md) — include/exclude modules per build
- [ARCHITECTURE](https://github.com/r0si/forgec2/blob/main/ARCHITECTURE.md) — request paths, storage, build pipeline
- [AUDIT](https://github.com/r0si/forgec2/blob/main/docs/AUDIT_INTEGRITY.md) — what the hash chain does and does not prove
- [CHANGELOG](https://github.com/r0si/forgec2/blob/main/CHANGELOG.md) — release history
- [SECURITY](https://github.com/r0si/forgec2/blob/main/SECURITY.md) — vulnerability disclosure
- [CONTRIBUTING](https://github.com/r0si/forgec2/blob/main/CONTRIBUTING.md) — build, test and release conventions
