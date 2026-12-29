# Security — gstack

Threat model for the **tooling repo** and **Cloud Agents** editing it.

## Assets

| Asset | Location | Sensitivity |
|-------|----------|-------------|
| User repo access via `/browse`, `/qa` | Local agent + browser | High — reads whatever the user points at |
| Telemetry config | `~/.gstack` on user machines | Medium |
| API keys for evals | CI secrets / local env | Critical |

## Trust boundaries

1. **Skills** — instructions run in the user’s Claude Code session with their credentials
2. **browse CLI** — can drive authenticated sessions if user sets cookies
3. **CI evals** — may use `ANTHROPIC_API_KEY` or similar in GitHub Secrets
4. **Cloud Agent** — edits this repo only; does not auto-push to users’ `~/.claude/skills` installs

## Primary risks

| Threat | Mitigation |
|--------|------------|
| Skill injection / exfiltration | Review skill changes in PRs; `/cso` skill for audits |
| Browser automation on prod without consent | Skills should prompt before destructive actions |
| Eval secret leakage | Never commit API keys; use GitHub Secrets |
| Supply-chain in `setup` | Document clone path; pin versions in releases |

## Agent guardrails

- Do not add skills that silently exfiltrate env or `~/.gstack` contents
- Prefer explicit user confirmation in ship/deploy skills
- Redact tokens in PR descriptions and eval logs

## Reporting

Security issues: contact fork/upstream maintainers privately.