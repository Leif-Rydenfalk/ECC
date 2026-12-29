---
name: human-email-craft
description: End-to-end human-grade email drafting and capability-gated verification workflow using ce://humanizer (ce-humanize, Pure Blood cell:email.humanizer@1.0.0 + local neural Verity ensemble + slop-check + business.reply-check), full-thread voice calibration, the 4-pass humanization protocol, mandatory ce:// top-bar control buttons, and strict ExternalSend passkey locks.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Human Email Craft & Capability-Gated Verification

Produces natural, concise, fact-locked human emails across every AI provider, autonomous `ce-bot`, and Foreman lane by combining full-thread voice calibration with capability-gated multi-pass verification via `ce://humanizer` and `ce-humanize`, while strictly enforcing personal-signature passkey locks.

## When to Activate

- Drafting, revising, translating, or staging ANY email or message to a client, prospect, supplier, partner, investor, or external stakeholder
- Reviewing an autonomous bot or agent draft before staging an HTML preview or approval card
- Auditing why an outbound reply sounds robotic, templated, over-formatted, or scores low on neural human-likeness checks
- Building or upgrading a `ce://` email staging, approval, or supplier/client operational UI

## Core Workflow

### Step 1: Thread & Voice Calibration (Before Writing a Word)

Never draft from a summary or an older thread. Gather complete live context first:

```bash
# 1. Load internal mesh memory and active holds (never public spaces)
ce-memory recall "<client-or-topic>" --hops 2

# 2. Pull complete chronological Inbox + Sent history
ce-client-thread "<recipient@domain.com>" --last 8
```

Extract four calibration anchors directly from the real thread:
1. **Latest message & headers:** Exact latest date, sender, active `Subject`, and `In-Reply-To` `Message-ID` so you never miss a same-day check-in.
2. **Sender's real cadence:** Study the sender's actual sent replies in the thread (sentence length, greeting/sign-off style, contractions, plain prose vs. lists). Prefer short, plain prose paragraphs over bulleted spec walls in human replies.
3. **Locked facts:** Record every exact name, number, date, price, part code, URL, and agreed milestone that MUST survive all rewrite passes unchanged.
4. **Active holds & locks:** Check for active `pause:lift:*` holds and `ExternalSend`/`Pay`/`SignLegal` locks.

### Step 2: Capability-Gated Verification Stack (`ce://humanizer` & `ce-humanize`)

All providers and bots verify drafts through the capability-gated humanizer stack:
- **Pure Blood Core (`cell:email.humanizer@1.0.0`, UI: `ce://humanizer`):** Enforces least-privilege capability tokens, deterministic checks, audit receipts, and fail-closed `ExternalSend` denial.
- **Local Neural Verity Ensemble (`cell:ai.detect`):** Scores human-likeness (`human_pct`) and checks locked-fact preservation (`missing == []`).
- **Deterministic Slop Scanner (`slop-check`):** Flags banned AI words, em-dashes, chatbot residue, colon reveals, binary contrasts, and summary-recap endings.
- **Reply Advisor (`cell:business.reply-check`):** Checks draft length, list overuse, internal jargon/Foreman leaks, and mixed-language drift.

**Least-Privilege Capability Matrix (`cell:email.humanizer@1.0.0`, default-deny `403 capability_denied`):**

| Capability | Typed Op | Permitted Action & Side Effects |
|---|---|---|
| `email.humanizer:health` | `HealthOp` | Service liveness, Blood core version, and Verity reachability (read-only) |
| `email.humanizer:check` | `CheckDraft`, `MultiPassCheck` | Pure Blood slop/safety/craft + Verity neural scoring and pass deltas (read-only) |
| `email.humanizer:rewrite` | `RewriteDraft` | Local Verity T5 fact-locked prose naturalization + re-score (draft output only) |
| `email.humanizer:audit` | `AuditMetrics` | Sanitized audit metrics with BLAKE3-256 CIDs and numeric scores only (zero raw text/PII) |
| `email.humanizer:approve_draft` | `ApproveDraft` | Record sanitized human-review readiness receipt (staging only; NEVER sends) |
| **`ExternalSend` / `mail.send`** | **Hard-Denied** | **Blocked fail-closed alongside `Pay`, `SignLegal`, and `PermanentDelete`** |

Run the verification stack from CLI or inspect interactively via pure custom URI (`ce-open ce://humanizer`):

```bash
# Check human-likeness, slop, and locked facts on a staged draft
ce-humanize check <draft.txt>

# Run deterministic zero-LLM slop scan (target: 0 findings, 0 em-dashes)
"$HOME/dev/agent-tools-index/bin/slop-check" <draft.txt>

# Run typed business reply check over the capability door
ce cell call business.reply-check Check '{"draft":"<draft-text>","max_chars":1400}'

# Open the native capability-gated humanizer UI (pure ce:// only)
ce-open ce://humanizer
```

### Step 3: Execute the 4-Pass Humanization Protocol

Run every pass in order on your own draft before asking the operator to review or approve:

1. **Pass 0 (Baseline):**
   - Capture raw draft text alongside locked facts (names, dates, prices, specs, links).
   - Run `ce-humanize check` and `slop-check` to record baseline `human_pct`, slop count, and em-dash count.
