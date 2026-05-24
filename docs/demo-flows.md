# Consumer demo flows

This repo contains four real pull requests that walk through the consumer-side capabilities of `git-skill`. Each PR is a reviewable diff against the previous branch and tells one part of the story.

| # | PR | Capability |
|---|----|------------|
| 1 | [Add code-review v0.1.0-dev.12](https://github.com/niradler/git-skill-consumer-demo/pull/1) | Install a skill at a dev tag |
| 2 | [Upgrade code-review to v0.1.0-dev.16](https://github.com/niradler/git-skill-consumer-demo/pull/2) | Move to a newer dev tag after the producer ships |
| 3 | [Add running-skill-evals](https://github.com/niradler/git-skill-consumer-demo/pull/3) | Multi-skill setup with independent pins |
| 4 | [Rollback code-review](https://github.com/niradler/git-skill-consumer-demo/pull/4) | Revert to an older tag |

All four PRs consume skills published by [`niradler/git-skill-demos`](https://github.com/niradler/git-skill-demos), the producer repo. Skills are stored on the producer under custom git refs (`refs/assets/skill/<name>`), tagged via `refs/asset-tags/skill/<name>/v<semver>`, and CI auto-publishes a new dev tag on every push to `main`.

---

## PR #1 — Install `code-review` at `v0.1.0-dev.12`

[PR #1](https://github.com/niradler/git-skill-consumer-demo/pull/1)

### What it shows

The first thing a consumer does: pull a skill from a producer remote into a fresh repo. The user picks an exact dev tag, `git skill` resolves it against the producer's `refs/asset-tags/`, fetches the canonical commit, records the resolution in `assets.json`, and materializes the tree both at a canonical path (`skills/code-review/`) and into the Claude runtime path (`.claude/skills/code-review/`).

### Command

```bash
git skill add code-review@v0.1.0-dev.12 \
  --from https://github.com/niradler/git-skill-demos \
  --runtime claude
```

### Diff highlights

[`assets.json`](../assets.json) gains its first skill entry:

```json
"code-review": {
  "spec": "v0.1.0-dev.12",
  "remote": "https://github.com/niradler/git-skill-demos",
  "runtimes": { "claude": {} },
  "version": "v0.1.0-dev.12",
  "commit": "adc3b6ecaa39ae989a1a1bd44ac42d5304fca8a1",
  "canonical": "skills/code-review"
}
```

The materialized SKILL.md + eval/ files appear in both `skills/code-review/` (canonical) and `.claude/skills/code-review/` (runtime).

### Lessons

- **Spec vs resolution.** `spec` records what the user asked for. `version` + `commit` record what got resolved. The commit SHA is what makes a fresh clone bit-identical.
- **`--from` registers the remote.** Subsequent operations for this skill won't need it.
- **`--runtime` controls materialization.** Without it, only the canonical copy is written. The built-in `claude` runtime maps a skill directory to `.claude/skills/<name>/` by default.
- **Materialized tree is committed.** Reviewers see the actual skill content in the PR, and fresh clones work offline (no network round-trip needed at install time if the commits are reachable).

---

## PR #2 — Upgrade `code-review` to `v0.1.0-dev.16`

[PR #2](https://github.com/niradler/git-skill-consumer-demo/pull/2)

### What it shows

The producer touches `skills/code-review/SKILL.md` (adds a new common-mistake bullet) and pushes to `main`. CI auto-publishes `v0.1.0-dev.16`. The consumer takes the new version.

### Command

```bash
git skill remove code-review
git skill add code-review@v0.1.0-dev.16 \
  --from https://github.com/niradler/git-skill-demos \
  --runtime claude
```

### Why remove + re-add?

Dev tags are immutable points (each `dev.N` is a distinct tag pinned to a CI run number). `git skill update` re-resolves the existing spec — if the spec is exact (`v0.1.0-dev.12`), update finds nothing newer. For prod releases (`v0.1.0`, `v0.2.0`), a semver range like `^0.1` would let `update` move freely; dev tags require an explicit re-add.

### Diff highlights

```diff
-  "spec": "v0.1.0-dev.12",
-  "version": "v0.1.0-dev.12",
-  "commit": "adc3b6ecaa39ae989a1a1bd44ac42d5304fca8a1",
+  "spec": "v0.1.0-dev.16",
+  "version": "v0.1.0-dev.16",
+  "commit": "94d10ea4dcd2d1146c3a6564db91478f3294cd22",
```

Both `skills/code-review/SKILL.md` and `.claude/skills/code-review/SKILL.md` gain the new bullet inline in the PR diff.

### Lessons

- **Dev tags are immutable.** Each `v0.1.0-dev.N` points at a specific CI run's commit. Consumers opt into each one explicitly.
- **The PR diff is the audit trail.** Reviewers see the actual content change, not just a version bump in a lock file.

---

## PR #3 — Add `running-skill-evals` (multi-skill setup)

[PR #3](https://github.com/niradler/git-skill-consumer-demo/pull/3)

### What it shows

A consumer can pull any number of skills from the same (or different) producers into one `assets.json`. Each entry is pinned independently.

### Command

```bash
git skill add running-skill-evals@v0.1.0-dev.12 \
  --from https://github.com/niradler/git-skill-demos \
  --runtime claude
```

### Why `running-skill-evals`?

It's the skill that teaches Claude Code how to run behavior evals locally via the `Task` tool (subagent fan-out). The producer's `promote.yml` workflow runs only structure-tier evals in CI — behavior evals are expected to be run locally by the skill author against their Claude Code session before opening a promotion PR. Consuming `running-skill-evals` gives the consumer that flow too.

### Diff highlights

After this PR, [`assets.json`](../assets.json) holds two skill entries:

```json
"skill": {
  "code-review": {
    "version": "v0.1.0-dev.16",
    "commit": "94d10ea4...",
    ...
  },
  "running-skill-evals": {
    "version": "v0.1.0-dev.12",
    "commit": "5f049984...",
    ...
  }
}
```

### Lessons

- **One lock file, many skills.** Each entry resolves independently. A bump to one skill doesn't touch the others.
- **Same producer, different versions.** The two skills here both come from `niradler/git-skill-demos` but pin to different dev tags — fine, because each `refs/asset-tags/skill/<name>/v...` is independent.

---

## PR #4 — Rollback `code-review` to `v0.1.0-dev.12`

[PR #4](https://github.com/niradler/git-skill-consumer-demo/pull/4)

### What it shows

Suppose the upgrade in PR #2 introduced a regression in our internal usage. We want to go back to the previous good version without waiting for the producer to publish a fix.

### Command

```bash
git skill remove code-review
git skill add code-review@v0.1.0-dev.12 \
  --from https://github.com/niradler/git-skill-demos \
  --runtime claude
```

### Diff highlights

`assets.json` `code-review` snaps back:

```diff
-  "spec": "v0.1.0-dev.16",
-  "version": "v0.1.0-dev.16",
-  "commit": "94d10ea4dcd2d1146c3a6564db91478f3294cd22",
+  "spec": "v0.1.0-dev.12",
+  "version": "v0.1.0-dev.12",
+  "commit": "adc3b6ecaa39ae989a1a1bd44ac42d5304fca8a1",
```

Both materialized trees drop the dev.16-only common-mistake bullet. `running-skill-evals` is untouched.

### Lessons

- **Rollback is local.** You did not touch the producer. Other teams on dev.16 are unaffected.
- **Fully reproducible.** A fresh clone + `git skill install` resolves directly to dev.12 — no replay of intermediate states needed.
- **Open an issue upstream.** The lock file is your private workaround. Tell the producer about the regression so it can be fixed properly.

---

## After all four PRs

A reader who walks the PR chain sees:

- The `assets.json` lifecycle: empty → first entry → version bump → second entry added → first entry rolled back.
- The materialized trees in both `skills/` (canonical) and `.claude/skills/` (runtime) moving in lockstep with the lock file at every step.
- The four consumer subcommands: `add`, `remove`, `install` (implicit on add), and the producer-side `discover`.

For the producer-side equivalent — authoring skills, evals, publish + promote CI workflows — see [`niradler/git-skill-demos`](https://github.com/niradler/git-skill-demos).
