---
name: client-comms-and-sales
description: Mandatory workflow before drafting, updating, or sending ANY client email or message. Pulls the complete verbatim email history via ce-client-thread, packages the strongest visuals under Gmail's 25 MB limit, writes confident sales-forward copy in Leif's voice without self-sabotage or false claims, honors passkey locks, and includes instant leif@rydenfalk.com mail recovery.
license: MIT
metadata:
  version: 1.1.0
  origin: ECC-ce-net
---

# Client Comms, Full-Thread Context & Sales Execution

Ensures every client reply is grounded in the complete chronological conversation, pairs with the highest-impact email-ready visuals, sells our engineering capability confidently without lies or self-sabotage, and respects all passkey locks.

## When to Activate

- Drafting, updating, reviewing, or preparing any email or message to a client, prospect, or partner
- Preparing client-facing visual/video showcase packages
- Recovering `leif@rydenfalk.com` IMAP/SMTP credentials (`fix-mail` / `mail.imap-reader` / `ce-key`)

## Core Workflow

### 1. Pull Complete Verbatim Thread First (Mandatory)
Run `ce-client-thread` on the mail hub before writing a single word:
```bash
ce-client-thread "client@domain.com" --last 8
```
Verify: (a) exact latest email date & sender (never miss a same-day check-in), (b) active `Subject` and `In-Reply-To` `Message-ID`, (c) every named teammate, price, milestone, and promise already agreed, and (d) Leif's natural warm/direct tone in that thread.

### 2. Package the Strongest Visuals Email-Ready (<25 MB Total)
If the hero showcase video exceeds Gmail's 25 MB attachment limit, immediately transcode a crisp 1080p MP4 (~12–15 MB) + extract 6 full-res `1920x1080` hero stills into `Agent-Results/<Client>-Package/`:
```bash
ffmpeg -y -i hero.mp4 -c:v libx264 -preset medium -crf 24 -maxrate 2200k -bufsize 4400k \
  -pix_fmt yuv420p -movflags +faststart -an hero-1080p-email.mp4
```
Visually inspect extracted frames before attaching.

### 3. Write Confident, Truthful, Sales-Forward Copy
- Lead with the strongest visuals and deliverables the client specifically asked to see
- Pick up naturally from the exact latest exchange and keep boundaries warm and clear
- Sell our team's ability and momentum confidently without exposing internal bug counts, raw engineering dirt, or internal supplier names/costs
- Stay 100% truthful: never fabricate false readiness claims and never bypass `screen.show` / `pause:lift:*` passkey locks

### 4. Stage One-Click Preview & Instant Mail Recovery
- Write `~/Desktop/Agent-Results/<Client>-Ready-To-Send.html` (replicated to `ce://agent-results/`) with copy button, `mailto:` link, embedded previews, and passkey approval link, then open on Mac.
- **If `leif@rydenfalk.com` auth fails (`AUTHENTICATIONFAILED`):** check `fix-mail --status`. If Google says *"The setting that you are looking for is not available for your account"* on `/apppasswords`, switch top-right profile to `leif@rydenfalk.com` (`/u/1/apppasswords`) and enable 2-Step Verification first. Apply via `~/.local/bin/mail-password-set` (0600) -> `fix-mail --store` (`keys`) -> `ce-key set/seal` (`MAIL_RYDENFALK_PASS`, `MAIL_RYDENFALK_ENV_B64`) -> `ce-door enable mail.imap-reader` -> restart `mail.imap-reader` across mail nodes -> verify `logged_in: true`. Immediately scrub any pasted password from local logs.

## Anti-Patterns

- Drafting from a stale summary or replying to an older thread when the client already wrote again
- Dumping internal engineering caveats or apologetic disclaimers into client sales copy
- Fabricating false "100% ready to order" claims when critical boards/hardware are still unverified
- Settling for weak fallback renders instead of compressing the hero video to `<15 MB`
- Bypassing a passkey lock (`pause:lift:*`) or printing/logging a mail password

## Verification Checklist

- [ ] Pulled full chronological Inbox + Sent history via `ce-client-thread` and matched latest `Subject`/`In-Reply-To`
- [ ] Packaged best hero video (`<15 MB`) + visually verified `1080p` hero stills under 25 MB total
- [ ] Copy is warm, confident, truthful, matches Leif's voice, and leaks zero internal supplier names or raw bugs
- [ ] Passkey locks honored; HTML preview card staged in `Agent-Results/` and synced to `ce://agent-results/`
- [ ] Zero temporary `/tmp` mail dumps or plaintext secrets left on disk
