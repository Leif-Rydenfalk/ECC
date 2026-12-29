---
name: supplier-network-building
description: Systematically build, verify, and maintain a durable multi-region supplier network (local walk-in/regional shops, Shenzhen/Ningbo/Dongguan factories, LCSC/DigiKey/Mouser distributors, quick-proto retail) using CE-Net supplier cells (parts.find, parts.inventory, supplier.brief, rfq.pack, quote.compare, crm.dump, crm.people, contact.policy, state.store) and replicated Agent-Results ledgers while strictly enforcing personal-signature locks.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Multi-Region Supplier Network Building & Governance

Turns ad-hoc vendor hunting into a permanent, searchable, multi-region supplier network backed by CE-Net capability cells, replicated `Agent-Results/` supplier ledgers, bilingual EN/ZH RFQ packs, apples-to-apples quote comparison, and strict personal-signature locks.

## When to Activate

- Building a reusable supplier roster for any hardware product, client build, workshop, or spare-parts line
- Consolidating scattered vendor links, factory quotes, and local shop contacts into one replicated ledger
- Preparing bilingual English/Chinese RFQ bundles (`supplier.brief` / `rfq.pack`) or normalizing multi-currency quotes (`quote.compare`)
- Auditing single-source supply chain risk and adding `Primary + Alt 1 + Alt 2` multi-region backup vendors

## Real CE-Net Supplier, RFQ & CRM Capabilities

Discover existing supplier data and cells across the mesh first:

```bash
# 1. Search existing suppliers, quotes, and CRM history mesh-wide
ce-find "supplier"
ce-find "parts.inventory"

# 2. Evidence-backed supplier registry & part-to-supplier reference graph
~/dev/ce-parts-find/bin/find suppliers
parts-inventory link "stock.part:<tenant>:<part>" "party.supplier:<tenant>:<slug>" --rel supplied_by
parts-inventory links "stock.part:<tenant>:<part>"
ce cell call parts.local HealthOp 'null' --on <node>            # certified local 3D-print/CNC partner mesh

# 3. Document-only bilingual RFQ generation & quote comparison (sends NOTHING externally)
ce cell call supplier.brief Run '<part-brief-json>' --on <node>
ce cell call rfq.pack Run '<rfq-pack-json>' --on <node>         # EN + Chinese RFQ, quote CSV, PII-stripped HTML
ce cell call quote.compare Run '<quotes-json>' --on <node>      # USD/CNY/EUR FX, NRE amortized, landed matrix

# 4. Append-only vendor interaction memory & typed contact views (backed by state.store)
crm-dump note --person "supplier:<slug>" --text "<verified note>" --source journal
crm-people get "<slug>"
crm-people timeline "<slug>"
crm-people promises "<slug>"
ce cell call crm.calls List '{}' --on <node>
```

**Do-Not-Contact & Policy Gate (`contact.policy`):** Before drafting any outreach to a vendor or person, check existing `contact.policy` rules, `DO-NOT-CONTACT` / withdrawn lists, channel preferences, and regional holds so a restricted or opted-out party is never contacted.

## Canonical Supplier Profile Schema

Store canonical supplier ledgers in `$HOME/ce-files/Agent-Results/Suppliers/` (e.g., `Supplier-Network-Ledger.json` + `Supplier-Network-Directory.md`, automatically replicated across all mesh nodes) and mirror typed entities into scoped `state.store` / `parts.inventory` (`ops.graph`).

Every supplier record MUST conform to this schema:

```json
{
  "supplier_id": "party.supplier:internal:sz-vmount-oem-01",
  "name": "Example Shenzhen Power Co.",
  "native_name_zh": "示例电源科技有限公司",
  "tier": "factory_direct",
  "region": "CN-GD",
  "city": "Shenzhen (Bao'an)",
  "local_pickup_radius_km": 25,
  "capabilities": ["mini_vmount_99wh", "vlock_5pin_plate", "bms_pack"],
  "moq": 50,
  "proto_unit_price_usd": 38.0,
  "volume_250_unit_price_usd": 24.5,
  "currency": "USD",
  "lead_time_days": { "sample": 5, "production": 18 },
  "incoterms": "EXW Shenzhen",
  "certifications": [
    { "standard": "UN38.3", "status": "verified_doc", "evidence_ref": "doc:un383-cert-sha256" },
    { "standard": "ISO9001", "status": "claimed", "evidence_ref": null }
  ],
  "verified_storefront_urls": [
    "https://www.alibaba.com/product-detail/example-verified-listing.html"
  ],
  "evidence_sha256": "<sha256-of-fetched-page>",
  "redundancy_role": "primary",
  "paired_alternatives": [
    "party.supplier:internal:us-bh-vmount-02",
    "party.supplier:internal:eu-dist-power-03"
  ],
  "last_verified_utc": "2026-12-29T00:00:00Z",
  "contact_policy_status": "owner_approval_required",
  "notes": "Confirmed 5-pin BP contacts; supports DDP air quote on request."
}
```

Allowed values:
- `tier`: `local_walkin` | `regional_shop` | `factory_direct` | `authorized_distributor` | `quick_proto_retail`
- `redundancy_role`: `primary` | `alt_1` | `alt_2`
- `contact_policy_status`: `approved_for_draft` | `owner_approval_required` | `do_not_contact` | `on_hold`
- `certifications[].status`: `verified_doc` (certificate PDF/ID inspected) | `claimed` (listing text only — never treat as certified without document proof)

## Core Workflow (5-Step Network Build Loop)

