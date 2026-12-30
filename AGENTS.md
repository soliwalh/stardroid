# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.


## Interface, abstract behavior, concrete implementation (owner, 2026-12-27)
<!-- MOP-M3-ROLES-AS-NEEDED-20261227 -->
Every software unit must expose a meaningful contract (interface or language-native equivalent),
evaluate/reuse a shared abstract implementation where justified, and supply concrete implementations
as necessary. Inventory existing interfaces, bases, implementations and consumers before scaffolding;
test and log at the contract seam, replace one proven atom through its owning recipe, and verify
all implementations and callers on drill-up. Preserve contracts and existing hierarchy; record an
explicit reason when an abstract base or new interface is unnecessary, illegal or unsafe. Never
force empty inheritance layers, marker interfaces, or extra dispatch on measured hot paths.
Full rule: SYNEXIA-UNIVERSAL-API-ATOM-PATTERN-EVOLUTION-1, contract/abstract/concrete role section.
# AGENTS.md

This file provides project context for AI coding assistants working in this repository.

## Project Overview

Sky Map is an open-source Android planetarium app that displays the night sky in real-time using
device sensors and OpenGL rendering. Originally "Google Sky Map" (open-sourced 2011), now
community-maintained. The internal codename "Stardroid" remains in package names.

This repository holds two applications:

- **`stardroid-v1/`** — the legacy app (Java, Apache-2.0, Android SDK 26–36). See
  [`stardroid-v1/AGENTS.md`](stardroid-v1/AGENTS.md) for its architecture, code style, and
  testing conventions.
- **`stardroid-v2/`** — the current rewrite (Kotlin only, GPLv3, minSdk 28 — Android 9 is
  best-effort only, not officially supported). See
  [`stardroid-v2/AGENTS.md`](stardroid-v2/AGENTS.md) for its architecture, code style,
  licensing, and testing conventions.

Beside them, `web/` is the getskymap.app website and **`api/`** is the Cloudflare Worker behind
`api.getskymap.app` (TypeScript; see [`api/README.md`](api/README.md)). Request logging must stay off
in `api/`: its URLs hold users' coarse locations.

Most work happens inside one module or the other — check the relevant `AGENTS.md` there first.
This root file covers only what's shared across both.

github: https://github.com/sky-map-team/stardroid

## Branching

Always make code changes on a feature branch, never directly on `master`. Create a branch before
starting any work:

```
git checkout -b feature/<short-description>
```

Documentation-only changes (`.md` files, troubleshooting guides, skills, etc.) may be committed
directly to `master` without a feature branch.

Only commit to `master` when explicitly instructed to do so.

**Release builds go through PRs too.** A release (Android beta/production or an iOS TestFlight
build) is made on a `release/<version>` branch in a free worktree: version bump, What's New,
translations and any fixes to them are committed there, the build is uploaded from that branch,
and a PR is opened. Tag the built commit (`v<version>` / `ios-v<version>-bN`) and ask for a merge
commit so the tag stays in master's history. Never push a release commit straight to `master`.
See the `skymap.release` skill.

## Git Worktrees

Reusable worktrees live under `.worktrees/` in the repo root, named for Greek letters in order
(`.worktrees/stardroid-alpha`, `-beta`, `-gamma`, and so on). The `new-worktree` skill claims the
first idle one, or creates the next slot when none is free, and copies the untracked setup files.
Idle ones sit on a detached HEAD, so there are no placeholder branches.

### Default to a worktree for new features

Unless told otherwise, always build a new feature (or fix) in a **free Greek-letter worktree**,
not in the main checkout. A worktree is free when it is on a detached HEAD with a clean tree
(check with `git worktree list` and `git -C .worktrees/<name> status`). Claim one as described
below and do all edits, builds and commits there. Only work in the main checkout when the user
explicitly asks for that, or for documentation-only changes.

### Worktree lifecycle

**1. Claim a worktree for a new task** — fetch latest master, then branch from it:
```bash
git fetch origin
git -C .worktrees/stardroid-alpha switch -c feature/my-task origin/master
```

**2. Reset a worktree when done** — detach it at master so the feature branch can be deleted:
```bash
git -C .worktrees/stardroid-alpha switch --detach origin/master
```
Run `/clean-git` to do this for every merged or abandoned worktree and delete local branches whose
remote was deleted. It shows a dry-run plan first and skips worktrees with uncommitted changes.

Each worktree already contains the v2 build-critical files excluded from version control:
`stardroid-v2/local.properties`, `stardroid-v2/app/no-checkin.properties`,
`stardroid-v2/fastlane/play-store-credentials.json`, `stardroid-v2/.env`, and the two Firebase
plists `stardroid-v2/ios/SkyMap/GoogleService-Info.plist` and `GoogleService-Info-Dev.plist`. A
worktree without the plists builds an iOS app with Firebase unconfigured: no analytics, and every
Remote Config flag reads its shipped default. v1 is deprecated, so worktrees don't need its
equivalents. The same list is in `.worktreeinclude`, which Claude Code uses for worktrees it
creates; keep the two in step.

Signing keystores are not per-worktree: `no-checkin.properties` points at them by absolute path
under `~/.android/`. If you add a new worktree, copy the files above from the main checkout
before building.

`.worktrees/` is listed in `.gitignore` so worktree directories are never accidentally committed.

## Build Flavors

Both modules share the same flavor scheme:

- **gms** - Includes Google Play Services (Analytics, Location). Requires `no-checkin.properties`
  for release builds.
- **fdroid** - Pure open source, no Google dependencies.

Always specify the flavor: use `assembleGmsDebug`, not `assembleDebug`. See the `/build` skill for
all build, test, deploy, and data-generation commands.

## Comments

Keep comments short and only where they add something the code can't say: the *why*, a
non-obvious constraint, a units/coordinate-frame convention, or a pointer to the design doc. Don't
narrate what the code does, restate a name or signature, or leave multi-paragraph KDoc/Javadoc on
self-explanatory members. If a comment is needed to explain confusing code, prefer renaming or
simplifying the code first. Delete comments that have gone stale.

## GitHub comments

In PR and issue comments, number list items as plain "1", "2", never "#1": GitHub auto-links `#N`
to issue N. Real issue/PR references are fine.

## Strings

Remember to properly escape any text added as Android resource strings (e.g. ' must be escaped
with a single backslash as \'). New strings should be in *US English* - translations to
other locales are handled by a separate pipeline after features are implemented.

For v2 (`stardroid-v2/`), that pipeline (the `tm` CLI, driven by `.tmconfig.toml`) is now
live — see [`stardroid-v2/AGENTS.md`](stardroid-v2/AGENTS.md#translations) for how and when
to run it. v1 is deprecated and its translations are not maintained.

**Ask before running `tm translate`.** It calls an LLM provider and rewrites every locale,
so it is the maintainer's decision. Flag that translations have gone stale and propose the
command; don't run it unprompted. The read-only `tm` commands (`languages`, `coverage`,
`validate`) need no permission.
