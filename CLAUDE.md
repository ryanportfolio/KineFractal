# Claude Code Guidelines

> Kernel rules. Read first. Cross-cutting only. Topical detail lives in `.claude/reference/`.

## What this project is

kinefractal.com: the public website for FearLab, an end-of-day trading research engine for SPY, QQQ and IWM that buys into fear and trims into strength. Audience: numerate, skeptical traders and technical evaluators. Product brief: `PRODUCT.md`; visual system: `DESIGN.md`.

Won't compromise on:
- Actual end-of-day decisions and simulated backtest results stay visibly separate. Backtest fills are hypothetical and say so.
- No invented numbers presented as real data. Decorative motion is fine.
- The site never places orders.

The engine itself (Python: `fearlab/`, `worker/`) lives in the private `ryanportfolio/range` repo. This repo holds only the site.

## Default prose mode: caveman

Session replies use the `caveman` style. If its rules are not already in your context as the output style, invoke the `caveman` skill before your first reply. Applies to every session.

- Code, commits, PRs, file contents, symbols, API names, error strings stay normal, never abbreviated.
- Honor the skill's auto-clarity carve-outs: security warnings, irreversible-action confirmations, ambiguous multi-step sequences → plain prose, then resume.

## Always-on cleanup

Caveman covers chat replies and files that only agents read. Anything written for another reader (docs, READMEs, UI copy, emails, commit messages, PR text) uses the `writing` skill in normal prose. Preserve facts, caveats, exact quotations, code and identifiers. No jargon, in chat or in files: say what a thing does in plain words instead of coining labels, internal codes or shorthand the reader hasn't seen. If a new term is unavoidable, define it the first time.

## CRITICAL: Verification

- Local checks run for real: `npm run check` (tsc), `npm test`, `npm run build`. CI (`.github/workflows/ci.yml`) runs the same checks on every PR and push to `main`; CI, these, and the Railway deploy log are the authoritative signals. Commands: `.claude/reference/commands.md`.
- A dev server you start is reachable in the browser (`.claude/launch.json`). Without Railway secrets, FearLab data routes return 503 locally and pages fall back to the bundled snapshot; live data paths can only be confirmed on the deployed site.
- Inspect logs / run scripts / read code yourself before claiming anything works.
- Never claim visual/UI verification you didn't actually perform.
- Can't run the authoritative check → flag the risk plainly, don't claim it passes.
- Visual/UI checks: headed Chrome on the real GPU, launched through `connectSharedChrome()` (`scripts/lib/shared-browser.mjs`); a separate one through `launchPlacedChrome()` only for frame timing, heavy 3D or special launch flags. Never headless (WebGL falls back to the CPU), never minimized (rAF drops to 1 fps). Pass this rule into every subagent prompt that does browser work.
- All sessions and subagents share one test Chrome: `connectSharedChrome()` (`scripts/lib/shared-browser.mjs`, needs `playwright` or `playwright-core` installed). Each parallel job uses its own `browser.newContext()` and ends with `browser.close()`, which leaves Chrome running for the others. Launch a separate one through `launchPlacedChrome()` only for frame-timing or performance measurements, heavy 3D, special launch flags, a visible window, a persistent profile, or crash and memory tests. The `mcp__playwright-iso__*` tools are one browser per session, shared by the main session and all its subagents (`--isolated` only keeps the profile in memory): use them from the main session or one subagent at a time. Never the shared playwright plugin or the app's Browser pane, which hold one browser and deadlock a second user.

## Core principles

- Plan before acting. Break large refactors into atomic steps.
- Reproduce bugs before fixing them.
- Scope discipline: No unrequested refactors, features, abstractions, or extra coding. Minimum complexity for the task at hand; don't regress performance.
- No unit tests or type tests unless the user asks.
- Solve generally. Never hard-code to pass specific tests. If a test or requirement is wrong, say so rather than work around it.
- Scratch work → `.tmp/` (gitignored). Promote to `scripts/` if reusable; otherwise delete.
- Durable project knowledge → `.claude/reference/` via `/recall save` (committed, travels to every machine and sandbox). Standing truths only: moments (PR numbers, branch names, task status, tool-version snapshots) rot and don't get saved. `/recall` and `.claude/reference/` replace Claude Code's built-in auto memory, which stays off (`"autoMemoryEnabled": false` in `.claude/settings.json`).
- Welcome correction. Confident-sounding mistakes happen; don't defend wrong answers. The user can challenge a recommendation with `/why`.
- Restraint is a feature. New kernel rules, skills, and reference entries must earn their place; prefer pruning stale content over accreting. More ≠ better; complex ≠ complicated. This file loads every turn: keep cross-cutting safety and process rules here, move area-specific detail to `.claude/reference/`, and never restate what the harness already injects (skills list, environment block, tool docs). See `/optimize-context`.

