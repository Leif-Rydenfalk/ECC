---
name: client-comms-and-sales
description: Mandatory workflow before drafting, updating, or sending ANY client email or message. Pulls complete verbatim email history via ce-client-thread, runs mandatory multi-pass humanization via ce://humanizer (ce-humanize + human-email-craft), packages strongest visuals under Gmail's 25 MB limit, builds control-ready ce:// preview UIs, honors passkey locks, and includes instant workspace mail recovery.
license: MIT
metadata:
  version: 1.3.0
  origin: ECC-ce-net
---

# Client Comms, Full-Thread Context, Read-Only Inbox Triage & Sales Execution

Ensures every client reply and sales brief is grounded in internal Trana/memory pre-flight context and complete chronological email history, triages read-only mail caches for client/supplier/billing alerts, passes mandatory capability-gated humanization via `ce://humanizer` (`ce-humanize`), pairs with `<15 MB` email-ready visuals, ships control-ready preview UIs, and strictly honors all passkey locks and active HOLDs.

## When to Activate

- Drafting, updating, reviewing, or preparing any email, quote, or proposal to a client, prospect, supplier, or partner
- Running daily or watchdog read-only inbox triage for urgent replies, supplier quotes, delivery-delay notices, vendor bills, or tax/government notices
- Auditing outbound drafts or preview HTML for AI slop, em-dashes, loopback URL leaks, attachment ceilings, missing UI control buttons, or client-PII leakage
- Preparing client-facing visual/video showcase packages or recovering workspace mail credentials (`fix-mail` / `mail.imap-reader` / `ce-key`)

## Core Workflow

### 0. Pre-Flight Context & Read-Only Inbox Triage
Before drafting or triaging, load internal team context and scan mail caches strictly read-only:
1. **Read internal Trana & mesh memory first:** Inspect internal `ce://trana` (`group:foreman-feed`, internal space only, never public) and run `ce-memory brief` / `ce-memory recall` to pick up active holds, accounting deadlines, or fleet changes.
2. **Read-only SQLite inbox scan:** Query local mail caches exclusively with URI `?mode=ro` (never mutate mail DBs) to catch:
   - Unread client or supplier/EMS replies (for example, prototype quotes or design clarifications)
   - `Delivery Status Notification` bounces/delays (separate non-critical vendor outreach from active client threads)
   - Unpaid/failed vendor bills and tax/government notices -> cross-link immediately with the accounting bot (`ce-bot/accountant`).

### 1. Pull Complete Verbatim Thread First (Mandatory)
Run `ce-client-thread` on the mail hub before writing a single word:
```bash
ce-client-thread "client@domain.com" --last 8
```
Verify: (a) exact latest email date & sender (never miss a same-day check-in), (b) active `Subject` and `In-Reply-To` `Message-ID`, (c) every named teammate, price, milestone, and promise already agreed, and (d) the sender's natural warm/direct tone in that thread.

### 2. Package the Strongest Visuals Email-Ready (<25 MB Total)
If the hero showcase video exceeds Gmail's 25 MB attachment limit, immediately transcode a crisp 1080p MP4 (~12-15 MB) + extract 6 full-res `1920x1080` hero stills into `$HOME/ce-files/Agent-Results/<Client>-Package/`:
```bash
ffmpeg -y -i hero.mp4 -c:v libx264 -preset medium -crf 24 -maxrate 2200k -bufsize 4400k \
  -pix_fmt yuv420p -movflags +faststart -an hero-1080p-email.mp4
```
Visually inspect extracted frames before attaching.

### 3. Write Confident, Truthful Copy & Run Mandatory `ce://humanizer` Pre-Stage Pass
- Lead with the strongest visuals and deliverables the client specifically asked to see, in short plain prose rather than bullet-list filename dumps.
- Pick up naturally from the exact latest exchange and keep boundaries warm and clear.
- Sell our team's ability and momentum confidently without exposing internal bug counts, raw engineering dirt, or internal supplier names/costs.
- Stay 100% truthful: never fabricate false readiness claims and never bypass `screen.show` / `pause:lift:*` passkey locks.
- **Mandatory Pre-Stage Humanization (`skill: human-email-craft` + `humanizer`):** Before staging ANY client draft or preview page, run the 4-pass humanization protocol via **`ce-humanize`** (`cell:email.humanizer@1.0.0`, `ce://humanizer`, `ExternalSend` hard-denied), `slop-check`, and `business.reply-check`:
  ```bash
  ce-humanize check <draft.txt>
  "$HOME/dev/agent-tools-index/bin/slop-check" <draft.txt>
  ce cell call business.reply-check Check '{"draft":"<draft-text>","max_chars":1400}'
  ce-open ce://humanizer
  ```
  Iterate until `human_pct >= 90%`, `0` `slop-check` findings, `0` em-dashes, `100%` locked-fact preservation, and a clean Facts/Context/Consequences review.

