---
name: ce-net-apps-and-systems-master
description: Operational master map for using ALL CE-Net apps, Blood/Rust cells, CLI tools, and distributed mesh systems together — covering mesh discovery (ce-find, ce-search, tool-catalogue, ocean.register, repo.index), pure ce:// apps via CE Browser (ce-open), mobile Foreman UI, private PQC ce-scale-deploy, distributed compute and fleet hygiene (node-run, build-offload, host-room, ce-fleet-health), state.store, ce-bot, ai.agents, cell.tick, Trana/comms/mail/diary, hardware/parts CLIs, CE-SCOPE-20 security, and personal-signature locks.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# CE-Net Apps & Distributed Systems Master Map

Single operational index connecting every core CE-Net app, typed `.cell` capability, CLI tool, and distributed mesh workflow. Use this map to pick the exact right system immediately, then delegate deep task execution to its specialized companion skill (`ce-scale-deploy`, `trana`, `ce-bot`, `fleet-load-hygiene`, `local-and-global-parts-sourcing`, `supplier-network-building`, `kicad-autoroute`, `client-comms-and-sales`, `version-control-github-mesh-rollback`).

## When to Activate

- Starting a session or onboarding onto the distributed CE-Net mesh and choosing which existing app, cell, or CLI owns a task
- Discovering cross-node repos, cells, docs, or replicated progress trackers before building anything new
- Opening, deploying, or verifying private `ce://` apps and mobile Foreman surfaces
- Offloading heavy builds/tests/renders, coordinating sibling agents, scheduling wakes, or auditing `CE-SCOPE-20` security gates

## Core Workflow & Complete Systems Map

### 1. Discover Across the Entire Mesh First (Never Work in a Local Silo)

```bash
ce-find "<plain words>"                              # Alias for ce-search: queries repos, cells, docs across all mesh nodes
tool-catalogue --find "<need>"                       # Compiled Rust TF-IDF lookup across 1,100+ CLIs and 360+ ceapps
ce cell call ocean.register Search '{"q":"<term>"}' --on <node>
ce cell call repo.index Get '{"name":"<repo>"}' --on <node>
```

Check the single bi-directionally replicated shared results folder (`$HOME/ce-files/Agent-Results/`, also mirrored at `$HOME/Desktop/Agent-Results/`):
- `All-Work-Status.html` — consolidated live master status across all projects
- `Agent-Progress-Index.html` — auto-generated searchable index of every progress file
- `ceo.md` and `<Project>-Progress.md` — active milestones, owners, and checkpoints (never write secrets here)

### 2. Pure `ce://` Native Apps & Mobile Foreman UI

**Pure protocol rule:** Always open and reference apps using pure `ce://<app>` via `ce-open` (which launches CE Browser backed by `browser-blood-core`). **Never** display, pass, or leak internal loopback router URLs (`http://127.0.0.1:7780/ce/<app>/` or `ce://web/127.0.0.1:7780/...`) to users.

```bash
ce-open ce://foreman                                 # Open natively in CE Browser
ce-scale app-route list                              # Inspect every live private mesh app route & RTT
```

| Surface / App | Canonical Address | Primary Role |
| --- | --- | --- |
| **Foreman Hub (Native & Mobile)** | `ce://foreman` · `https://apps.ce-net.com/foreman` (`#agent-results`, `#ce-hub`, `#spend`) | Main operational UI, phone tabs, bot hub, AI spend tracker (upgrade in-place in Twinton Observatory styling; preserve all tabs) |
| **Replicated Results & Trackers** | `ce://agent-results` · `ce://all-work-status` | Live browser view of `$HOME/ce-files/Agent-Results/` and `Agent-Progress-Index.html` |
| **Trana Platform (Blood 0.0.23)** | `ce://trana` | Open-source capability-gated trust, internal threads, media/live, Trana Learn + Kindly AI + Dream Builder, federation |
| **Autonomous Bots (Our Grokbot)** | `ce://ce-bot` (`ce-bot` CLI) | 24/7 Blood-backed multi-provider daemons (`agy -> codex -> pi -> opencode -> claude`) + attenuated bot-to-bot grants |
| **CE Market & Capability Graph** | `ce://market` (`ce-market-cli`) | Capability Graph, peer-reviewed contributions, escrow listings, idle compute auto-earning |
| **Unified MCP Gateway** | `ce://mcp` | Private mesh MCP tool registry & door |
| **Blood Git Forge & Native CI** | `ce://git` · `ce://ci` | Self-hosted repositories, PRs, CI verdicts, and signed release bundles |
| **Core Ops & Business Apps** | `ce://accounting` · `ce://ocean-core` · `ce://domains` · `ce://comms` · `ce://launchpad` | Sovereign org ledgers, Ocean registry, domain routing, comms, app launcher |
| **Hardware & 3D Project Viewers** | `ce://ct150-3d` · `ce://ct150-parts` · `ce://vitruvian` · `ce://everbrick` | Real-time Three.js/GLB CAD viewers and interactive BOM/parts dashboards |

