# CLAUDE.md

## Mandatory Workflow — Before Any Implementation

1. Create GitHub Issue with labels: Priority, Type, Area, Effort
2. Create branch: `cd /home/mcooney/workspace/gamebook_helper && just branch {issue-number} "description"`

**Never commit directly to main.**

## Commands

All app commands run via `podman exec gamebook-app <cmd>` — never on the host.

`just <target>` ignores the "Working directory" prompt field — always prefix: `cd /home/mcooney/workspace/gamebook_helper && just <target>`.

| Command | Purpose |
|---------|---------|
| `just dev-start` | Start development environment |
| `just test` | Run all tests — required before every commit |
| `just test-unit` | Unit tests only |
| `just test-e2e` | E2E tests only |
| `just test-all` | Full suite — required before creating a PR |
| `just rebuild <service>` | Rebuild container after Dockerfile or dependency changes |
| `just db-reset` | Drop and recreate database, replay all init SQL |
| `just db-seed` | Seed the database |
| `just logs-*` | View service logs |
| `just clean && just dev-start` | Nuclear reset — removes containers and volumes |
| `just demo-build` | Build demo; runs `npm ci` from scratch, catches real regressions |

**Type-check:** `podman exec gamebook-app npx tsc --noEmit` — establish a baseline before changes, diff after.

## Architecture

- **Stack**: Next.js app + SQLite (via Drizzle ORM)
- **Containers**: `gamebook-app` (app only) — SQLite runs embedded; DB file persisted to `gamebook_db` named volume. Edit code on the host, run it in containers.
- **Game systems**: Fighting Fantasy, Grail Quest — the data model is system-aware; stats, dice mechanics, and combat rules differ per system. Never hardcode stat sets, dice mechanics, or combat rules for a single system.
- **Auth**: No auth for now — design with auth-ready patterns throughout: middleware stub, user-scoped data shapes

## Non-Obvious Constraints

- **UK English** throughout (analyse, colour, behaviour)
- `rm` is aliased to interactive — use `command rm -f` in scripts
- `eslint.config.mjs` is baked into the image (not bind-mounted) — after editing locally run: `podman cp eslint.config.mjs gamebook-app:/app/`
- Install packages: `podman exec gamebook-app npm install <pkg>`; to remove, edit `package.json` directly — `npm uninstall` only strips the container's `node_modules`
- Backwards compatibility is never a blocker — break it when architecture or design is better
- `.scratch/` is gitignored — stage experimental files there until patterns stabilise, then promote; never commit from it
- Tailwind `@theme`: raw values only (no `var()`); consolidate `:root` and `@theme` into one block — splitting them creates circular references
- Next.js 15 + pino routes and middleware must declare `export const runtime = 'nodejs'` — Edge runtime is incompatible
- E2E test sessions must use the `[test]` name prefix for global-teardown cleanup
- Game-over state (primary health stat = 0) requires an explicit modal — silent button disabling is insufficient feedback
- SSR caches game-system module state at page load — new fields need a hard browser refresh
- Map models are environment-agnostic — maps include forests, towns, clearings, and dungeons; never assume all maps are dungeon-like or grid-based; maps are player-created artefacts, not book-derived — most books contain none

## Behavioural Rules

- Always `just test` before committing
- Subagents have no parent context — always include `cwd: /home/mcooney/workspace/gamebook_helper` and `owner: kaybenleroll, repo: gamebook_helper` in every subagent prompt
- **PR lifecycle**: commit freely on the feature branch; don't push/open PR until tsc passes + verified end-to-end; post-merge fixes go on a fresh branch
- Delegate ALL non-trivial work to subagents — research, exploration, implementation, test runs. Main thread orchestrates only.
  - File reads for reference/research → Explore subagent
  - Any grep/find/rg/fd/search → Explore subagent
  - Bash commands expected to return >20 lines → subagent, return only relevant output
- Subagents must run commands and show actual output; don't trust a summary alone — read the file or `git diff` before reporting complete
- Cap subagent responses: report in under 150 words, full findings to `.scratch/<filename>.md`
- Before parallelising subagents, map which files each modifies and sequence overlaps; agree shared definitions first; wait for each one explicitly, not collect-all
- Any subagent prompt that creates commits, branches or PRs must include `.claude/skills/git-workflow/references/subagent-git.md` verbatim
- **`/verify` dispatches a subagent** — spawn one immediately for all steps (tests, Playwright, screenshots, API probes); main thread reads report only; no exceptions
- Use the `git-workflow` skill before any GitHub operation (issue creation, branching, PRs, merges)
- Use `/new-feature` for new features — sequences grill-me → write-a-prd → stress-test → prd-to-issues → git-workflow
- Skip `/brainstorming` — design refinement in this project happens through direct dialogue on proposed changes
- Deletion friction (delete + recreate session to change stats) is deliberate — don't add edit-in-place shortcuts
- Run `grill-me` in the main thread only; skip the written plan when grill-me and stress-test have closed ambiguity
- Verify game-system-specific features end-to-end with that exact system — generic tests miss wrong per-system stat field names
- `/pcc` is decision support only — recommend, then stop until the user directs
- Get explicit approval before spawning a subagent to build exploratory or demo UI
- Don't suggest removing the `git push --force` permission gate — rebase friction is accepted for safety
- Don't add narrow permission allowlist entries for `cd ... && just` prompts — split into separate Bash calls
- Long-running background tasks go on the main thread's background queue (Monitor/TaskOutput), not subagents
- Analyse systematic failures before re-running expensive experiments
- Spec files go in git-tracked `docs/`, not `.scratch/`; name handoffs `.scratch/{topic}_handoff_YYYY-MM-DD.md`; verify `.scratch/` docs against code before putting them in subagent prompts
- Before treating a file as stale or removing a structure, check git history, hooks and compose files; if its purpose is unclear, file an issue first
- Merging is reserved to the user, who tests by hand first: stop at the open PR.
- Merge blocker for `/check-and-merge-prs`: no PR merges until the user has said they hand-tested it.
- No `isolation: "worktree"` on Agent calls.