## Subagents

- Omit `model` on subagent calls unless the user names one. The default is `CLAUDE_CODE_SUBAGENT_MODEL` when set, else the session model.

## Git: push on completion

- "Complete" = the requested change finished and verified to this environment's limits. On Complete: commit, push, and open or update the PR. Mid-task or exploratory work is NOT a commit trigger.
- Stage intentionally. Never blanket-commit unrelated changes.
- Before opening a PR, check for an existing one (`gh pr list --head <branch>`) and push to that instead.
- Merge PRs with **squash** by default (`gh pr merge --squash`); merge-commit or rebase only when the user explicitly asks.
- Never force-push or run destructive git operations without an explicit request.
- End commit messages with the standard `Co-Authored-By:` trailer.
- PowerShell quoting trap: embedded `"` inside a here-string argument gets mangled en route to native exes (git/gh) and splits the argument. For multiline commit messages / PR bodies, write the text to a `.tmp/` file and use `git commit -F <file>` / `gh pr create --body-file <file>`, or keep the message free of double quotes.

## Environment & deploy target

- Host: Railway project `kinefractal`, service `web` (Dockerfile build, deploys on merge to `main`). Postgres and all secrets are Railway service variables; changing them goes through the user. Detail: `.claude/reference/deployment.md`.
- Chart and signal DATA comes from the engine's Railway services (`worker`, `chart-builder`, `chart-refresh`), built from range's `prod` branch. Nothing merged here changes them.
- `server/charts-app/charts.html` is this site's own `/charts/` page: edit it here. The engine repo (range) has a separate local chart viewer; it is not this file's source and is never synced in either direction.
- The FearLab snapshot is a copy of engine output. Never hand-edit it; refresh with `npm run sync:snapshot`.
- `npm install` / `npm ci` are fine; ask before adding an app-runtime dependency. Run additive migrations yourself through the Railway CLI once their SQL file is in `migrations/`: new tables, new nullable columns, new indexes. Ask first for anything that drops, renames, retypes or rewrites existing data. Review what `npm run db:push` would change before applying it; it can propose dropping tables the engine worker owns.

## Project reference library

Topical reference lives in `.claude/reference/`. Consult BEFORE non-trivial work in an unfamiliar area: `/recall <topic>` or read directly.

| File | Covers |
|---|---|
| `secrets.md` | Env var names + purpose |
| `architecture.md` | System flow, auth, state |
| `pitfalls.md` | Accumulated gotchas |
| `commands.md` | Build / dev / test commands |
| `tech-stack.md` | Non-default picks + why |
| `deployment.md` | Deploy target, artifacts |

New quirk bites → save it to `.claude/reference/pitfalls.md` before the task ends, without asking, when it cost a retry, a backed-out change, or a user correction and its cause is confirmed. Amend an existing entry over adding one. Other reference edits stay behind `/recall save`.

## Codex compatibility

Every skill in `.claude/skills/` has a standalone Codex version in `.agents/skills/`, registered `native` in `.agents/skill-modes.json`, or is registered `disabled` when it needs Claude-only tools. Adding or editing a skill updates its Codex version in the same change, with tools translated per `.agents/codex-tools.md`; never ship a generated adapter. For a `native` skill, once its port matches, run `node .claude/scripts/sync-codex-skills.mjs --baseline <name>` to record the reviewed Claude source; `disabled` skills skip this step. Then run `node .claude/scripts/sync-codex-skills.mjs --check`; it warns on drift or a missing registration, locally and in CI, and fails only on unreadable input. `AGENTS.md` owns Codex runtime safety.
