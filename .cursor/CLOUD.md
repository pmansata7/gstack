# Cursor Cloud Agent — gstack ship workflow

Cloud-only instructions for the **pmansata7/gstack** fork. Uses **GITHUB_TOKEN** / `gh` in Actions.

**gstack** is a **tooling / meta** repository: slash-command skills (`/ship`, `/review`, `/qa`, …), browser automation, and eval gates — not a consumer web app. Workers ship Markdown, Bun/TS tooling, and workflows.

## Grok Build Projects and workers

| Pattern | Use when |
|---------|----------|
| **Coordinator** | Roll the same agent doc pattern to app repos; owns merge order |
| **Worker** | One PR here or in a consumer repo; read `docs/PRODUCT.md`, `docs/SECURITY.md`, `.cursor/skills/verify/SKILL.md` |
| **Fan-out** | Insightstack-style `CLOUD.md` + verify skills on sibling products |

Delegate implementation; coordinator reconciles. See `docs/AGENT-TOOLS.md`.

## Verify before done

`.cursor/skills/verify/SKILL.md` — Bun tests, skill check, build when touching compiled CLIs.

## Coordinator prompts (keep high level)

- **Outcome:** merged skill change, eval fix, or doc rollout to N repos
- **Constraints:** MIT OSS; avoid breaking skill paths under `.agents/skills/` / published skill trees
- **Evidence:** `bun test` / `skill:check`; PR **E2E Evals** when eval tests change

## Auto code review and ship

- **E2E Evals** — `.github/workflows/evals.yml` on PRs to `main`
- **`cursor/*` branches** — `.github/workflows/auto-ship-marker.yml` when checks pass
- Weekly hygiene: `.github/workflows/agent-maintenance-routine.yml`

## When the user says ship, merge to main

1. Branch from `main` (`cursor/<name>-f51a`).
2. Run verify skill.
3. Open PR **ready for review**; `cursor/*` auto-merges when evals and risk review pass.

## Do not merge when

- Eval workflows fail or are pending.
- **CHANGES_REQUESTED** on a human review.
- Breaking skill contract without version/changelog note.

## Production / distribution

gstack ships via **git clone + `./setup`** to `~/.claude/skills/gstack` (see root `README.md`). This fork may additionally sync to team repos via `gstack-team-init` — document behavioral changes in skill headers.

## PR risk review

If enabled, wait for required checks before auto-merge.