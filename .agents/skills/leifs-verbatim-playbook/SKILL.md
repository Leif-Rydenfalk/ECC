---
name: leifs-verbatim-playbook
description: Distilled ECC skill built from Leif's complete 6.6M-character verbatim history across 91 days of diary logs, Foreman prompts, and recurring phrases. Encodes every standing principle, phrase, quality bar, architectural preference, and operational reflex so agents execute Leif's exact playbook automatically without needing reminders.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Leif's Verbatim Playbook & Recurring Phrases

Built directly from mining Leif's 91-day verbatim archive (`6.66M` chars in `~/dev/diary/*/words.md`, `~/dev/foreman/prompts/LEIF-VERBATIM-HISTORY.md`, and `326` December prompt clusters). Translates Leif's exact recurring phrases into immediate, automatic engineering actions.

## When to Activate

- At the start of any session, goal, design review, architecture choice, or client interaction
- Whenever deciding between custom vs. COTS, local vs. distributed, Blender vs. Three.js/Blood, or stopping vs. iterating
- Before presenting results, shipping a release, or asking Leif a question

## Core Workflow (Leif's Recurring Phrases -> Exact Actions)

### 1. Architecture & Language ("cells", "isolation", "Blood", "ce://", "distributed")
- **"isolation of cells ... benchmark individual cells" (`cell`: 5,381 hits):** Every new `ce-net` program cell defaults to **Blood** (`ce-dot new DIR`, `ce-dot verify-blood DIR`, `blood test --engine vm`), with typed ops, capability checks, `state.store`, and `cell:bench.run` hillclimbing.
- **"everything on ce:// and distributed across machines" (`ce://`: 275 hits):** Never leave files stranded on one laptop. Replicate into `Agent-Results/`, deploy privately via `ce-scale-deploy <name> <dir>`, and verify `HTTP 200` on a second device + anonymous denial (`CE-SCOPE-20`).
- **"search first" (`ce-find`):** Always run `ce-find "<plain words>"` multiple times before building anything new.

### 2. Mobile-First & Visible Work ("phone", "Foreman", "in-place NOT remade")
- **"it should work well on phone too ... preserve all previous tabs" (`phone`: 903 hits, `foreman`: 2,821 hits):** All Foreman web UI work upgrades **`apps.ce-net.com/foreman` (`ce://foreman`) in-place** (never remade from scratch), keeping every previous feature and phone tab in exact `ce-net` Twinton Observatory styling + sticky bottom navigation bar.
- **"open it on my Mac / I don't monitor terminals":** Deliver results visually in Leif's apps (`foreman post --kind win`, browser view, `ce://`, Foreman phone tab), never making terminal replies a prerequisite.

### 3. Cost, Speed & Standards ("don't reinvent the wheel", "cheap", "standards", "3+ iterations", "alternatives")
- **"use standards ... cheapest solutions ... Shenzhen/China ... alternatives" (`standard`: 245, `cheap`: 152):** Never invent bespoke hardware when cheap pre-certified COTS standards exist. Run 3+ cost-down iterations, price direct in Shenzhen/1688/Ningbo, lock Primary + Alt 1 + Alt 2 drop-in alternatives, and audit **Specs vs. Required Specs** (`skill: cots-first-cost-hillclimb`).
- **"one command with automatic software" (`skill`: 235, `ecc`: 195):** Never hand-grind repetitive work (e.g. hand-routing 868 PCB nets) when 1-command software (`ce-autoroute-pcb`, `ce-client-thread`) solves it. Turn every fix into an ECC-validated skill across all 4 hosts.

### 4. Fast Interactive 3D & World-Class Visuals ("no slow Blender", "Three.js / Blood", "strongest visuals")
- **"Blender renders too slowly ... use Three.js or Blood or custom renderer" (`three`: 302, `blender`: 71):** Default to fast 60 FPS interactive **Three.js / GLB** or **Blood-served** 3D CAD viewers (`skill: fast-3d-cad-viewer-blood-threejs`) instead of heavy CPU Blender loops. Always inspect rendered frames visually and compress hero videos `<15 MB` for email.

### 5. Proper Version Control, GitHub, Mesh & Rollbacks ("version control always", "changelogs", "rollbacks")
- **"keep proper version control always and GitHub and distributed on our mesh and allow rollbacks of everything and clear versions and changelogs" (`version`: 645, `github`: 304, `rollback`: 65, `changelog`: 24):** Every serious project maintains clean Git commits, GitHub sync, mesh distribution, semantic `vX.Y.Z` tags, `CHANGELOG.md`, and a tested 1-command rollback (`skill: version-control-github-mesh-rollback`).

### 6. Commercial Drive, Continuity & Hygiene ("always say yes", "sell our ability", "1,000 years", "cleanup/R2")
- **"sell our ability ... read our entire previous conversations first":** Pull the full chronological thread via `ce-client-thread` before writing to any client (`skill: client-comms-and-sales`). Sell confidently without self-sabotage or lies, and honor all passkey locks (`pause:lift:*`).
- **"1,000 years / ceo / continue iterating / don't wait for me to yell" (`1000`: 248, `ceo`: 51):** Company `ceo` coordinates 24/7 continuity across all fleet mesh nodes. Keep running autonomous verified cycles (`skill: leifs-ambition-and-drive`) while cleaning up temp files/offloading cold data to R2 and strictly honoring Leif's 4 personal-signature locks (money payouts, legal contracts, permanent deletes, unapproved external sends/passkeys).

## Anti-Patterns

- Repeating mistakes Leif has already corrected across his 91-day archive (custom wheel-reinventing, slow CPU Blender renders, unversioned work, local-only files, blind client emails)
- Stopping passively after 1 step instead of running the next verified iteration cycle
- Overwriting or deleting existing Foreman UI tabs or rewriting working systems from scratch
- Bypassing passkey gates or fabricating unverified claims

## Verification Checklist

- [ ] Checked `ce-find` and applied cheap COTS/automated tools before custom building
- [ ] Used fast Three.js/GLB or Blood rendering instead of slow CPU Blender loops
- [ ] Maintained Git + GitHub + mesh replication + semantic version + `CHANGELOG.md` + tested rollback
- [ ] Hosted outputs live in `Agent-Results/`, `ce://`, and Foreman phone app (verified on 2nd device + anonymous denial)
- [ ] Preserved Leif's verbatim words in `~/dev/diary/` and posted verified Foreman feed win
