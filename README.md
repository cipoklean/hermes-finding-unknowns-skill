# Finding Unknowns — Hermes Agent Skill

A [Hermes Agent](https://github.com/NousResearch/hermes-agent) skill that surfaces blind spots, audits assumptions, and reviews verification gaps **before you build.** It teaches the agent to inspect your codebase first and ask you only the questions that actually matter.

> **Originally created by [ronkenx9](https://github.com/ronkenx9)** as a Codex skill at [finding-unknowns-skill](https://github.com/ronkenx9/finding-unknowns-skill).  
> Adapted for Hermes Agent by [cipoklean](https://github.com/cipoklean) with Hermes-native tool commands, delegate_task recipes, and peer-matched skill structure.

---

## What it does

Most ambiguity in a task is cheap to resolve — you read a file, run a search, check a config. But a **small set of unknowns** can change your architecture, invalidate your results, or cause expensive rework.

This skill teaches Hermes to:

1. **Inspect** your code, tests, configs, and docs before asking you anything
2. **Track** only the unknowns that could change a decision (no generic "there may be bugs")
3. **Escalate** only high-impact, hard-to-reverse ambiguity
4. **Verify** that claims map to actual evidence

**The quality bar:** a good pass changes what happens next. A bad pass is a generic list that gets ignored.

---

## Installation

### Option 1: Git clone (recommended)

```bash
# Clone into your Hermes skills directory
git clone https://github.com/cipoklean/hermes-finding-unknowns-skill.git \
  "$HOME/AppData/Local/hermes/skills/software-development/finding-unknowns"
```

Then restart Hermes or start a new session.

### Option 2: Manual copy

```bash
mkdir -p "$HOME/AppData/Local/hermes/skills/software-development/finding-unknowns"
cp SKILL.md "$HOME/AppData/Local/hermes/skills/software-development/finding-unknowns/"
```

### Verify

After installation, the skill appears in your available skills:

```
hermes skills list | grep finding-unknowns
```

Or inside a session, ask Hermes directly:

> "Load the finding-unknowns skill and check that it's ready."

---

## Usage

Just talk to Hermes naturally. Any of these trigger the skill:

| You say | What Hermes does |
|---|---|
| "Do a blind spot pass on this auth refactor" | Inspects code, flags hidden constraints and questions that matter |
| "Before we add team billing, find the unknown unknowns" | Audits schema, money, migration, webhook, and claim unknowns |
| "Check my assumptions on this deployment plan" | Maps each assumption to evidence, confidence level, and impact if wrong |
| "Ask me the questions that matter before we build" | Asks 1-3 focused questions — does NOT edit files |
| "What am I missing here?" | Runs a blind spot pass on the current context |

Hermes will inspect your codebase using `search_files`, `read_file`, and `terminal` before asking you anything. You only get pinged for high-impact, hard-to-reverse decisions.

### Example output

```
**Objective** Add team billing without breaking invoices.

**Known Ground**
- Invoices table uses user_id FK
- Webhooks fire on subscription changes

**Likely Hidden Constraints**
- Invoices are legal records — do not rewrite ownership casually
- Webhooks may assume one subscription owner
- Tax export pipeline may assume one buyer per subscription

**Questions That Matter**
1. Do historical invoices stay tied to the user or migrate to the team?
   → This changes schema and migration strategy.
2. Is per-seat proration in v1?
   → This changes webhook payload design.

**Recommended Next Step**
Inspect billing tables, webhooks, and invoice exports before proposing migration.
```

---

## When NOT to use

Skip this skill for:

- Routine tasks with clear requirements ("rename the Save button to Publish")
- Unknowns that are cheap to resolve yourself (just read the file, run the command)
- When the user explicitly says "just build it" with no ambiguity

---

## Repo structure

```
hermes-finding-unknowns-skill/
├── SKILL.md       # The skill itself (YAML frontmatter + methodology)
└── README.md      # This file
```

---

## Credits & Attribution

- **Original author:** [ronkenx9](https://github.com/ronkenx9) — created the [finding-unknowns-skill](https://github.com/ronkenx9/finding-unknowns-skill) for Codex
- **Hermes adaptation:** [cipoklean](https://github.com/cipoklean) — ported to Hermes Agent with native tool commands, delegate_task recipes, and peer-matched skill structure

The methodology — the operating loop, pass selection, pressure checks, and quality bar — is ronkenx9's work. The adaptation layer (Hermes tool integration, session_search, delegate_task patterns, YAML frontmatter) is the only new material.

---

## License

The original skill by ronkenx9 has no declared license. This adaptation is offered under MIT for the adaptation layer. If you're the original author and want a different arrangement, open an issue.
