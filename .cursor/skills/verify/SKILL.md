---
name: verify
description: >-
  Run verification before marking Cloud Agent work done on gstack (Bun tooling,
  skills, browser CLIs). Not a consumer app — focus on unit tests, skill check,
  and build when touching compiled binaries.
---

# Verify (gstack)

**Runtime:** Bun (see root `package.json` `engines`).

## Required checks (code or skill changes)

From the repository root:

```bash
bun install
bun run skill:check
bun test
```

`bun test` matches the default `test` script (unit tests; excludes heavy eval files).

## When you changed compiled CLIs or browse/design/make-pdf

```bash
bun run build
```

## When you changed eval fixtures or skill e2e expectations

Run the gate tier locally if you have eval credentials (optional on VM):

```bash
bun run test:gate
```

CI runs **E2E Evals** (`.github/workflows/evals.yml`) on PRs — do not mark eval-breaking PRs done without fixing or coordinating.

## Ship gate

- PR on `cursor/*` when using Cloud Agents
- Wait for **E2E Evals** on the PR before expecting auto-merge

## When to stop early

- **Docs-only** under `docs/` or skill markdown with no executable changes: `skill:check` if frontmatter/paths touched; else self-review