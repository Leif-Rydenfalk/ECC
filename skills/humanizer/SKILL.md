---
name: humanizer
description: Mandatory multi-pass prose humanization and Facts-Context-Consequences review for ALL AI providers, autonomous ce-bots, and Foreman lanes using ce://humanizer (ce-humanize, Pure Blood cell:email.humanizer@1.0.0), local neural Verity scoring, slop-check, and business.reply-check while preserving facts, sender voice, and ExternalSend passkey locks.
license: MIT
metadata:
  version: 2.0.0
  origin: ECC-ce-net
---

# Humanizer (Universal Multi-Provider & Bot Standard)

Ensures every human-facing email, reply, message, translation, and post drafted by ANY AI provider (`agy`, `claude`, `codex`, `pi`, `opencode`), autonomous `ce-bot`, or Foreman lane reads like natural, specific human writing while preserving exact facts, sender cadence, and strict `ExternalSend` passkey locks.

> Supersedes the October 7, 2026 ChatGPT/Codex-only scope: as of December 29, 2026, capability-gated multi-pass humanization via `ce://humanizer` and `ce-humanize` is mandatory across **every** provider, agent, bot, and mesh node. For the complete email-specific 4-pass protocol and staging workflow, pair this skill with `human-email-craft`.

## When to Activate

- Before drafting, rewriting, translating, or staging ANY words addressed to a human (emails, client/supplier replies, partner chats, posts, or announcements)
- Whenever an autonomous `ce-bot` or Foreman lane prepares a human-facing draft or owner digest
- Before publishing any public or semi-public post where misunderstandings, unintended commitments, or tone mismatches carry real consequences
- Whenever `slop-check`, `business.reply-check`, or `ce-humanize` flags mechanical prose, em-dashes, or low human-likeness scores

## Core Workflow

### Step 1: Think Before Acting

Before writing a single line, verify:
1. **Recipient & thread:** Pull the latest chronological conversation (`ce-client-thread` for email, or the active internal thread) and reconcile recent sent messages so you never duplicate contact or miss a new reply.
2. **Purpose & authorization:** Confirm the exact task goal, active `pause:lift:*` holds, and required passkey locks (`ExternalSend`, `Pay`, `SignLegal`, `PermanentDelete`). This skill grants **zero** new authority to contact anyone, spend money, or promise delivery.
3. **Ground truth:** Verify every name, date, price, quantity, link, and delivery statement against primary sources. Resolve material uncertainty before making a promise; keep honest uncertainty visible rather than guessing.

### Step 2: Run Capability-Gated Multi-Pass Checking (`ce://humanizer` & `ce-humanize`)

Apply humanization to your own draft automatically without asking the operator to rewrite it for you. Use the least-privilege `cell:email.humanizer@1.0.0` capability surface (`email.humanizer:health`, `email.humanizer:check`, `email.humanizer:rewrite`, `email.humanizer:audit`, `email.humanizer:approve_draft`; `ExternalSend`, `mail.send`, `Pay`, `SignLegal`, and `PermanentDelete` are **hard-denied** fail-closed, and audits store BLAKE3-256 CIDs and numeric scores only with zero raw PII):

```bash
# 1. Capability-gated multi-signal check (Pure Blood core + Verity neural ensemble)
ce-humanize check <draft-file>

# 2. Deterministic zero-LLM slop & em-dash scan (0 findings target)
"$HOME/dev/agent-tools-index/bin/slop-check" <draft-file>

# 3. Typed reply advisor over capability door (length, lists, jargon, language)
ce cell call business.reply-check Check '{"draft":"<draft-text>","max_chars":1400}'

# 4. Inspect or iterate interactively via pure ce:// protocol (never loopback URLs)
ce-open ce://humanizer
```

If available locally, also consult the existing `no-ai-slop` rubric (`$HOME/.claude/skills/no-ai-slop/SKILL.md` and `eval.md`) alongside `slop-check`. A clean automated scan alone never substitutes for reading the complete message as the recipient.

### Step 3: Edit with Restraint & Preserve Voice

- **Smallest useful edit:** Keep the sender's actual point, vocabulary, technical precision, and natural rhythm.
- **Concrete ordinary language:** Replace generic openers, inflated transitions, em-dash crutches, and bullet-list dumps with direct plain prose.
- **Zero fabrication:** Never invent personal experiences, fake emotions, customer interest, or unsupported claims just to sound human. Never claim a human wrote the text or claim to evade AI detectors.
- **Iterative threshold:** For outbound emails, iterate until `ce-humanize` reports `human_pct >= 90%`, `0` `slop-check` findings, `0` em-dashes, and `100%` locked-fact preservation (`human-email-craft` 4-pass protocol).

### Step 4: Facts, Context & Consequences Review

Before finalizing ANY draft or post, run all three checks and record a brief conclusion in the internal task record (keeping private editorial notes strictly out of the outgoing message):

1. **Facts:** Cross-check every claim, name, date, amount, availability, and delivery promise against live sources. Separate verified facts from assumptions; never pad with unverified details.
2. **Context:** Confirm the latest thread state, audience relationship, tone match, prior commitments, and authorization status. Ensure the action has not already been completed by another lane.
3. **Consequences:** Evaluate what the recipient could reasonably understand, rely on, or do next. Check for unintended commitments, misleading expectations, private/internal leaks, or duplicate outreach.
4. **Scenario Playthrough (for posts & high-stakes messages):** Mentally test how the intended audience, an unfamiliar reader, a skeptical reader, and anyone mentioned might react (positive reply, silence, misunderstanding, disagreement, evidence requests, or out-of-context forwarding). Revise any claim or promise that fails this test.

### Step 5: Stage Cleanly & Respect Passkey Locks

- Use only pure `ce://<app>` references (`ce://humanizer`, `ce://approve`, `ce://foreman`, `ce://trana`, `ce://agent-results`) and zero loopback URLs.
- Keep exact staged/sent text and verification receipts in the owning task record.
- Never transmit externally without passing the applicable personal-signature passkey lock via primary `ce://approve` (with `https://apps.ce-net.com/approve` only as mobile/external fallback).

## Anti-Patterns

- Treating humanization as optional or restricting it only to one model provider instead of enforcing it across all providers and `ce-bot` agents
- Relying solely on an automated score without reading the full draft as the actual recipient
- Over-rewriting until exact numbers, dates, technical caveats, or sender voice are lost
- Inventing personal stories, emotions, or fake readiness claims to sound conversational
- Leaving internal review notes, editorial commentary, loopback URLs, or private supplier/cost details inside outgoing copy
- Treating a passing `approve_draft` check as authorization to bypass `ExternalSend` or `pause:lift:*` passkey locks

## Verification Checklist

- [ ] Verified latest thread state, recipient, authorization, and active holds before drafting
- [ ] Ran `ce-humanize check`, `slop-check`, and `business.reply-check` across the draft (`ExternalSend` hard-denied)
- [ ] Reached `human_pct >= 90%`, `0` `slop-check` findings, `0` em-dashes, and `100%` locked-fact preservation on outbound emails
- [ ] Completed the Facts, Context & Consequences review (plus scenario playthrough for posts/high-stakes sends)
- [ ] Confirmed `0` fabricated claims, `0` internal review notes or loopback URLs in outgoing text, and `0` unapproved external sends
- [ ] Recorded brief review outcome and exact staged text/receipt in the internal task record
