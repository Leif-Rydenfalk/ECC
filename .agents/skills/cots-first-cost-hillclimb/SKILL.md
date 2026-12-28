---
name: cots-first-cost-hillclimb
description: Mandatory COTS-first (use cheap pre-certified industry standards instead of reinventing the wheel) and 3-iteration cost-down engineering workflow with Shenzhen/1688 sourcing and 3 drop-in alternatives per part. Use before designing any custom battery, connector, latch, PCB, enclosure, or mechanism.
license: MIT
metadata:
  version: 1.1.0
  origin: ECC-ce-net
---

# COTS-First & 3-Iteration Cost-Down Engineering

Eliminates bespoke hardware wheel-reinventing by mandating pre-certified commercial off-the-shelf (COTS) industry standards, direct Shenzhen/1688/Ningbo sourcing, 3 drop-in alternatives per component, and a 3-iteration cost-down loop before any custom design is approved.

## When to Activate

- Starting any hardware, mechanical, electronics, battery, enclosure, or product build
- Auditing an existing BOM whose cost, tooling NRE, certification cost, or lead time is too high
- Replacing custom mechanisms (custom battery bricks, custom blind-mate connectors, custom latches, multi-board stacks) with off-the-shelf standards

## Core Workflow (3-Iteration Cost-Down Loop)

### Iteration 0 — Baseline Audit
Record every subsystem's current custom BOM cost (prototype & 250-unit volume), hidden NRE/tooling, certification fees (UN38.3, UL, CE, FCC, MFi), lead time, and failure risk.

### Iteration 1 — Replace Custom With Industry-Standard COTS
For every high-cost/high-risk subsystem, substitute the customer's dominant industry standard:
- **Cinema / Camera Power:** Pre-certified FAA `<100 Wh` **Mini V-Mount 99 Wh** packs (UN38.3/UL2054, built-in BMS + OLED + D-Tap/USB-C) + powered 5-pin BP V-Lock plates (`$3.50–$12` OEM) instead of custom battery bricks + custom connectors + `$5k+` UN38.3 NRE. Enables zero-DG **BYOB** SKU.
- **Power Conversion & Display:** Pre-certified compact pure-sine inverter modules (e.g., Mean Well `NTS-250P-124/-112` or OEM 200W PCBA), true buck-boost `IP2368` (4S) or buck `SW3518S` (2S) 100W USB-C PD modules, and pre-built `ESP32-S3` 2.8" IPS display modules (`Waveshare` / `Sunton` / `Guition`) + `INA226` sensor.
- **Enclosure & Aux:** Standard IP67 carry-on rolling cases (`Ningbo Sino SC081` / `Apache 5800` / `Pelican 1510`), standard laser-cut 1.5–2.0 mm 5052-H32 aluminum faceplate, snap-in NEMA 5-15R outlets (`Qualtek 738W-X2/03` / `Schurter NR010`), 12V COB LED strips in aluminum U-channels, and NC reed switch driving a MOSFET/GPIO.

### Iteration 2 — Eliminate Parts & Source Direct in Shenzhen / China
- Merge redundant PCBs (4 custom boards -> 0–1 simple low-voltage board) and kill custom CNC/turned parts (`0` turned bushes/cam levers)
- Source direct on **1688 / Huaqiangbei / Ningbo / LCSC** with exact Chinese 1688 search keywords alongside US quick-proto retail sources
- Lock **Primary + Alt 1 + Alt 2** drop-in alternatives per subsystem sharing one mechanical cutout/bay guardband

### Iteration 3 — Download Real Official STEP CAD & Audit Specs vs. Required Specs
- Download official manufacturer `.stp` files and 2D mechanical PDFs (Mean Well, Waveshare, Qualtek, Schurter, GitHub/GrabCAD)
- Verify 3D clash-free fit (`0.000 mm3` clash) and catch electrical/mechanical traps (e.g. 4S `16.8V` vs 12V inverter `16.5V` OVP, buck-only vs buck-boost PD, snap-in panel thickness `0.8–2.0 mm`, reed switch `0.25 A` max current)
- Publish a brutally honest **Specs vs. Required Specs** matrix + Twinton Observatory HTML report in `~/ce-files/Agent-Results/`

## Anti-Patterns

- Designing a custom battery pack, custom blind-mate dock, or custom turned fasteners before checking COTS standards
- Stopping at US retail prices without pricing Shenzhen/1688/Ningbo factory direct
- Picking a single unobtainable SKU with zero drop-in alternatives
- Using buck-only USB-C PD modules (`SW3518S`/`XY-PDS100`) on a 12V/14.8V bus expecting 20V/5A (100W)
- Buying mechanical-only V-Lock plates (e.g., SmallRig 2988/3016) expecting 5-pin BP electrical contacts

## Verification Checklist

- [ ] Iteration 0, 1, 2, and 3 costs compared side-by-side (prototype + 250-unit landed duty-paid)
- [ ] Primary + Alt 1 + Alt 2 drop-in alternatives documented with shared mechanical guardbands
- [ ] Direct Shenzhen/1688 RMB pricing + search keywords included alongside US retail fallback
- [ ] Official manufacturer STEP/PDF drawings downloaded and verified in 3D CAD (`0.000 mm3` clash)
- [ ] Specs-vs-Required compliance matrix written with `0` unaddressed design fails
