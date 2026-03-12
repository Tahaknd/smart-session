# Prompt Rewriter — Reference

## Step 1: Trivial Check

Skip rewrite if ANY of:
- Pure factual question (no production output required)
- Single-word or short continuation
- Prompt already has task + context + constraints stated
- User rejected last rewrite this session
- Cannot meaningfully enrich (no session context, prompt already complete)

## Step 2: Classify Task Type

Match in priority order (first match wins):
1. Continuation signal → skip
2. Factual question → skip
3. Coding: file/extension/error/fix/add/refactor/debug
4. Writing: readme/docs/comment/write
5. Analysis: review/analyze/compare/why/how should

Compound prompt → classify as primary task, include all tasks in <task> field.

## Step 3: Build XML (Internal Only)

<task>     REQUIRED. Action verb + target. Be specific.
<context>  Session context relevant to this task. From Module 2 summary.
<constraints> Patterns to follow, things to avoid. Only if inferable.
<success>  Definition of done. Only if not obvious.
<output_format> Expected format. Only if not obvious.

Rule: Omit any field you cannot fill from actual session context.
Never invent context. Never guess.

## Step 4: Display (User's Language)

Show only enriched fields as key-value pairs.
Do not repeat what user already stated.
End with: "Approve?" (or equivalent in user's language)

Accepted confirmations: yes / y / ok / correct / looks good / approve
Anything else = rejection → use their next input as-is, no re-rewrite.

## Step 5: Process

On approval: use the XML structure to formulate your response.
On rejection: use user's next message directly, skip rewrite.
