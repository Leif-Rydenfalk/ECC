---
name: local-and-global-parts-sourcing
description: End-to-end local walk-in, regional (Sweden/EU, US, Shenzhen Huaqiangbei/Ningbo), and global marketplace hardware parts sourcing using ce-parts-find, research-web (SearXNG), browser-blood-core (ce-open), parts.find, parts.inventory, parts.source, and parts.local. Enforces the Ultra-Simple Drop-In Hierarchy, Primary + Alt 1 + Alt 2 verified live URLs, electrical/mechanical trap audits, zero fabricated URLs, and zero CAPTCHA bypass.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Local & Global Hardware Parts Sourcing

Repeatable workflow for locating real, live, in-stock hardware components locally (walk-in / same-day pickup) and globally (authorized distributors + Shenzhen/China OEM direct) using CE-Net's Blood-core-validated search tools, evidence-graded BOM shelf, and drop-in redundancy standards.

## When to Activate

- Sourcing real in-stock parts for a new hardware prototype, enclosure, power system, PCB, or mechanical assembly
- Finding same-day local walk-in parts (Sweden/EU, US retail, or Shenzhen Huaqiangbei/Bao'an/Longhua/Ningbo pickup)
- Auditing an existing BOM for live stock, direct Shenzhen/LCSC/Alibaba/eBay pricing, and drop-in backups
- Replacing slow bespoke designs with Tier 0 / Tier 1 off-the-shelf COTS assemblies (pairs with skill `cots-first-cost-hillclimb`)

## Real CE-Net Sourcing Stack

Always search existing inventory and mesh records first before hitting the open web:

```bash
# 1. Discover existing parts cells, BOMs, and prior sourcing evidence across the mesh
ce-find "parts"
ce-find "<part-keyword-or-mpn>"

# 2. Live multi-market search via Linux hub SearXNG + browser-blood-core SSRF guard
ce-parts-find --market all "Mini V-Mount 99Wh battery"
ce-parts-find --market ebay --md "SmallRig VB99"
ce-parts-find --market shenzhen --json "IP2368 100W buck boost"
ce-parts-find --market 1688 "V口电池 99Wh"
ce-parts-find --market us "Mean Well NTS-250P-112"
ce-parts-find --market ebay "Apache 5800 case" --open 1          # opens #1 in CE Browser
ce-parts-find --validate-url "https://www.lcsc.com/product-detail/C95190.html"

# 3. Open-web parallel metasearch via research.web (self-hosted SearXNG, loopback-only backend)
research-web search "Waveshare ESP32-S3-Touch-LCD-2.8 datasheet STEP"
research-web hunt "Qualtek 738W-X2/03 DigiKey" "Schurter NR010 Mouser"
research-web fetch "https://www.waveshare.com/esp32-s3-touch-lcd-2.8.htm"

# 4. Evidence-graded BOM pipeline (parts.find in ~/dev/ce-parts-find)
~/dev/ce-parts-find/bin/find doctor
~/dev/ce-parts-find/bin/find wants
~/dev/ce-parts-find/bin/find scout --want <want-id> --channel lcsc
~/dev/ce-parts-find/bin/find write --want <want-id>
~/dev/ce-parts-find/bin/find suppliers
~/dev/ce-parts-find/bin/find xref

# 5. Compiled source shelf, physical inventory graph & local print/CNC nodes
ce cell call parts.source Source '{"slugs":["<ce-parts-slug>"]}' --on <node>
parts-inventory list --product <product-slug>
parts-inventory summary
ce cell call parts.catalog HealthOp 'null' --on <node>
ce cell call parts.local HealthOp 'null' --on <node>
```

**Browser verification (`ce-open` / `browser-blood-core`):** Inspect candidate product pages visually with `ce-open "https://..."` to confirm real stock, shipping window, voltage/pinout tables, and downloadable 2D/3D CAD files. `ce-parts-find` validates every URL strictly against `browser-blood-core` WHATWG IPv4/IPv6 SSRF rules (public `https://` only; zero loopback, private, link-local, or credentialed URLs).

## Core Workflow

### Step 1 — Apply the Ultra-Simple Drop-In Hierarchy

Always select the simplest tier that satisfies every engineering requirement before escalating:

| Tier | Architecture | Target Scope | When to Choose |
| --- | --- | --- | --- |
| **Tier 0 — 5-Part Afternoon Drop-In** | Ready-made COTS retail/walk-in/eBay modules (`0` custom PCBs, `0` custom CNC) | Immediate same-day or 48h bench demo | Proving power, thermal, ergonomics, and client demo fast |
| **Tier 1 — 8-Part Modular COTS** | Standardized COTS modules + flat laser-cut aluminum faceplate (JLCCNC/local shop) + pre-built MCU/display (`Waveshare`/`Seeed`) | Functional field prototype (1–25 units) | Clean enclosure fit, zero turned parts, zero custom battery NRE |
| **Tier 2 — 250-Unit OEM Direct** | Validated Tier 1 BOM transitioned to Shenzhen/Ningbo/Dongguan OEM tiers (`1688`, `Alibaba`, `LCSC`, `JLCCNC`) | Small-batch production (50–500+ units) | Unit-cost hillclimb preserving identical cutouts & certifications |

### Step 2 — Search Local Walk-In First, Then Regional & Global Channels

Combine local speed with direct factory economics across all three geographic bands:

1. **Local Walk-In / Same-Day — Sweden & EU:**
   - Electronics, cables, connectors, enclosures, bench supplies: **Kjell & Company**, **Electrokit**, **Elfa Distrelec**, **TME**, **Conrad**, **RS Components**, **Farnell**.
   - Hardware, cases, fasteners, sheet stock, tools: **Biltema**, **Clas Ohlson**, **Hornbach**, **Bauhaus**, local laser/sheet-metal job shops, and authorized `parts.local` 3D-print/CNC nodes.
2. **Local Walk-In / Fast-Ship — US Retail & Distributors:**
   - Same-day retail & cases: **Harbor Freight** (IP65/IP67 Apache cases, tools), **B&H Photo Video** (cinema V-Mount batteries, plates, power), **Home Depot / Lowe's** (fasteners, aluminum extrusions).
   - Overnight certified electronics & mechanical: **DigiKey**, **Mouser**, **McMaster-Carr**, plus US-stock **eBay** listings (`ce-parts-find --market ebay`).
3. **Shenzhen / Pearl River Delta Same-Day Pickup & Direct Factories:**
   - **Huaqiangbei (SEG Electronics Market / HQB):** Same-day walk-in pickup for ICs, buck-boost PD boards, `ESP32-S3` displays, `INA226` sensors, harnesses, COB LED strips, and connectors.
   - **Bao'an & Longhua (Shenzhen) / Dongguan / Ningbo:** Direct OEM factories for UN38.3 Mini V-Mount packs, powered 5-pin V-Lock plates, pure-sine inverter PCBAs, CNC/laser aluminum faceplates (`JLCCNC`), and IP67 injection-molded rolling cases (Ningbo).
   - **Global China Online Channels (`ce-parts-find --market shenzhen` / `--market 1688`):** **LCSC / szlcsc.com**, **Alibaba**, **Made-in-China**, **Waveshare**, **Seeed Studio**, **AliExpress**, **JLCCNC**, and **1688** (use bilingual English MPN + Simplified Chinese keywords).

### Step 3 — Lock Primary + Alt 1 + Alt 2 Verified Live URLs

Every BOM subsystem MUST ship with **three verified drop-in options** (`Primary`, `Alt 1`, `Alt 2`) that share one mechanical cutout/bay guardband and compatible electrical ratings:

- **Primary:** Best cost/spec/availability fit for the current tier.
- **Alt 1:** Second manufacturer or distributor (protects against sudden stockouts).
- **Alt 2:** Local walk-in or fast-ship retail/eBay fallback (protects prototype schedules).

**Evidence Rules (Zero Fabrication):**
- Every URL MUST come from a real `ce-parts-find`, `research-web`, `parts.find`, or verified `ce-open` lookup and pass `ce-parts-find --validate-url`.
- Grade every offer honestly on `parts.find`'s ladder:
  - `verified`: Live page fetched with HTTP 200, SHA-256 saved, and required specs confirmed in page text (`matched_on`).
  - `cited`: Appeared in SearXNG/distributor search result but full spec page not yet fetched.
  - `refused`: Target gated by login or anti-bot wall — record refusal honestly and switch channel or let the human inspect manually. **Never bypass or solve CAPTCHAs.**
- Strip tracking query parameters and record `last_verified_utc`, currency, MOQ, stock status, and shipping origin.

### Step 4 — Mandatory Electrical & Mechanical Trap Audit

Before locking any part into a BOM, check these recurring failure traps:

- **Battery Bus vs. Downstream OVP/UVP:** Compare pack full-charge voltage against load maximum (e.g., 4S Li-ion `16.8 V` max trips a 12V inverter with `16.5 V` OVP; verify input window or pick 24V / compatible inverter).
- **Buck-Only vs. Buck-Boost USB-C PD:** Reject buck-only PD boards (`SW3518S`, `XY-PDS100`) on 12V–14.8V buses if 20V/5A (100W) output is required; specify true buck-boost (`IP2368`, `SC8815`).
- **Mechanical-Only vs. Powered Mounts:** Confirm electrical contacts exist (e.g., 5-pin BP contacts on V-Lock plates vs. mechanical-only clamp plates).
- **Switch & Sensor Current Limits:** Reed switches (`~0.25 A` max) and GPIO pins must drive a MOSFET or relay, never direct load current.
- **Panel Thickness & Mechanical Guardbands:** Confirm snap-in outlet thickness range (e.g., `0.8–2.0 mm` aluminum), connector plug depth, cable bend radius, and sealed-case thermal derating.
- **Safety Certifications & Transport:** Check UN38.3 / UL2054 / CE / FCC / RoHS / IP67 status and airline `<100 Wh` limits (consider zero-DG BYOB SKUs).

### Step 5 — Persist Cross-Referenced Evidence & Replicated Reports

- Save verified sourcing tables and trap audits into `$HOME/ce-files/Agent-Results/<Project>-Parts-Sourcing.md` (and optional HTML dashboard published privately via `ce-scale-deploy`).
- Record physical stock and reference edges in `parts.inventory` (`parts-inventory put`, `parts-inventory record`, `parts-inventory link <part-id> <url-or-supplier-id> --rel sourced_from`) so `ops.graph` links BOM parts to suppliers and datasheets.
- Promote vetted vendors into the durable supplier ledger (see skill `supplier-network-building`).

## Anti-Patterns

- **Fabricating URLs or pricing:** Never guess a DigiKey, LCSC, Alibaba, or eBay URL or quote a price from stale memory.
- **CAPTCHA / anti-bot circumvention:** Never solve, click through, script around, or bypass CAPTCHAs, slider walls, or login gates on 1688/Alibaba/eBay/Amazon; record `refused` and use an open distributor or owner-assisted browser session.
- **Skipping SSRF validation:** Never fetch arbitrary unvalidated URLs or allow loopback/private targets in external parts fetches; always pass URLs through `ce-parts-find --validate-url` / `browser-blood-core`.
- **Single-source fragility:** Never lock a BOM line with only one vendor and zero `Alt 1` / `Alt 2` drop-in alternatives.
- **Over-engineering Tier 0 away:** Never spec custom battery packs, custom connectors, or bespoke CNC blocks when a Tier 0 / Tier 1 COTS module solves the need today.
- **Skipping electrical/mechanical trap checks:** Never approve a part from its title alone without verifying voltage window, buck-boost topology, contact pinout, panel thickness, and current rating.
- **Unapproved purchases:** Never place orders, check out carts, or send external RFQs without explicit owner approval and passkey clearance.

## Verification Checklist

- [ ] Searched `ce-find` and `parts.inventory` / `parts.source` before running external queries
- [ ] Selected the simplest viable tier in the Ultra-Simple Drop-In Hierarchy (Tier 0 -> Tier 1 -> Tier 2)
- [ ] Checked local walk-in / regional fast-ship options alongside Shenzhen/global online marketplaces via `ce-parts-find` / `research-web` / `parts.find`
- [ ] Locked `Primary + Alt 1 + Alt 2` drop-in alternatives per subsystem with live `browser-blood-core`-validated `https://` URLs (`0` fabricated URLs, `0` CAPTCHA bypasses)
- [ ] Completed electrical & mechanical trap audit (voltage/OVP, buck-boost PD, active contacts, current ratings, panel thickness, certifications)
- [ ] Saved cross-referenced sourcing report in `$HOME/ce-files/Agent-Results/` and linked parts/vendors in `parts.inventory`