### 4. Fail-Closed Pre-Flight Gate, Pure `ce://`, Control Buttons & Passkey Staging
Before staging any draft or preview page, enforce all five fail-closed invariants:
- **HOLD & Passkey Lock Isolation:** If an active `pause:lift:*` hold or `ExternalSend`/`Pay`/`SignLegal` lock applies, stage draft-only (`0` replies, `0` CAD/BOM files, `0` external sends) and submit an approval card at primary `ce://approve` (with `https://apps.ce-net.com/approve` only as mobile/external fallback).
- **Pure `ce://` Zero-Loopback Gate:** Audit both the email body and any HTML preview card (`grep -nE 'localhost:[0-9]+|:[0-9]{4}/ce/'`) so every mesh deliverable link uses pure `ce://<app>` (never local loopback proxy URLs or GitHub-only links for private deliverables).
- **Mandatory Top-Bar Control Buttons:** Every `ce://` operational UI and client preview card MUST include real control buttons at the top (including Passkey Pause-Lift links to primary `ce://approve` with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export/Copy, and Refresh; never dead read-only dashboards, and never bypassing passkeys).
- **Public-Export PII Redaction:** Before reusing any material in public decks, case studies, or shared logs, strip client names, personal/org tax IDs, VAT numbers, emails, and contract rates fail-closed (without mangling OEM part codes).
- **Stage Preview & Mail Recovery:** Write `$HOME/ce-files/Agent-Results/<Client>-Ready-To-Send.html` (replicated to `ce://agent-results/`) with top-bar control buttons, copy button, `mailto:` link, embedded previews, and passkey approval link.
- **If mailbox auth fails (`AUTHENTICATIONFAILED`):** check `fix-mail --status`. If Google says *"The setting that you are looking for is not available for your account"* on `/apppasswords`, switch to the workspace profile (`/u/1/apppasswords`) and enable 2-Step Verification first. Apply via `$HOME/.local/bin/mail-password-set` (0600) -> `fix-mail --store` (`keys`) -> `ce-key set/seal` -> `ce-door enable mail.imap-reader` -> restart `mail.imap-reader` across mail nodes -> verify `logged_in: true`. Immediately scrub any pasted password from local logs.

## Anti-Patterns

- Drafting from a stale summary or replying to an older thread when the client already wrote again
- Staging or sending a client draft without passing the `ce-humanize` / `ce://humanizer` 4-pass check (`human_pct >= 90%`, `0` slop flags, `0` em-dashes)
- Opening mail SQLite caches read-write or leaking verbatim private correspondence/PII into shared logs
- Leaking local loopback proxy URLs in client drafts or preview HTML cards instead of pure `ce://<app>` links
- Shipping a dead read-only `ce://` staging/client/supplier dashboard without top-bar control buttons (primary `ce://approve` Passkey Pause-Lift with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export, Refresh)
- Dumping internal engineering caveats, bullet-list filename walls, or apologetic disclaimers into client sales copy
- Fabricating false "100% ready to order" claims when critical boards/hardware are still unverified
- Settling for weak fallback renders instead of compressing the hero video to `<15 MB`
- Bypassing a passkey lock (`pause:lift:*`, `ExternalSend`, `Pay`, `SignLegal`) or printing/logging a mail password

## Verification Checklist

- [ ] Read internal `ce://trana` (`group:foreman-feed`, never public) + `ce-memory` brief before triage/drafting
- [ ] Scanned mail caches strictly read-only (`?mode=ro`) and cross-linked billing/VAT alerts with accounting
- [ ] Pulled full chronological Inbox + Sent history via `ce-client-thread` and matched latest `Subject`/`In-Reply-To`
- [ ] Completed mandatory `ce://humanizer` / `ce-humanize` + `slop-check` + `business.reply-check` 4-pass check (`human_pct >= 90%`, `0` slop, `0` em-dashes, `100%` facts preserved)
- [ ] Packaged best hero video (`<15 MB`) + visually verified `1080p` hero stills under `25 MiB` total
- [ ] Audited draft + preview HTML for `0` loopback URL leaks and `0` private PII/supplier leaks
- [ ] Verified staged `ce://` operational/preview UI includes real top-bar control buttons (primary `ce://approve` Passkey Pause-Lift with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export/Copy, Refresh)
- [ ] Passkey locks & active `HOLD` flags honored (`0` unapproved external sends); HTML preview staged in `Agent-Results/`
- [ ] Zero temporary `/tmp` mail dumps or plaintext secrets left on disk
