# Agent tools (Cloud Agents)

gstack meta-repo on Cursor Cloud Agents.

## MCP namespaces (typical)

| Namespace | Use |
|-----------|-----|
| **cursor-github** | PRs, workflow runs, code search on `pmansata7/gstack` |
| **cursor-origin** | Upstream comparison when syncing from `garrytan/gstack` |

## Repo skills and rules

| Path | Purpose |
|------|---------|
| `.cursor/skills/verify/SKILL.md` | Bun verify before done |
| `.cursor/CLOUD.md` | Ship, workers, eval CI |
| `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md` | Worker context |
| In-repo gstack skills | `/review`, `/ship`, etc. — see `AGENTS.md` |

## GitHub Actions

- `GITHUB_TOKEN` — evals image, auto-ship, maintenance
- Eval jobs may require additional API keys in repo secrets