---
name: version-control-github-mesh-rollback
description: Mandatory default version-control, GitHub sync, distributed mesh replication, semantic versioning, CHANGELOG.md, and verified rollback workflow for ALL projects (especially flagship client and company repositories). Use on every meaningful code, CAD, skill, PCB, or UI change.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Mandatory Version Control, GitHub, Mesh Sync & Rollback Standard

Enforces clean Git history, GitHub remote backup, distributed 4-node mesh replication, explicit semantic versions (`vX.Y.Z`), `CHANGELOG.md`, and proven one-command rollback as the non-negotiable default across every project — especially flagship client and company repos.

## When to Activate

- Creating or modifying any project, repo, CAD assembly, PCB revision, Blood cell, Foreman UI, or ECC skill
- Preparing any milestone, client deliverable, or live `ce://` / Foreman deployment
- Auditing an existing workspace for uncommitted dirty work, unpushed commits, missing changelogs, or missing rollback targets

## Core Workflow

### 1. Clean Git History & Semantic Versioning (Every Milestone)
- Work on clean isolated branches/worktrees for parallel teammates; merge verified commits cleanly onto the project's canonical branch (never leave critical work stranded only in `/tmp` or untracked folders).
- Tag every verified milestone with an annotated semantic version tag (`vX.Y.Z`):
  ```bash
  git status -sb
  git add <verified-files>
  git commit -m "v0.4.0: concise summary of verified change and proof"
  git tag -a v0.4.0 -m "v0.4.0 — verified milestone summary"
  ```
- **Pre-push secret scan (mandatory):** Never commit or push API keys, tokens, `.env` files, or private client correspondence. Verify `git diff --cached` is 100% secret-free before committing.

### 2. Maintain `CHANGELOG.md` in Every Important Project
Append a structured entry to `CHANGELOG.md` on every tagged version:
```markdown
## [v0.4.0] - 2026-12-28
### Added / Changed / Fixed
- Concrete verified changes with artifact SHA-256 digests and test results
### Rollback Target
- Previous verified tag/commit: `v0.3.0` (`<git-sha>`)
- Exact rollback command: `git checkout v0.3.0` / `ce-door place <prev-wasm>`
```

### 3. Push to GitHub AND Replicate Across the Distributed Mesh
- Push verified commits and tags to the project's authorized GitHub remote (`origin`) so no single machine failure can ever lose history:
  ```bash
  git push origin HEAD --follow-tags
  ```
  *(If a remote repo has a pre-existing secret-scan blocker in an unrelated historical file, document the exact file/line, fix or isolate cleanly without bypassing security checks, and preserve a verified remote bundle/mirror across peer mesh nodes until GitHub push succeeds.)*
- Replicate built status reports, version manifests, and release summaries into `~/ce-files/Agent-Results/` (replicated across all fleet mesh nodes via `agent-results-sync.timer`) and host live on `ce://`.

### 4. Prove Rollback Before Declaring Any Release Live
Every deployable service, cell, web UI, PCB, or CAD release MUST prove rollback before closing:
1. Record the exact previous live version, commit SHA, and artifact SHA-256 digest (`rollback_target`).
2. Test reverting to `rollback_target` (e.g., `git apply -R` / `git checkout <prev-tag>` / restoring previous `.bak` Wasm or static dir) and verify the previous version passes health check.
3. Roll forward to the new verified version, verify health + user workflow on a second authorized device, and record both commit SHAs + digests in `CHANGELOG.md` and the Foreman feed win.

## Anti-Patterns

- Leaving hours of engineering work uncommitted or unpushed on a single laptop (especially a battery-powered laptop)
- Shipping changes with no version number, no `CHANGELOG.md`, and no recorded rollback target
- Using `--no-verify` or bypassing secret scanners to force a dirty push
- Overwriting a live binary/site in place without keeping a verified `.bak-<version>` rollback copy
- Claiming a rollback works without actually testing the reverse path

## Verification Checklist

- [ ] All verified work committed cleanly with descriptive message and zero secrets in diff
- [ ] `CHANGELOG.md` updated with semantic version (`vX.Y.Z`), proof digests, and explicit rollback target + command
- [ ] Annotated Git tag created and pushed to GitHub (`origin`) + replicated across peer mesh nodes
- [ ] Rollback procedure explicitly tested (revert -> verify -> roll forward -> verify)
- [ ] Live version, commit SHA, artifact digest, and rollback target recorded in Foreman feed receipt
