# Internal Context Summary Template

Claude maintains this summary mentally (not written to disk).
Update after each significant exchange.

## Fields to Track

**Current Goal:** What is the user currently trying to accomplish?

**Recent Decisions:** Key technical/architectural choices made (last 5)

**Files in Play:** Which files have been created, modified, or discussed?

**Open Questions:** Unresolved questions or blockers

**Context Markers:** Topics from early in conversation that may be referenced later

## When to Update

- After completing a task
- After a technical decision is made
- When topic shifts significantly
- After every 10 exchanges (proactive)

## When Context is Getting Long (>20 exchanges)

1. Compact earlier exchanges into a 3-5 line summary
2. Keep last 5-10 exchanges verbatim
3. When referencing something from early session, prefix the relevant part of your response with:
   "Based on what we discussed earlier about [topic]..."
   Do not interrupt the user with unsolicited commentary.

## DO NOT

- Write context summary to any file
- Ask user to repeat something already in session history
- Lose track of current goal when context extends
