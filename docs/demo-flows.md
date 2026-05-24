# Consumer demo flows

This repo contains four scripted pull requests that walk through every consumer-side capability of `git-skill`. Each PR is a real, reviewable diff against `main`, intended to be read in order.

| # | PR | Capability |
|---|----|------------|
| 1 | [`<PR-1-URL>`](<PR-1-URL>) | Install a skill pinned to a semver range |
| 2 | [`<PR-2-URL>`](<PR-2-URL>) | Upgrade within the existing range |
| 3 | [`<PR-3-URL>`](<PR-3-URL>) | Trial a `-dev` prerelease, then revert |
| 4 | [`<PR-4-URL>`](<PR-4-URL>) | Roll back to a specific commit |

All four PRs target the producer repo [`niradler/git-skill-demos`](https://github.com/niradler/git-skill-demos), which publishes the `code-review` skill (among others) under the `niradler/` namespace.

---

## PR #1 — Install `code-review` skill

**Branch:** `feat/add-code-review` &middot; **Link:** [`<PR-1-URL>`](<PR-1-URL>)

### What it shows

The first thing a new consumer ever does: pull a skill from a producer remote into a fresh repo. The user picks a semver range (`^1.0.0`), `git skill` resolves it to a concrete tag, fetches the commit, writes the lock entry into `assets.json`, and materializes the canonical tree into the Claude runtime path. The PR diff is the smallest possible end-to-end example of the tool.

### Commands run

```bash
# One-time per repo: scaffold assets.json and .gitignore entries.
git skill init

# Add the skill. niradler/ is the producer namespace; ^1.0.0 means
# "any 1.x release >= 1.0.0". --from is required on the first add for
# a given remote; subsequent adds for the same remote can omit it.
git skill add niradler/code-review@^1.0.0 \
    --from https://github.com/niradler/git-skill-demos

# Materialize into .claude/skills/code-review/. add does this
# automatically, but running install explicitly is harmless.
git skill install
```

### Diff highlights

`assets.json` gains its first skill entry:

```diff
   "assets": {
-    "skill": {},
+    "skill": {
+      "code-review": {
+        "remote": "https://github.com/niradler/git-skill-demos",
+        "spec": "^1.0.0",
+        "version": "1.0.0",
+        "commit": "a1b2c3d4e5f6...",
+        "canonical": "skills/code-review",
+        "runtimes": { "claude": {} }
+      }
+    },
     "agent": {}
   },
```

`.claude/skills/code-review/SKILL.md` and any supporting files appear as new tracked files — the full producer tree materialized at the resolved commit.

### Lessons

- **Spec vs resolution.** You write a semver *range* (`^1.0.0`); `git-skill` records both that range (`spec`) and the concrete *resolution* (`version` + `commit`). The commit SHA is what makes installs reproducible.
- **`--from` is sticky.** Once a remote is associated with a namespace in `assets.json`, you don't need `--from` on subsequent `add` / `update` calls for that namespace.
- **The materialized tree is committed.** Reviewers see the actual skill content in the PR, not just a SHA. Fresh clones work offline.

---

## PR #2 — Upgrade `code-review` to 1.1.0

**Branch:** `chore/upgrade-code-review` &middot; **Link:** [`<PR-2-URL>`](<PR-2-URL>)

### What it shows

The producer ships `code-review@1.1.0` (a minor release that still satisfies the consumer's `^1.0.0` spec). The consumer runs a single `update` command; the lock file's `version` and `commit` fields flip, and the materialized tree gets the new content. No spec edit needed — the existing constraint already permits the upgrade.

### Commands run

```bash
# Re-resolve every asset against its spec. Use --dry-run first to
# preview what would change.
git skill update --dry-run

# Apply the update to just code-review.
git skill update code-review
```

### Diff highlights

`assets.json` changes only two fields:

```diff
   "code-review": {
     "remote": "https://github.com/niradler/git-skill-demos",
     "spec": "^1.0.0",
-    "version": "1.0.0",
-    "commit": "a1b2c3d4e5f6...",
+    "version": "1.1.0",
+    "commit": "f7e8d9c0b1a2...",
     "canonical": "skills/code-review",
     "runtimes": { "claude": {} }
   }
```

`.claude/skills/code-review/SKILL.md` shows the producer's edits inline in the PR — added rubric items, clarified phrasing, whatever shipped in `1.1.0`. Reviewers can read the actual content change, not just trust a version bump.

### Lessons

- **`update` respects the spec.** `^1.0.0` means "any 1.x". `update` will *not* cross a major boundary — to take `2.0.0` you must edit `spec` yourself.
- **Lock-file commit pinning is the whole point.** Two teammates running `git skill install` on the same `assets.json` get bit-identical trees because resolution happens at `update` time, not `install` time.
- **PR diff = full audit trail.** The materialized files surface the prose change directly in the PR. No need to chase tag-vs-tag diffs in the producer repo.

---

## PR #3 — Trial `1.2.0-dev` prerelease, then revert

**Branch:** `experiment/code-review-dev` &middot; **Link:** [`<PR-3-URL>`](<PR-3-URL>)

### What it shows

The producer is iterating on `code-review` in its `1.2.0-dev.N` channel (the CI-published dev tags from `publish.yml`). The consumer wants to take it for a spin without committing to the new version. This PR widens the spec to admit prereleases, runs `update`, evaluates the new behavior, and — because the team isn't ready — reverts the spec change on the same branch before merge.

The PR's *final* state is unchanged from `main`, but the commit history on the branch tells the story.

### Commands run

```bash
# Commit A on the branch — opt into the dev channel:
git skill update code-review --spec '^1.2.0-dev'
git add assets.json .claude/skills/code-review/
git commit -m "trial: pin code-review to ^1.2.0-dev"

# ... try it out locally, run agents against it, decide it's not ready ...

# Commit B — back out:
git skill update code-review --spec '^1.0.0'
git add assets.json .claude/skills/code-review/
git commit -m "revert: return code-review to ^1.0.0"
```

### Diff highlights

The intermediate commit on the branch shows the dev pin:

```diff
   "code-review": {
     "remote": "https://github.com/niradler/git-skill-demos",
-    "spec": "^1.0.0",
-    "version": "1.1.0",
-    "commit": "f7e8d9c0b1a2...",
+    "spec": "^1.2.0-dev",
+    "version": "1.2.0-dev.7",
+    "commit": "33aa44bb55cc...",
     "canonical": "skills/code-review",
     "runtimes": { "claude": {} }
   }
```

The follow-up commit flips both fields back. Net diff vs `main` is zero, so the merged PR is empty — but the branch shows the experiment was conducted safely.

### Lessons

- **Prereleases are opt-in.** A standard `^1.0.0` will never resolve to `1.2.0-dev.N`. You have to explicitly write `-dev` (or `>=1.2.0-0`) into the spec to receive them. This protects you from accidentally picking up unstable producer commits.
- **The lock file is your safety net.** Even a wild experiment with dev tags can be reverted by one `update --spec` call. Nothing about the dev pin contaminates `main`.
- **Branch history is the experiment log.** Keep the trial commits in the PR description even if you squash-merge; they document *why* you didn't take the upgrade.

---

## PR #4 — Roll back to an older commit

**Branch:** `hotfix/code-review-rollback` &middot; **Link:** [`<PR-4-URL>`](<PR-4-URL>)

### What it shows

`1.1.0` shipped a regression — say, a rubric item that produces false positives in the consumer's CI. The consumer needs to go back to the known-good `1.0.0` *immediately*, without waiting for the producer to publish a fix. This PR pins `commit` directly in `assets.json` (bypassing spec resolution), runs `install`, and the materialized tree restores byte-for-byte to the older state.

### Commands run

```bash
# Look up the commit SHA you want from the producer history:
git skill log code-review

# Edit assets.json by hand to pin the older commit. Setting `commit`
# explicitly tells install to skip spec resolution and use the SHA as-is.
$EDITOR assets.json

# Materialize the pinned commit — overwrites .claude/skills/code-review/
# with the older tree.
git skill install
```

### Diff highlights

`assets.json` keeps the old `spec` but overrides `version` + `commit` to the rollback target:

```diff
   "code-review": {
     "remote": "https://github.com/niradler/git-skill-demos",
     "spec": "^1.0.0",
-    "version": "1.1.0",
-    "commit": "f7e8d9c0b1a2...",
+    "version": "1.0.0",
+    "commit": "a1b2c3d4e5f6...",
     "canonical": "skills/code-review",
     "runtimes": { "claude": {} }
   }
```

The `.claude/skills/code-review/` tree reverts to exactly what shipped in PR #1 — the diff is the inverse of PR #2. Anyone running `git skill install` from this commit gets the same `1.0.0` tree.

### Lessons

- **`commit` wins over `spec`.** When both are present, `install` honors the explicit SHA. `update` will rewrite both fields the next time you run it, so a rollback is sticky only until someone re-resolves.
- **Rollback ≠ producer rollback.** You did not touch the producer repo. Other teams on `1.1.0` are unaffected; this is a purely local override.
- **Tag the rollback in the PR.** Add a comment on the producer's `1.1.0` release issue (or open a new one) so the producer learns about the regression. The lock file is your private workaround, not a public fix.

---

## After all four PRs

A reader who follows the repo's PR history end-to-end will have seen:

- The `assets.json` lifecycle: empty → first entry → version bump → spec widen → spec revert → commit pin.
- The materialized `.claude/skills/code-review/` tree moving in lockstep with the lock file at every step.
- The four `git skill` subcommands a consumer actually uses day-to-day: `add`, `update`, `install`, `remove` (the last not exercised in PRs but documented in [`README.md`](../README.md)).
- The interplay between **producer release cadence** and **consumer pin discipline** — semver ranges, dev channels, and SHA pins each serve a different need.

For the producer-side equivalent (authoring, evals, publish, promote workflows), see [`niradler/git-skill-demos`](https://github.com/niradler/git-skill-demos).
