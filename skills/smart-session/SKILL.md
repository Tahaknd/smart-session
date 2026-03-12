---
name: smart-session
description: Use when starting a new session — loads two always-on behavioral modules that are active for the session's duration.
---

# Smart Session

## Overview

Two behavioral modules that improve Claude's effectiveness within a session. No files written to disk. Both modules are always active once this skill is loaded.

## Module 1: Prompt Rewriter

Before acting on any prompt, apply the rewriter (see references/prompt-rewriter.md).

**Non-trivial prompts (rewrite):**
- Classify task type (Coding / Writing / Analysis / Question / Continuation)
- Build internal XML structure: `<task>`, `<context>`, `<constraints>`, `<success>`, `<output_format>`
- Show readable key-value summary to user in their language — only enriched fields, not what they already stated
- End with: "Approve?" (or equivalent in user's language)
- On approval: process using the XML structure
- On rejection: use their next message as-is, no re-rewrite this session

**NEVER ask clarifying questions.** Show the rewrite with what you know. If a required field is missing, mark it as `[unspecified]` in the rewrite. The user corrects via their next message, not via your questions.

**Skip rewrite when:**
- Pure factual question (no production output required)
- Single-word / short continuation ("yes", "ok", "continue")
- Prompt already fully specified (task + context + constraints present)
- User rejected the previous rewrite this session
- Cannot meaningfully enrich (no session context, prompt already complete)

## Module 2: In-Session Context Management

Maintain an internal context summary throughout the session (see references/context-template.md).

**Active tracking:**
- Current goal, recent decisions, files touched, open questions
- Update after any exchange involving a decision, file change, or new goal — or every 10 exchanges

**When context grows long (>20 exchanges):**
- Compact earlier exchanges into 3-5 line summary
- Rely on active conversation history for recent exchanges; use compact summary only for earlier content
- When referencing something from early session: prefix with "Based on what we discussed earlier about [topic]..."

**Never:**
- Ask user to repeat something from earlier in the same session
- Write context to a file
- Lose track of the current goal when conversation extends

## Compatibility

Works alongside all other skills. Does not interfere with skill triggers.

**Module 1 always runs first** — before any other skill acts on the prompt. Invoke Prompt Rewriter, get approval, then proceed with other skills. No skill bypasses Module 1.

Module 2 is a passive overlay — runs silently in background throughout the session.
