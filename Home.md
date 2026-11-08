# ⚒️ ForgeC2 — Feature Tour

**中文版：[功能介绍（中文）](Home-zh)**

**ForgeC2** is a self-hosted, open-source **command and control (C2) framework** for authorized red team operations and adversary simulation. It ships as a **single binary** with an embedded web console, so there is nothing to deploy besides one executable.

- **Source & releases:** https://github.com/r0si/forgec2
- **Public landing:** https://r0si.github.io/forgec2/
- **License:** MIT
- **Built with:** Go 1.26, Gin, GORM, PostgreSQL, React + Vite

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

## 1. The console

The web UI is embedded in the binary — no separate frontend deployment, no Node runtime on the server. It is a fully responsive operator console with:

- A **sidebar-driven workspace**: beacons, listeners, events, traffic, payload generator, infrastructure, DNS, domain fronting, automation rules, macros, BOF, scripting, toolkit, scanner, tokens, OPSEC, lateral movement, privilege escalation, pivoting, loot, credentials, BloodHound, attack planning, campaigns, chat, AI, reports, asset management, integrations, tags, groups, autotag, phishing, circuit breaker, cloud, NTLM relay, topology, and proxy chains.
- **Live updates** over the console WebSocket (with a graceful Offline state when it is unavailable).
- **Permission-gated navigation**: tools are hidden when the operator's role lacks the matching permission, so custom roles never see dead links.
- **Two audit views**: a tamper-evident audit log and a generated report packager.

---

## 2. Implant generation (payload factory)

- Build **Windows, Linux, and macOS agents** from the browser: profiles, stagers, shellcode, DLL, EXE, ELF, and a .NET assembly pipeline.
- **Registration secrets** are minted server-side (sealed rows in the DB) and injected via `-ldflags`, so agents authenticate before their first beacon.
- **Module inclusion**: compile only the task modules you need (e.g. `core` for the minimal build), cutting payload size and attack surface.
- **Artifact signing** with an ECDSA code-signing flow, and optional benign-import spraying to make binaries blend in.
- **mTLS payload stagers** with client-certificate identity, plus an auth-gated fetch that never serves payloads to unauthenticated callers.

---

## 3. Transports

Built-in listeners across **9 transports**, plus QUIC / UDP / SMB peer-to-peer mesh, with **mTLS** options, HTTP/2 cleartext (h2c), DNS, ICMP, and SSH variants. Per-build TLS fingerprint profiles randomize observable JA3/JA4 surface, and agent traffic can be shaped by the **malleable profile** system (URI, headers, body transforms, jitter).

---

## 4. Post-exploitation & task library

**223 implant tasks** across enumeration, credential access, lateral movement, persistence, defense evasion, collection, and exfiltration — including hashcat and BloodHound integrations, file and credential vaulting with per-chunk HMAC-chained transfers (replay- and reorder-proof), macro pipelines, and automation rules that react to beacon events.

---

## 5. AI copilot

The in-console AI assistant can query agents, compose task plans, and **create/run/update/delete its own plugins** through gated tools. It also has a **knowledge base with blinded (HMAC-tokenized) indexing** and IDF-ranked search, so an operator can chat with collected engagement notes without the index ever seeing plaintext in the database.

---

## 6. OPSEC & operations safety

- **OPSEC rules** (kill-date, working-hours, environment checks) compiled into generated agents.
- **Circuit breakers** for outbound probing, and a **data-loss prevention** layer on bulk exports.
- **Two-man approval** for dangerous task types, soft-locking agent conflicts, and idempotency keys on task creation.
- A **hash-chained audit log** with exportable NDJSON verification evidence, and an unkeyed hash that honestly bounds what it can prove (it does not claim to detect a full rewrite).

---

## 7. Supply chain & updates

- **Signed releases** (Ed25519) with a published verifying key, and cross-compiled Linux/Windows × amd64/arm64 archives.
- **Hot updates** inside the app that roll back automatically if the new build fails to come up healthy.
- SHA-256 verified handover bundles (with an **opt-in signing** mode that keeps `valid` ≠ `trusted` honest).
- A Go module + frontend CI that pins dependencies, runs race-detector legs, and enforces **coverage and bundle-size ratchets** — so a silent regression cannot slip through without a gate going red.

---

## 8. Multi-tenancy & roles

Every operator asset is tenant-scoped by default; **custom roles** define the exact permission set, the sidebar hides what a role cannot use, and the permission gate scans *every* server file — a new mutating route cannot ship without a permission check. The demo ships with a narrowly-scoped read-only role so lookers never need write access.

---

## Learn more

- [README](https://github.com/r0si/forgec2/blob/main/README.md) — quick start and architecture
- [Deployment](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md) — bare metal, Docker, and TLS
- [Command reference](https://github.com/r0si/forgec2/blob/main/docs/COMMAND_REFERENCE.md)
- [Capability matrix](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md)
- [Plugin authoring](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md)