### 3. Private Post-Quantum App Deployment (`ce-scale-deploy`)

Host always-on private apps on admitted 24/7 Linux mesh servers (never rely on a sleeping laptop):

```bash
ce-scale-deploy <app-name> <dist-dir-or-127.0.0.1:port>  # Loopback serve + PQC tunnel + peer route/cap sync
ce-scale-deploy open <app-name>                          # Open pure ce://<app-name> in CE Browser
ce-scale-deploy verify <app-name>                        # Run on a SECOND authorized device (HTTP 200 + fail_closed_pqc)
ce-scale-deploy status                                   # Inspect router health, caps, hosted apps
ce-scale-deploy stop <app-name>                          # Stop cleanly
ce-scale-deploy bootstrap-trust                          # Refresh standing mutual Ed25519 net.scale:* tokens
```

### 4. Distributed Compute, Admission & Fleet Hygiene

Never run heavy Rust/Wasm/Blood builds, test suites, CAD renders, or autorouters on a battery-powered laptop. Check admission first and offload to Linux compute workers:

```bash
host-room                                            # Check CPU/RAM/disk room & heavyjob admission before starting
ce-fleet-health --local                              # Read-only load, PSI, swap-ins, R/D/T states, cursors, disk
ce-fleet-health --all --summary                      # Compact fleet-wide health overview
node-run <cmd>                                       # Run heavy workload on an admitted Linux compute node
build-offload                                        # Offload Cargo build/check/test/run across the build pool
ce cell call build.offload Pool '{}' --on <node>     # Inspect active build pool capacity
ce-mesh-status                                       # Mesh connectivity & service status
ce-vc-audit                                          # Cross-node git commit parity check
disk-offload free <path>                             # Offload cold zero-reader files to private R2 (verify restore before eviction!)
disk-offload restore <sidecar> --check               # Independent restore + SHA-256 identity verification
```

### 5. Persistent State, Blood Cells, Autonomous Bots & Coordination

```bash
# Preferred stack for new .cell/ services (Blood 0.0.23 + state.store)
ce-dot new <dir> && ce-dot verify-blood <dir>
blood test --engine vm

# Durable replicated state (never store secrets/credentials in shared records)
ce cell call state.store HealthOp 'null' --on <node>

# Autonomous multi-provider bots (see skill ce-bot)
ce-bot list
ce-bot status <bot-name>
ce-bot chat <bot-name> "<prompt>"
ce-bot grant <from> <to> --rights Read,Context --ttl-s 3600

# Multi-agent sibling coordination & recurring schedules
ce cell call ai.agents List '{}' --on <node>
ce cell call cell.tick List '{}' --on <node>         # Always snapshot rollback JSON before editing schedules!
```

### 6. Communications, Project Threads, Feed, Mail & Diary

