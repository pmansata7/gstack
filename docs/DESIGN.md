# Design — gstack

## Design intent (skills + docs)

gstack’s “UI” is mostly **skill prose and CLI output** — clear roles, scannable steps, and copy that reads like a senior engineer’s checklist, not marketing fluff.

## Skill authoring

| Principle | Guidance |
|-----------|----------|
| **Role clarity** | Each skill states when to invoke and what it will not do |
| **Safety** | Ship/review skills default to dry-run or confirm before destructive ops |
| **Browsing** | Prefer gstack `/browse` over ad-hoc MCP browser tools where documented |

## CLI / extension surfaces

- Terminal output should be concise; errors actionable
- Browser extension / xterm vendoring lives under `extension/` and `browse/` — match existing patterns

## Visual design skills

`/design-html`, `/design-shotgun`, and related skills target **Pretext-native HTML** and live-site review — see skill headers for constraints.

## AI tells to avoid in generated examples

Skills that emit sample UI should discourage purple gradients, generic hero cards, and lorem ipsum — align with consumer app `.cursorrules` where skills generate UI.

## When unsure

Read neighboring `SKILL.md` files in the same category (plan vs review vs ship) before inventing new structure.