### Step 1 — Cover All 4 Supply Tiers Per Commodity
For every recurring hardware category (batteries/power, enclosures/cases, PCBs/PCBA, sheet metal/CNC, displays/MCUs, connectors/harnesses, optics/fasteners), populate vendors across four complementary tiers:
1. **Local Walk-In / Regional Shops:** Same-day counter pickup and rapid local laser/CNC/3D-print partners (Sweden/EU, US metro hubs, Shenzhen Huaqiangbei/Bao'an/Longhua, and `parts.local` nodes).
2. **Shenzhen / Ningbo / Dongguan Direct Factories:** Volume OEM economics, custom flat faceplates (`JLCCNC`), injection cases (Ningbo), harnesses, and power modules (`1688`, `Alibaba`, `Made-in-China`).
3. **Authorized Global Distributors:** Guaranteed authenticity, downloadable STEP/PDF datasheets, and overnight shipping (`LCSC`, `DigiKey`, `Mouser`, `Farnell`, `RS Components`, `TME`, `Elfa Distrelec`).
4. **Quick-Proto Retail / Marketplace Fallbacks:** Emergency 24–72h replacement stock (`eBay`, `B&H`, `Harbor Freight`, `Waveshare`, `Seeed Studio`, `AliExpress`).

### Step 2 — Verify Storefronts & Evidence Before Admission
- Validate every storefront and listing URL with `ce-parts-find --validate-url` (strict public `https://` via `browser-blood-core`).
- Record a fetched page or visual `ce-open` verification timestamp (`last_verified_utc`) and SHA-256 hash.
- Never promote a vendor to `verified` from a bare search snippet or third-party aggregator. Flag rows older than 90 days as `REVERIFY` before reusing them on a new build.

### Step 3 — Enforce 3-Deep Redundancy (`Primary + Alt 1 + Alt 2`)
- Every active subsystem must link three independent suppliers in `paired_alternatives` spanning at least two channels (e.g., 1 factory direct + 1 authorized distributor + 1 local/retail backup).
- Cross-link every part in `parts.inventory` (`parts-inventory link <part-id> <supplier-id> --rel supplied_by`) so `ops.graph` answers *"Which builds break if supplier X slips?"* in one query.

### Step 4 — Generate Clean Bilingual RFQs & Landed Quote Matrices Offline
- Use `supplier.brief` and `rfq.pack` to generate structured EN + Simplified Chinese RFQ packages (`pcba`, `pcb`, `cnc`, `sheet_metal`, `injection_mold`, `3d_print`, `cable`, `packaging`). Verify `missing: []` and `ready: true` in `rfq.pack` output before staging.
- Feed every received quote (structured JSON or pasted EN/ZH text in USD, CNY, or EUR) into `quote.compare` with explicit `quantities`, `freight_per_unit`, and `duty_pct` so unit price, amortized NRE, MOQ pass/fail, and lead time are compared honestly on one landed-USD matrix.

### Step 5 — Enforce Personal-Signature Locks & Privacy Hygiene
- **Zero autonomous outreach:** `rfq.pack` and `supplier.brief` are strictly document-only. **NEVER** send external RFQ emails, Alibaba/1688/WeChat messages, or vendor DMs without explicit owner approval (or passkey clearance via `screen.show`).
- **Zero autonomous purchasing or legal commitments:** **NEVER** execute payments, place binding POs, accept supplier contracts/NDAs, or add payment methods autonomously.
- **Keep vendor internals private:** Never leak internal factory names, unit BOM costs, bank details, or private supplier contacts into client-facing emails, public repositories, or public Trana spaces.
- Stage ready-to-review RFQ packets and quote matrices in `$HOME/ce-files/Agent-Results/Suppliers/` with a clear approval summary for the owner.

## Anti-Patterns

- **Inventing or rubber-stamping suppliers:** Adding vendors without live verified `https://` storefront URLs, fetched provenance, and explicit `claimed` vs. `verified_doc` certification flags.
- **Single-source dependency:** Relying on one factory or distributor without `Alt 1` and `Alt 2` drop-in alternatives across regions.
- **Apples-to-oranges quote comparison:** Comparing EXW RMB unit prices against DDP USD prices without normalizing FX, amortized NRE/tooling, freight, duty, and MOQ via `quote.compare`.
- **Unapproved external vendor sends or orders:** Sending RFQs, clicking checkout, committing funds, or signing NDAs without explicit owner approval and passkey clearance.
- **Ignoring `contact.policy`:** Drafting or queueing outreach to a vendor marked `do_not_contact`, `withdrawn`, or `on_hold`.
- **Leaking supplier secrets:** Putting vendor logins, private emails, wire instructions, or internal factory pricing into public repos or client correspondence.

## Verification Checklist

- [ ] Searched `ce-find "supplier"` and existing `Agent-Results/Suppliers/` ledgers before adding duplicate rows
- [ ] Every supplier record includes complete schema fields (`tier`, `region`, `city`, `capabilities`, `moq`, proto/250u prices, lead time, `certifications`, `verified_storefront_urls`, `redundancy_role`, `last_verified_utc`, `contact_policy_status`)
- [ ] Every URL validated via `ce-parts-find --validate-url` (`0` fabricated URLs, `0` CAPTCHA bypasses)
- [ ] Critical categories have `Primary + Alt 1 + Alt 2` multi-region redundancy linked in `parts.inventory`
- [ ] Bilingual RFQ packs checked (`ready: true` in `rfq.pack`) and multi-currency quotes normalized via `quote.compare`
- [ ] Checked `contact.policy` and honored all 4 personal-signature locks (`0` unapproved external sends, POs, payouts, or contracts)
