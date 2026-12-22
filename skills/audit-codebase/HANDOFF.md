# Hand-off briefs

A brief goes to an agent or engineer who has the repo but has not seen the audit. Put everything they need in it.

## Before writing

- **Check it again.** Reopen the cited lines on the current branch. If the code moved, update the brief. If the problem is gone, tell the user and drop it.
- **Settle open decisions.** A pick that depends on one waits for the user's answer.
- **Group by files.** Findings that touch the same files share a brief, so parallel work does not collide. Name any brief that must land before another.

## Template

```markdown
# <What changes, in plain words>

## Problem
<What happens today, what triggers it, who notices. File and line.>

## Evidence
- Real: <trace, reproduction, or measurement>
- Intent: <what history, docs, and tests say about why it is this way, or "searched X and Y, no reason found">
- Used by: <every caller and consumer>
- Replacement: <what was checked, in which installed version>

## Proposed fix
<The approach and its rough size. Existing helpers to reuse.>

## Must stay the same
<Behavior, tests, and consumers this must not break.>

## Accepted cost
<What the user agreed to lose or change, or "none".>

## Done when
<The check that fails or shows the problem now and passes after the fix.>

## If the evidence is wrong
Confirm the problem in the code before changing anything. The problem is
checked fact; the fix is a proposal, so use a simpler one if you find it.
If the evidence does not hold, stop on that item and report what you found,
with file, line, or commit. If part of it holds, fix that part and say what
you left out.
```

With several findings in one brief, repeat Problem through Done when for each.

**Done when** every section is filled from a receipt and every picked finding is in exactly one brief.

## Delivering

Give the briefs in chat, or save or launch them where the user asks. When an implementer sends a finding back, check their evidence against the code, then tell the user which side holds.