2. **Pass 1 (Slop, Formatting & Em-Dash Purge):**
   - Remove every em-dash and double-hyphen crutch; use periods, commas, or parentheses.
   - Replace bullet-list filename dumps and spec walls in casual replies with 2 to 4 crisp, plain sentences.
   - Cut throat-clearing openers (`just wanted to`, `circling back`), corporate buzzwords (`seamless`, `leverage`, `robust`, `streamline`, `delve`), chatbot residue (`I hope this helps`, `let me know if`), and summary-recap closings.
3. **Pass 2 (Sender-Voice Naturalization):**
   - Rewrite using the sender's real cadence from Step 1: plain everyday words, natural contractions, varied sentence rhythm, warm and direct tone.
   - Make the smallest edit that sounds genuinely written by the sender. Preserve exact technical accuracy and honest uncertainty.
4. **Pass 3 (Neural AI-Score Hillclimb):**
   - Re-run `ce-humanize check`, `slop-check`, and `business.reply-check`.
   - Iterate targeted wording edits until **all four thresholds pass**:
     - `human_pct >= 90%` on the local neural Verity ensemble
     - `0` `slop-check` findings
     - `0` em-dashes
     - `100%` locked facts preserved (`missing == []`)
5. **Pass 4 (Facts, Context, Consequences + Privacy, Control-UI & Passkey Gate):**
   - **Facts:** Re-verify every date, number, price, attachment size, and delivery statement against primary sources.
   - **Context:** Confirm recipient, active thread, prior commitments, and no duplicate reply already sent.
   - **Consequences:** Mentally walk through how the recipient, a skeptical reader, or a forwarded colleague will interpret the message; cut unintended promises or ambiguity.
   - **Privacy & Pure `ce://` Scan:** Verify `0` internal supplier names/costs, `0` internal bug counts or raw engineering dirt, `0` leaked credentials/PII, and `0` local loopback proxy URLs (use pure `ce://<app>` links only).
   - **Control-Ready Staging UI:** Stage the draft preview in `$HOME/ce-files/Agent-Results/<Client>-Ready-To-Send.html` (replicated to `ce://agent-results/`). Every `ce://` operational UI and staging page MUST include real control buttons at the top (including Passkey Pause-Lift links to primary `ce://approve` with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export/Copy, and Refresh; never dead read-only dashboards, and never bypassing passkeys).

### Step 4: Rollback & Passkey Lock Enforcement

- Keep the previous draft revision or `.bak` copy alongside any updated staging preview so an operator can revert in one step.
- Outbound transmission ALWAYS remains behind personal-signature passkey locks (`ExternalSend`, `Pay`, `SignLegal`, `PermanentDelete`) and any active `pause:lift:*` hold. If a hold is active, stage draft-only (`0` external sends) and link the primary pure `ce://` passkey approval card at `ce://approve` (with `https://apps.ce-net.com/approve` as mobile/external fallback).

## Anti-Patterns

- **Em-dash crutches:** peppering casual emails with em-dashes instead of normal commas and periods.
- **Bullet-list filename dumps:** pasting raw file lists or dense markdown bullet walls inside a conversational reply.
- **Corporate buzzwords & AI filler:** shipping words like `delve`, `seamless`, `leverage`, `facilitate`, `circling back`, `testament to`, or `at the end of the day`.
- **Chatbot residue:** leaving `I hope this helps`, `Great question`, `Certainly!`, or `Would you like me to...` in outgoing prose.
- **Apologetic self-sabotage:** undermining confidence with defensive disclaimers or dumping internal bug counts, raw engineering dirt, or internal supplier names and costs.
- **Fabricated humanity:** inventing fake personal anecdotes, emotions, urgency, or unverified readiness claims to sound human, or claiming to evade AI detectors.
- **Loopback URL leaks:** putting local proxy host-and-port URLs into emails, staging HTML, or links instead of pure custom `ce://<app>` URIs.
- **Dead read-only dashboards:** shipping a `ce://` operational or staging UI without real top-bar control buttons (Passkey Pause-Lift to `ce://approve` with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export, Refresh).
- **Passkey bypass:** sending external messages directly or lifting `pause:lift:*` holds without personal-signature passkey approval.

## Verification Checklist

- [ ] Loaded internal `ce-memory` context and pulled complete verbatim Inbox + Sent thread via `ce-client-thread`
- [ ] Matched latest `Subject`, `In-Reply-To`, active commitments, and sender's real prose cadence (short plain paragraphs, no raw filename bullet dumps)
- [ ] Ran the 4-pass protocol via `ce-humanize` (`cell:email.humanizer@1.0.0`), `slop-check`, and `business.reply-check` with least-privilege capabilities (`ExternalSend` hard-denied)
- [ ] Achieved `human_pct >= 90%`, `0` `slop-check` findings, `0` em-dashes, and `100%` locked-fact preservation
- [ ] Completed Facts, Context & Consequences review and verified `0` internal cost/bug/supplier leaks, `0` PII/secret leaks, and `0` loopback URL leaks (pure `ce://` only)
- [ ] Verified the staged `ce://` operational/preview UI includes real top-bar control buttons (primary `ce://approve` Passkey Pause-Lift with `https://apps.ce-net.com/approve` mobile/external fallback, Stage/Check, Export/Copy, Refresh)
- [ ] Honored all `ExternalSend` passkey locks and active `pause:lift:*` holds (`0` unapproved sends) and preserved rollback backup
