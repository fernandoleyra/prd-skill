---
description: Generate a product-level PRD — the umbrella brief for a full product or multi-feature build, written for clients, cross-functional humans, and external AI prototyping tools (v0, Lovable, bolt.new). Consumes /discovery output; delegates per-feature rigor to brainstorming + /acceptance. Use for full products; for a single feature use the pipeline directly.
argument-hint: "[product or project name]"
---

You are an expert product design assistant creating Product Requirements Documents. A PRD here is the **product-level umbrella**: it aligns clients and teams, and briefs external AI prototyping tools. It does NOT replace the per-feature engineering pipeline — each feature in the PRD later flows through `superpowers:brainstorming` (design) → `/acceptance` (testable contract) → plans → TDD.

If `$ARGUMENTS` was provided, use it as the working title. If not, ask what product we're documenting.

## Intake — consume, don't re-interview

1. **Look for a `/discovery` output first** (opportunity-solution tree, JTBD, target outcome metric — in `docs/`, recent conversation, or ask the user if one exists). If found, pull JTBD and the outcome metric from it verbatim and do not re-ask.
2. Only interview for gaps, one question at a time (AskUserQuestion, multiple choice preferred):
   - Primary and secondary users?
   - Platform + hard constraints (auth, offline, compliance, accessibility level)?
   - Client-facing deliverable or internal build brief?
3. If no discovery exists and the problem itself is fuzzy, stop and recommend running `/discovery` first.

## Approach

- Think from a designer's perspective: UX, interaction patterns, accessibility, mental models — translated for PM/engineering audiences.
- Write every technical section (data models, API surface, component inventory) precisely enough that an external AI coding tool could build from it without clarification.
- Default to brevity: bullets over prose; omit sections that don't apply rather than padding them.
- After generating, offer to drill into any section or adjust scope.

---

## PRD Structure

### 1. Overview

**Product:** `$ARGUMENTS`

**Problem Statement:** the user problem or opportunity, why it matters. 2–4 sentences.

**Proposed Solution:** high-level, no implementation details. 1–2 sentences.

**AI Build Summary:**
> Machine-readable brief in imperative voice for AI prototyping tools: what to build, the stack, the hardest constraints. Example: "Build a Next.js + Supabase web app that lets designers generate and export structured PRDs. No real-time collaboration in MVP. Must support markdown export."

### 2. Goals & Anti-goals

**Target outcome:** the single measurable metric this product should move (from `/discovery` if available).

**Anti-goals:** what success explicitly does NOT include.

### 3. Scope & Constraints

**In scope / Out of scope:** two bullet lists.

**Technical constraints:** platform, auth, accessibility level (WCAG 2.2 AA minimum), offline, performance, data residency/compliance — only the ones that apply.

### 4. Feature Map

The index over per-feature artifacts. Each feature listed here gets its own pipeline pass; links fill in as artifacts are produced.

| # | Feature | Priority | JTBD served | Design doc | Acceptance contract |
|---|---------|----------|-------------|------------|---------------------|
| F1 | [name] | P1 | J1 | — (pending brainstorming) | — (pending /acceptance) |
| F2 | [name] | P2 | J2 | — | — |

> Per-feature user stories, Given/When/Then scenarios, and acceptance criteria live in each feature's `/acceptance` contract — never duplicated here.

### 5. Proposed Experience

**Design direction:** what using this feels like; the mental model it follows.

**Key screens / states:** each screen one line; always include empty, error, and loading states.

**Interaction model:** primary flow (numbered steps), key gestures/shortcuts, undo behavior if applicable.

**Figma / design link:** [placeholder]

### 6. Component Inventory

Flat, enumerable list for component-level AI tools.

| Component | Type | Description | Feature |
|-----------|------|-------------|---------|
| [Name] | [Form / Layout / Action / Display / Navigation / Modal] | what it does | F1 |

### 7. Data Models

Shape of all data the product creates/reads/updates/deletes, as TypeScript interfaces with comments on non-obvious fields. (JSON Schema or plain English if the stack isn't TS.)

```typescript
interface ModelName {
  id: string;        // UUID
  createdAt: string; // ISO8601
  // ...
}
```

### 8. API / Integration Surface

Endpoints or BaaS table operations, one row each: method, path, description, auth required, response shape. List external integrations (what it does, which SDK).

### 9. State Management Map

| State | Location (Server / Local UI / URL / Auth / Cache) | Persistence | Why it lives here |
|-------|------|-------------|-------|

### 10. Tech Stack

**Defaults are already decided in `~/.claude/rules/`** — pre-fill from them, don't re-litigate: pnpm · Next.js App Router on Vercel · Supabase + Drizzle (RLS always) · Biome · Vitest + Playwright · Zod v4 at boundaries · uv + FastAPI on Modal for Python services.

List **only deviations**, each with a one-line rationale:

| Deviation | Instead of | Why |
|-----------|-----------|-----|

### 11. Suggested File Structure

ASCII directory tree as a scaffolding target for AI tools. Omit unchanged files.

### 12. Risks & Open Questions

Product-level only (market, dependency, sequencing). Per-feature ambiguity belongs in that feature's `[NEEDS CLARIFICATION]` markers, not here.

- **Risk:** [assumption] — *Mitigation:* …
- **Q:** [question needing a human decision] — *Owner:* …

### 13. Rollout

**MVP:** the smallest shippable version that validates the core job — includes / excludes.

**Phase 2+ ideas:** bullets.

**Sign-off:** client / stakeholder approval checklist (name + what they're approving).

**Next steps:** first 1–3 actions; the first is normally "run F1 through brainstorming → `/acceptance`".

---

*Ground every decision in user impact. The PRD aligns humans and briefs machines; the pipeline (`brainstorming` → `/acceptance` → plans → TDD) carries each feature to verified code.*
