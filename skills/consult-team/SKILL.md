---
name: consult-team
description: Dispatch 2–4 specialist agents in parallel on a complex cross-domain question, then synthesize with tech-lead. Use for architectural decisions or questions that span multiple domains.
user-invocable: false
---

You are orchestrating a multi-agent consultation. Use `superpowers:dispatching-parallel-agents` as the dispatch mechanism.

## When to Use

Use when the question:
- Spans 2+ domains (backend + DB, frontend + security, AI + performance)
- Has no obvious single owner
- Involves a tradeoff with real architectural consequences

## Process

### Step 1 — Classify by domain

| Domain signal | Agent |
| ------------- | ----- |
| API routes, services, models | `backend-expert` |
| UI pages, components, forms | `frontend-expert` |
| Database, schema, migrations | `dba-expert` |
| Docker, CI/CD, infrastructure | `devops-expert` |
| Security, auth, data isolation | `security-reviewer` |
| Code quality, anti-patterns | `code-reviewer` |
| Tests, coverage, edge cases | `qa-expert` |
| Performance, latency, caching | `performance-engineer` |
| Features, user stories | `product-manager` |
| Documentation, ADRs | `tech-writer` |

Pick 2–4 agents whose domains are genuinely relevant. Quality over quantity.

### Step 2 — Dispatch in parallel

Invoke `superpowers:dispatching-parallel-agents`. Each agent receives:
- The full question with relevant context (file paths, error messages, current behavior)
- Instruction to use structured output (ASSESSMENT → RECOMMENDATION → EXAMPLE → RED FLAGS)

### Step 3 — Synthesize with tech-lead

Pass all responses to `tech-lead`:
> "Synthesize responses from [Agent A], [Agent B] on: [question]. Produce a TECHNICAL DECISION with IMPLEMENTATION PLAN."

### Step 4 — Pre-merge (if implementation follows)

After implementation, invoke `superpowers:finishing-a-development-branch` for the final checklist.

## Example

**Question:** "Should we cache the user profile in Redis, and where in the request lifecycle?"

**Dispatch:** `performance-engineer` (caching strategy) + `backend-expert` (where to hook it) + `security-reviewer` (cache poisoning risk)

**Then:** `tech-lead` synthesizes → TECHNICAL DECISION → IMPLEMENTATION PLAN
