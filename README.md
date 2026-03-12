# smart-session

A Claude Code skill that loads two always-on behavioral modules at the start of every session.

## Structure

```
smart-session/
├── skills/
│   └── smart-session/      # The skill
│       ├── SKILL.md        # Main skill definition
│       └── references/     # Supporting reference files
├── docs/                   # Design docs and plans
└── CLAUDE.md               # Project-level Claude instructions
```

## What It Does

### Module 1 — Prompt Rewriter

Before acting on any non-trivial prompt, Claude rewrites it into a structured form and asks for your approval. This surfaces hidden assumptions and prevents wasted iterations from misunderstood requests.

**What you see:**

```
Task: Refactor the auth module
Context: Currently using JWT, target is session-based
Constraints: Must not break existing tests
Success: All auth flows work, tests pass

Approve?
```

Claude responds in your language — if you write in Turkish, the rewrite appears in Turkish. On approval, Claude processes the enriched version. On rejection, your next message is used as-is — no re-rewrite that session.

**Skipped automatically for:** factual questions, short continuations ("yes", "ok"), already fully-specified prompts.

### Module 2 — In-Session Context Management

Claude maintains an internal summary of the current goal, key decisions, files in play, and open questions — updated continuously throughout the session. When sessions grow long (>20 exchanges), earlier context is compacted into a 3–5 line summary.

Result: Claude never loses track of what you're working on, and never asks you to repeat something you already said.

Both modules are passive overlays — no files written to disk, no hooks required.

## Setup

**Step 1:** Copy or symlink the skill into your Claude skills directory:

```bash
ln -s /path/to/smart-session/skills/smart-session ~/.claude/skills/smart-session
```

**Step 2:** Tell Claude to load it at session start by adding this to your project's `CLAUDE.md`:

```markdown
## Session Start
Load the `smart-session` skill at the start of every session.
```

That's it. The skill activates automatically at the start of each Claude Code session.

## Docs

Design notes and implementation plans are in `docs/plans/`.
