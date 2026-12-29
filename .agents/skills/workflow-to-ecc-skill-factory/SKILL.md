---
name: workflow-to-ecc-skill-factory
description: Convert any recurring workflow, sourcing playbook, supplier process, hardware pipeline, or CE-Net system operation into a production host-agnostic ECC SKILL.md, validate with ECC CI (validate-skills.js, validate-skill-host-compat.js --strict-checklist, validate-no-personal-paths.js) and place-check to 0 findings, install across all 6 skill surfaces on every mesh node, update CHANGELOG.md with a semver tag, and verify rollback.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Workflow-to-ECC-Skill Factory ("Skills for Everything")

Turns any repeatable engineering, sourcing, supplier, hardware, sales, or CE-Net system workflow into a permanent, cross-host, CI-validated ECC skill installed across every agent surface on every fleet node — so breakthroughs compound forever instead of dying inside a single chat session.

## When to Activate

- Completing any multi-step workflow, debugging runbook, sourcing loop, or system playbook that will be reused again
- Resolving avoidable operational friction that deserves a permanent reusable skill alongside a CLI fix
- Auditing or upgrading existing skills to pass strict ECC CI (`0` findings) and `place-check` (`0` findings)
- Rolling out new or updated skills consistently across all 6 agent surfaces and every mesh node

## Core Workflow (6-Stage Skill Factory)

### Stage 1 — Search First & Ground Every Command in Reality

Never duplicate an existing skill and never invent CLI flags or fictional tools:

```bash
# Check existing canonical skills and mesh catalogue first
ls "$HOME/dev/agent-tools-index/skills"
ce-find "<workflow-topic>"
tool-catalogue --find "<workflow-topic>"
```

- Inspect every CLI's real `--help`, `README.md`, and `cell.toml` before referencing it.
- Decide whether to extend an existing skill in-place or create a new directory `$HOME/dev/agent-tools-index/skills/<skill-name>/SKILL.md`.
- Naming rules: lowercase kebab-case (`a-z`, `0-9`, `-`), concise and descriptive, and **never** include reserved words (`claude` or `anthropic`) in frontmatter `name:`.

### Stage 2 — Author a 100% Host-Agnostic, Cross-Surface `SKILL.md`

Use this exact frontmatter layout so canonical `skills/` and Codex `.agents/skills/` copies pass every validator identically:

```yaml
---
name: <exact-directory-name>
description: Single-line inline summary of what the skill does and when to trigger it (no YAML block scalar).
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---
```

Mandatory structure and hygiene rules:
1. **Required headings (`validate-skill-host-compat.js --strict-checklist`):**
   - `# <Title>`
   - `## When to Activate`
   - `## Core Workflow` (step-by-step with real, copy-pasteable commands)
   - `## Anti-Patterns`
   - `## Verification Checklist` (concrete `- [ ]` gates)
2. **Inline YAML description:** Never use literal block scalars (`|` / `|-` / `|+`) on `description:`.
3. **Allowed Codex frontmatter keys only:** Keep top-level keys restricted to `name`, `description`, `license`, `metadata`, and optional `allowed-tools`.
4. **Line budget:** Stay cleanly under **500 lines** (ECC target is 500, hard cap 800).
5. **100% Host-Agnostic (`place-check` + `validate-no-personal-paths.js`):**
   - Zero hardcoded hostnames, node names, usernames, SSH user-host targets, or private/CGNAT/RFC1918 IP addresses.
   - Use `$HOME`, `~`, `$(pwd)`, and `<node>` / `<app>` placeholders everywhere.
   - Never place single-vendor session/skill/plugin/project/arguments env substitutions inside executable `bash`/`sh`/`zsh` code fences.

### Stage 3 — Mirror to ECC & Pass All 4 Validation Gates (`0` Findings)

Copy each new or updated skill into the ECC repository under BOTH `skills/<name>/SKILL.md` and `.agents/skills/<name>/SKILL.md`, then run all four validators until every gate prints **zero errors and zero warnings**:

```bash
cd "$HOME/dev/ECC"

# 1. Frontmatter, inline description, non-empty SKILL.md, reserved-word check
node scripts/ci/validate-skills.js --strict

# 2. Cross-host portability + strict CONTRIBUTING checklist (MUST be 0 findings on new skills!)
node scripts/ci/validate-skill-host-compat.js --strict-checklist

# 3. Zero personal absolute paths across docs/skills/commands
node scripts/ci/validate-no-personal-paths.js

# 4. Zero hardcoded machine names, IPs, SSH hosts, or remote paths
place-check list "$HOME/dev/agent-tools-index" | grep -E "<skill-name>" || echo "0 place-check findings"
```

Never weaken a validator, add a blanket allowlist entry, or pass `--no-verify` to hide a real finding.

### Stage 4 — Install Across All 6 Skill Surfaces on Every Mesh Node

After syncing `$HOME/dev/agent-tools-index` across all authorized mesh nodes, link each skill into all **6 agent skill surfaces** on **every node**:

