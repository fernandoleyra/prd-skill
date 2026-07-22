# prd-command

A [Claude Code](https://claude.com/claude-code) slash command that generates a **product-level PRD** — the umbrella brief for a full product or multi-feature build, written for clients, cross-functional humans, and external AI prototyping tools (v0, Lovable, bolt.new).

## What it produces

A consistently structured `PRD.md` covering:

- **Overview + AI Build Summary** — a machine-readable imperative brief external AI tools can build from
- **Goals & Anti-goals** — one measurable target outcome, and what success explicitly does NOT include
- **Feature Map** — an index table over per-feature artifacts (design doc, acceptance contract) that fills in as each feature moves through your engineering pipeline; user stories and acceptance criteria are never duplicated at the product level
- **Proposed Experience** — screens with mandatory empty/error/loading states, interaction model, accessibility notes
- **Component Inventory, Data Models (TypeScript), API Surface, State Management Map, File Structure** — precise enough to be a build brief without further clarification
- **Tech Stack deviations only** — defaults come from your own rules files; only departures get documented, each with a rationale
- **Rollout** — MVP scope, phase 2+ ideas, client/stakeholder sign-off

## Where it fits

`/prd` briefs humans and machines at the *product* level; per-feature engineering rigor is delegated:

```
/discovery → /prd (product umbrella) → per feature:
                                        brainstorming → /acceptance → plans → TDD → verification
```

It consumes an existing `/discovery` output (JTBD, target outcome) rather than re-interviewing, and pairs with [discovery-skill](https://github.com/fernandoleyra/discovery-skill) for evidence-based discovery and [acceptance-skill](https://github.com/fernandoleyra/acceptance-skill) for per-feature testable contracts.

## Install

```bash
mkdir -p ~/.claude/commands
curl -fsSL https://raw.githubusercontent.com/fernandoleyra/prd-command/main/prd.md \
  -o ~/.claude/commands/prd.md
```

Then invoke with `/prd [product name]` in any Claude Code session.

## License

MIT
