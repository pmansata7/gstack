# Product — gstack

## One line

**gstack** is an open-source **AI engineering workflow factory**: slash-command skills that turn Claude Code (and compatible agents) into a virtual team — CEO review, eng plan, design critique, PR review, QA in a real browser, security audit, and ship automation.

## Who it is for

| Persona | Job to be done |
|---------|----------------|
| **Founder / CEO** | Shape product before code (`/office-hours`, `/plan-ceo-review`) |
| **Solo builder** | Ship with `/autoplan`, `/review`, `/ship` |
| **Team lead** | Standardize review, QA, and release skills across repos |
| **Fork maintainer (pmansata7)** | Customize skills and roll agent docs to app repos |

## What ships in this repo

- **Skills** — Markdown specialists (`/review`, `/qa`, `/ship`, …)
- **Tooling** — `browse`, `design`, `make-pdf` CLIs (Bun compile)
- **Evals** — skill routing and LLM eval tests gated in CI
- **Docs** — install, team mode, methodology (`README.md`, `docs/`)

## What we are not

- Not a hosted SaaS — install locally or vendor via team init
- Not a substitute for app-specific `docs/PRODUCT.md` in consumer repos (insightstack, FlameApp, …)

## Success signals (internal)

- `bun test` + `skill:check` green on PRs
- E2E Evals workflow green when eval code changes
- Skills remain invokable paths after refactors

## Related docs

- Root `README.md`, `AGENTS.md`
- `docs/PRODUCT.md` (this file) — **Cloud Agent** brief for this meta repo