```bash
# Mandatory wave/milestone receipt on Foreman feed (check duplicates first)
foreman post --kind win --link "ce://<app>" "<concise proof, limits, next step>"

# Internal project threads on Trana (NEVER post internal updates to public spaces)
ce cell call thread.live PostOnce '<idempotent-post-json>' --on <node>
ce cell call thread.live Read '{"thread_id":"<id>"}' --on <node>

# Full verbatim client email context & shared IMAP cache (see skill client-comms-and-sales)
ce-client-thread "client@example.com" --last 8
ce cell call mail.imap-reader Search '{"q":"<query>"}' --on <node>

# Daily milestone log & unified passkey approvals
~/dev/diary/bin/diary
ce cell call screen.show Ask '<approval-card-json>' --on <node>
```

### 7. Hardware, Parts, Suppliers & PCB Tooling

```bash
ce-parts-find --market all "<part-query>"            # Live SearXNG + browser-blood-core parts search
research-web hunt "<q1>" "<q2>"                      # Multi-query open-web research via SearXNG
~/dev/ce-parts-find/bin/find scout --want <id>       # Evidence-graded BOM sourcing pipeline
parts-inventory list --product <slug>                # Physical stock + ops.graph reference graph
ce cell call rfq.pack Run '<json>' --on <node>       # Bilingual EN/ZH RFQ pack (document-only)
ce cell call quote.compare Run '<json>' --on <node>  # Normalized landed-USD supplier quote matrix
ce-autoroute-pcb <board.kicad_pcb> --passes 50       # 1-command KiCad 10 + FreeRouting (-mt 1) autoroute
```

## Security (`CE-SCOPE-20`) & Personal-Signature Locks

1. **Private `ce://` by Default (`CE-SCOPE-20`):** Deploy internal apps, docs, previews, and dashboards privately on `ce://`. Only explicitly approved public sites belong on the open Internet.
2. **Never Infer Access From a Link:** Every read and write checks explicit Ed25519 capabilities. Before closing any deployment, verify BOTH an authorized workflow from a **second device** AND fail-closed **anonymous / empty-caps denial** (`capability_denied` / `401` / `403`).
3. **Zero Secret or Loopback Leaks:** Never expose API keys, tokens, passwords, private correspondence, or raw loopback router addresses (`127.0.0.1:7780`) in links, chat, repos, or `Agent-Results/`.
4. **4 Personal-Signature Locks (Absolute):** Never autonomously perform (a) money payouts or orders, (b) legal contracts or NDAs, (c) permanent deletes or unverified evictions, or (d) unapproved external sends or passkey bypasses.

## Anti-Patterns

- **Building before searching:** Writing bespoke scripts or cells without running `ce-find` and `tool-catalogue --find` first.
- **Leaking loopback URLs:** Sending `http://127.0.0.1:7780/ce/<app>/` or `ce://web/127.0.0.1:7780/...` instead of pure `ce://<app>` via `ce-open`.
- **Single-node tunnel vision:** Assuming a local checkout reflects the fleet instead of checking replicated `Agent-Results/`, `ce-find`, and `ce-vc-audit`.
- **Running heavy workloads on laptops:** Compiling Rust/Wasm, rendering CAD, or running headless test suites on a battery-powered workstation instead of admitted Linux compute workers.
- **Skipping 2-device & denial checks:** Calling a `ce://` deploy "live" without verifying from a second authorized device, proving anonymous denial, recording a rollback target, and posting a Foreman feed win.
- **Unscoped public leaks or lock bypasses:** Posting internal updates to public spaces or circumventing passkey cards, stops, or personal-signature locks.

## Verification Checklist

- [ ] Ran `ce-find` / `tool-catalogue --find` and inspected replicated `$HOME/ce-files/Agent-Results/` before starting work
- [ ] Offloaded heavy compiles, tests, and renders to admitted Linux compute (`host-room` / `node-run` / `build-offload`)
- [ ] Opened and linked all mesh apps strictly as pure `ce://<app>` via `ce-open` (`0` leaked loopback router URLs)
- [ ] Verified any deployed `ce://` route on a second authorized device AND confirmed anonymous/empty-caps denial
- [ ] Preserved all existing Foreman tabs/UI in-place using Twinton Observatory styling when touching Foreman surfaces
- [ ] Logged progress in `$HOME/ce-files/Agent-Results/`, posted a verified Foreman feed win, and honored all 4 personal-signature locks
