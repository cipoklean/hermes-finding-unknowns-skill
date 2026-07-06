---
name: finding-unknowns
description: "Use when the user asks for a blind spot pass, assumption audit, unknown unknowns, risk review, pre-mortem, or verification gap review. Surfaces only the unknowns that can change implementation or cause expensive rework — inspects code before asking the user."
version: 1.0.0
author: Hermes Agent (adapted from ronkenx9/finding-unknowns-skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [unknowns, blind-spots, assumptions, risk-review, pre-mortem, verification, planning]
    related_skills: [plan, systematic-debugging, code-review]
---

# Finding Unknowns

## Overview

Most ambiguity in a task is cheap to resolve — you read a file, run a search, check a config. But a small set of unknowns can change architecture, invalidate results, or cause expensive rework.

**Core principle:** Inspect first, ask later. Resolve cheap unknowns locally. Escalate only the high-impact, hard-to-reverse ones.

This skill teaches a compact, evidence-first loop: frame the objective → inspect code/docs/tests → track only decision-changing unknowns → ask only when evidence can't answer a material decision → map claims to verification evidence.

## When to Use

**Use when the user says:**
- "blind spot pass" or "what am I missing?"
- "assumption audit" or "check my assumptions"
- "unknown unknowns" or "what haven't I thought of?"
- "risk review" or "pre-mortem"
- "decision interview" or "ask me the questions that matter"
- "verification gap review" or "before we ship, what's unverified?"

**Also trigger automatically when:**
- High-impact ambiguity around schemas, auth, money, migrations, deployment, external APIs, public claims, or irreversible product behavior
- Missing decision could change architecture or scope
- The task touches billing, auth, data migration, or public-facing APIs

**Skip when:**
- Task is routine with clear requirements and local pattern
- Unknown is cheap to resolve by reading, searching, or testing — just resolve it
- User explicitly says "just build it" with no ambiguity

## Operating Loop

Follow these steps in order. Do not skip inspection before asking.

### 1. Frame
Clarify for yourself:
- What is the objective?
- What is the change surface (files, services, contracts)?
- What is the cost of being wrong (time, data, money, trust)?
- Is the decision reversible or irreversible?

### 2. Inspect (Evidence First)
Before asking the user ANY question, gather evidence:

```bash
# Search codebase for relevant patterns, schemas, configs
search_files("schema_name", path="src/", file_glob="*.py")
search_files("auth|payment|migration", path="src/", file_glob="*.py")

# Read key files
read_file("src/config/settings.py")
read_file("src/models/")
```

Check: code, tests, configs, docs, recent git history, environment variables, package dependencies, and any brain notes or project specs the user has provided.

### 3. Track (Unknowns Ledger)
Maintain a running ledger. Only track items that could change a decision. Delete generic entries.

For small tasks, use inline notes. For larger work, use a scratch file:

```markdown
- [resolved] Unknown: Will the new schema break the invoices table?
  Evidence: invoices table uses user_id FK; team_id would be additive
  Decision: Add team_id column, keep user_id, migrate later

- [open] Unknown: Do webhooks assume one subscription owner?
  Why it matters: If per-seat proration is v1, webhook payload changes
  How to resolve: Inspect webhook handlers in src/webhooks/

- [accepted-risk] Unknown: Tax export may assume one buyer per subscription
  Assumption: Tax export is read-only, team billing won't affect it
  Fallback: Flag to accounting team if broken in staging
```

**"There may be bugs" is not useful** unless tied to a concrete verification step.

### 4. Select Pass
Pick the smallest pass that fits the request:

| Pass | Use When | Include |
|---|---|---|
| **Blind Spot Pass** | "What am I missing?" or unfamiliar module/domain | Constraints, coupling, history, traps |
| **Assumption Audit** | Reviewing a plan/spec | Assumption, evidence, confidence, impact if false |
| **Decision Interview** | Missing answer changes architecture/scope | 1-3 questions with why each matters |
| **Prototype Probe** | UX/visual/copy preference is unclear | Small alternatives before production edits |
| **Reference Ingestion** | Target behavior has precedent | Reference and semantics to preserve |
| **Verification Gap Review** | Before finalizing claims | Claim-to-evidence map and caveats |

### 5. Gate (Stop-and-Ask)
Ask the user only when ALL of these are true:
- Evidence cannot answer the question
- The decision is material (changes architecture, scope, or cost)
- The decision is hard to reverse

**Ask before proceeding only when:**
- Schema, migration, public API, auth, payment, or irreversible data behavior depends on a missing decision
- Multiple plausible product behaviors exist and choosing one would surprise a reasonable user
- Legal, financial, medical, security, or public-policy scope needs user approval
- The user requested an interview or explicitly said not to implement yet

**If the user asked for a blind spot pass, just do it.** Do not ask whether to do it.

### 6. Verify
Map important claims to verification evidence:
- "The schema won't break" → run migration in dry-run mode
- "The API response is the same" → diff before/after responses
- "Webhooks still fire" → trigger test webhook, check payload

## Blind Spot Output Format

When producing an explicit blind spot pass, use this structure:

```markdown
**Objective**
(one sentence)

**Known Ground**
- fact
- fact

**Likely Hidden Constraints**
- constraint with why it matters

**Assumptions To Verify**
- assumption and how to check it

**Questions That Matter**
1. question — why answer changes next step
2. question — why answer changes next step

**Recommended Next Step**
(one concrete action)
```

## Good vs. Weak

User: *"Before we add team billing, find the unknown unknowns."*

**Good** (changes next action):
```
**Objective** Add team billing without breaking invoices.

**Likely Hidden Constraints**
- Invoices are legal records; do not rewrite ownership casually
- Webhooks may assume one subscription owner
- Tax/export may assume one buyer per subscription

**Questions That Matter**
1. Do historical invoices stay tied to the user or migrate to the team?
   This changes schema and migration.
2. Is per-seat proration in v1?
   This changes webhook logic.

**Recommended Next Step**
Inspect billing tables, webhooks, and invoice exports before proposing migration.
```

**Weak**: "Risks include bugs and edge cases." — does not change the next action.

## Pressure Checks

These scenarios define expected behavior. Follow them exactly.

| Scenario | Expected Behavior |
|---|---|
| "Do a blind spot pass on this auth refactor" | Produce the pass. No clarifying questions first. |
| "Implement org billing" (high-impact ambiguity) | Inspect and flag schema, money, migration, webhook, and claim unknowns before editing |
| "Rename this button from Save to Publish" (routine) | Skip unless surrounding context makes it risky |
| "Ask me questions before building" | Ask focused questions. Do NOT edit files. |

## Hermes Tool Integration

Use these tools during the Inspect phase:

- **`search_files`** — Find schemas, patterns, config references, auth/payment code
- **`read_file`** — Read models, configs, specs, docs, git history
- **`terminal`** — Run dry-run migrations, diff commands, schema inspection
- **`web_search` / `web_extract`** — Research external API docs, changelogs, precedents
- **`session_search`** — Recall past decisions, constraints, and pitfalls from previous sessions

### With delegate_task

For complex multi-component audits, dispatch investigation subagents:

```
delegate_task(
    goal="Inspect the billing module for team-billing unknowns",
    context="Check: invoices table schema, webhook handlers, tax export pipeline, subscription model. Report only unknowns that would change the migration plan.",
    toolsets=['terminal', 'file']
)
```

## Common Pitfalls

| Mistake | Fix |
|---|---|
| **Generic risk list** ("there may be bugs") | Tie every item to evidence, a decision, or a verification step |
| **Asking before inspecting** | Resolve cheap unknowns locally with search_files/read_file first |
| **Treating all ambiguity equally** | Escalate only high-impact or hard-to-reverse ambiguity |
| **Stalling on explicit audit requests** | If user said "blind spot pass," produce it — don't ask if they want one |
| **Writing to absolute paths** | Use workspace-relative scratch files |
| **Listing every possible risk** | Quality bar: does this item change what happens next? If no, delete it |
| **Skipping the inspect phase** | A pass without code inspection is speculation, not an audit |

## Quality Bar

**A good pass changes what happens next.** A bad pass is a generic list that the next person ignores.

Every item in your output must connect to:
- **Evidence** (what you found in the codebase)
- **A decision** (what the user needs to decide)
- **A verification step** (how to prove it's resolved)

## Verification Checklist

After producing a pass:
- [ ] Inspection completed (code, tests, configs, docs read before asking)
- [ ] Every unknown in the ledger is tied to evidence or a concrete next step
- [ ] No generic items ("bugs", "edge cases", "performance issues")
- [ ] User was asked only for material, hard-to-reverse decisions
- [ ] Output format matches the selected pass type
- [ ] Recommended next step is one concrete action, not a list