```bash
SKILLS=(<skill-1> <skill-2>)
SURFACES=(
  "$HOME/.claude/skills"
  "$HOME/.gemini/skills"
  "$HOME/.codex/skills"
  "$HOME/.agents/skills"
  "$HOME/dev/.agents/skills"
  "$HOME/.config/opencode/skills"
)

for surface in "${SURFACES[@]}"; do
  mkdir -p "$surface"
  for s in "${SKILLS[@]}"; do
    ln -sfn "$HOME/dev/agent-tools-index/skills/$s" "$surface/$s"
  done
done

# Verify every surface resolves cleanly to a non-empty SKILL.md
for surface in "${SURFACES[@]}"; do
  for s in "${SKILLS[@]}"; do
    test -s "$surface/$s/SKILL.md" && echo "OK $surface/$s" || echo "FAIL $surface/$s"
  done
done
```

### Stage 5 — Clean Git Commit, `CHANGELOG.md`, Semver Tag & Verified Rollback

1. **Protect sibling work:** Run `git status -s` first and stage **only** your verified skill files and `CHANGELOG.md` (never `git add -A` when sibling agents have unrelated dirty files).
2. **Secret scan:** Inspect `git diff --cached` to guarantee zero credentials, tokens, private emails, or personal paths.
3. **Update `CHANGELOG.md`:** Add a dated release section listing all added/updated skills, exact ECC CI + `place-check` counts, previous commit SHA (`rollback_target`), and exact rollback command.
4. **Commit, tag, and replicate:**
   ```bash
   cd "$HOME/dev/agent-tools-index"
   PREV_SHA="$(git rev-parse --short HEAD)"
   git add skills/<skill-name>/SKILL.md CHANGELOG.md
   git commit -m "vYYYY.MM.DD-<topic>: add ECC CI-validated <skill-name> skill + CHANGELOG"
   git tag -a "vYYYY.MM.DD-<topic>" -m "ECC CI-validated skills release (rollback target: $PREV_SHA)"
   git push origin HEAD --follow-tags
   ```
   Mirror the matching clean commit and annotated tag in `$HOME/dev/ECC` as well.
5. **Prove rollback without disrupting active worktrees:**
   ```bash
   # Verify the previous rollback commit cleanly checks out in a temporary detached worktree, then remove it
   TMP_WT="$(mktemp -d)"
   git worktree add --detach "$TMP_WT" "$PREV_SHA"
   test -f "$TMP_WT/CHANGELOG.md" && ! test -e "$TMP_WT/skills/<skill-name>/SKILL.md" && echo "ROLLBACK VERIFIED -> $PREV_SHA"
   git worktree remove "$TMP_WT"
   ```

### Stage 6 — Publish Proof & Foreman Receipt

- Write a concise verification report in `$HOME/ce-files/Agent-Results/ECC-Skills-<Topic>-YYYYMMDD.md` recording:
  - Every new/updated skill path and line count
  - Exact outputs of `validate-skills.js`, `validate-skill-host-compat.js --strict-checklist`, `validate-no-personal-paths.js`, and `place-check`
  - Full `N-node x 6-surface` symlink/readability verification matrix
  - Commit SHAs, annotated tags, and verified rollback command for both `agent-tools-index` and `ECC`
- Deliver a verified Foreman feed win (`foreman post --kind win`) so every operator and agent immediately discovers the new skills.

## Anti-Patterns

- **One-off tribal knowledge:** Finishing a hard multi-step workflow and leaving the method buried in one chat log instead of shipping a reusable ECC skill.
- **Fictional commands:** Writing made-up CLI flags, nonexistent cells, or unverified paths instead of checking live `--help` and repos first.
- **Host/user leakage:** Hardcoding machine names, usernames, personal home paths, private IPs, or vendor-specific shell variables inside `SKILL.md`.
- **Validator shortcuts:** Using literal YAML block scalars (`description: |`), omitting `## When to Activate` / `## Anti-Patterns`, exceeding 500 lines, or skipping `--strict-checklist`.
- **Partial surface install:** Linking a skill only into `$HOME/.gemini/skills` on one laptop while leaving the other 5 surfaces and peer mesh nodes blind to it.
- **Dirty commits or untested rollback:** Sweeping unrelated sibling changes into a commit, omitting `CHANGELOG.md`/tags, or claiming rollback works without testing it.

## Verification Checklist

- [ ] Searched existing skills and live CLI/cell docs before authoring (`0` invented commands)
- [ ] Frontmatter uses inline `description:`, matches directory `name:`, uses only allowlisted keys, and stays `< 500` lines
- [ ] Contains `## When to Activate`, `## Core Workflow`, `## Anti-Patterns`, and `## Verification Checklist`
- [ ] Passed `validate-skills.js --strict`, `validate-skill-host-compat.js --strict-checklist`, `validate-no-personal-paths.js`, and `place-check` with `0` findings on every new skill
- [ ] Installed and verified readable across all 6 skill surfaces on every mesh node + mirrored into `ECC/skills/` and `ECC/.agents/skills/`
- [ ] Committed cleanly (zero sibling collisions, zero secrets), updated `CHANGELOG.md`, created annotated semver tag, verified rollback via detached worktree, saved proof in `$HOME/ce-files/Agent-Results/`, and posted Foreman feed win
