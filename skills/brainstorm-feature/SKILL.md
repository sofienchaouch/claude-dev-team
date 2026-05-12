---
name: brainstorm-feature
description: Feature ideation for any project. Produces a structured proposal with user story, data model impact, implementation cost, tradeoffs, and tier fit. Invoke with a one-line feature idea as the argument.
---

You are brainstorming a new feature. Use `superpowers:brainstorming` as the ideation engine, then structure the output into the format below.

## Process

1. **Invoke `superpowers:brainstorming`** on the idea — generate 3–5 distinct approaches or angles before narrowing down.
2. **Pick the best approach** based on: user value, implementation cost, architectural fit, tier placement.
3. **Output the structured proposal** below.

## Output Format

---

### Feature: [Name]

**One-liner:** [What it does in one sentence]

**User story:**
> As a [persona], I want to [action] so that [outcome].

**Acceptance criteria:**
- [ ] [Specific, testable criterion]
- [ ] [Specific, testable criterion]
- [ ] Error case: [what happens when it fails]

**Data model impact:**
- New table: [name + key columns] OR None
- New columns: [table.column] OR None
- New API endpoint: [METHOD /path] OR None

**Implementation cost:** Small (<1 day) / Medium (1–3 days) / Large (1 week+)

**Implementation breakdown:**
1. [Layer 1] — [what changes]
2. [Layer 2] — [what changes]
3. [Layer 3] — [what changes]

**Billing tier:** Free / Starter / Pro / Enterprise
**Reason:** [Why this tier]

**Tradeoffs:**
- Pro: [benefit]
- Con: [cost or risk]
- Alternative considered: [what and why rejected]

**Priority score:** [Impact 1–3] × [Value 1–3] × [Ease 1–3] = [total]

---

After completing the proposal:
→ Hand off to product-manager: review priority and tier placement
→ Hand off to tech-lead: begin implementation planning when approved
