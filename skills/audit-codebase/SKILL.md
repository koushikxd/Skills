---
name: audit-codebase
description: Read-only audit that finds what to simplify, delete, or speed up in a codebase, tries to disprove every finding before reporting it, and writes hand-off briefs for the ones you pick.
disable-model-invocation: true
argument-hint: "(optional) folder, feature, or concern to focus on"
---

# Audit codebase

Find what this project could simplify, improve, or make more efficient.

Every finding must **survive hand-off**: a skeptical engineer who gets it cold, with only the repo to check it against, implements it instead of sending it back. A short list that survives beats a long one that gets argued with.

The audit is read-only. Put scratch scripts and reproductions in a temp directory outside the repo.

Audit the whole project unless the user's argument narrows it.

## Step 1: Map

Read the agent docs, the README, any decision records, and the package manifests. Then write down:

- **Areas**: the slices you will audit, such as one feature, one package, or the server's data layer.
- **Ground facts**: whatever changes the answers later. Framework versions, compilers and build plugins that are on or off, and libraries already installed.
- **Existing checks**: run the project's own dead-code and lint scripts if they work as installed. If one does not run, say so in the report.

**Done when** every source directory belongs to one area or is named as out of scope.

## Step 2: Look

Before asking how to improve something, ask whether it needs to exist at all. Then put these questions to each area, skipping those that do not fit the stack:

- What are we hand-rolling that the platform, the language's standard library, modern CSS, or a dependency we already use would handle?
- What are we solving with JavaScript that CSS could solve entirely?
- Where do we have unnecessary state, effects, refs, or memoization?
- Where can we avoid expensive computation, unnecessary re-renders, or layout thrashing?
- Where do we make repeated, oversized, or unused requests and queries?
- Which components, abstractions, and utilities are more complex than they need to be?
- Where does one fact live in two places: duplicate types, schemas, validation, or parallel systems doing the same job?
- Where are we fighting the framework instead of using its built-in features?
- Where could immediate feedback, optimistic updates, or preventing layout shifts make it feel faster?
- What code could we delete without changing the user experience?

Prefer simple, explicit, readable code over clever solutions. Leave out premature optimization and new abstractions with one user.

On a large project, give each area to its own read-only subagent if you can, with these questions, the ground facts, and the Step 3 tests. What comes back is a list of **candidates**, not findings.

**Done when** every area has an answer to every question that fits: a candidate with file and line, or "nothing found".

## Step 3: Refute

Try to **refute** each candidate. Open the cited code yourself, even when a subagent reported it as verified. Each test needs a **receipt**: a file and line, a commit, a doc, or command output.

1. **Is it real?** Trace the path from a trigger to the effect, and name the action or input that causes it. Reproduce it when that is cheap. Counts come from a command.
2. **Is it deliberate?** Search `git log -S` and `git blame`, comments, docs, decision records, and tests that assert the behavior. When there is a reason, report only the part the reason does not cover.
3. **Who depends on it?** List every caller and consumer, including other packages, config, string references, and other users' sessions.
4. **Does the replacement deliver?** Open the installed version's source or docs and confirm each benefit you claim. Check whether the repo already has a helper for it.
5. **What does it cost?** Name what users would see change or lose, and what gets slower, bigger, or harder.
6. **Is it the right end state?** If the thing around it should be replaced or removed, report that instead of the patch.

Example of test 2: a sleep before rethrowing a rate-limit error looks pointless, since the call fails anyway. The commit that added it says the sleep spaces out the job queue's retries. The finding shrinks from "remove the wait" to "the wait has no upper limit".

A performance claim also needs a measurement, or a count of the work done (renders, requests, rows). Label anything else an estimate.

Give each candidate one verdict:

- **Proven**: it passed all six tests.
- **Reduced**: only part of it passed. Rewrite it as that smaller claim, which is now Proven.
- **Unproven**: a test could not be settled. Name the check that would settle it.
- **Rejected**: a test killed it.

When there are more candidates than you can test, test in order of impact and mark the rest Unproven.

**Done when** every candidate has a verdict, and every Proven one has a receipt for each test.

## Step 4: Report

Reply in chat. Open with how many findings are Proven, the few that matter most in one line each, and what you ran versus only read.

Then use these sections, in this order, leaving out empty ones. Sort each by impact, and number findings continuously across sections so the user can pick by number.

1. **High impact**
2. **Code to delete, nothing changes for users**: a table of what, where, and size
3. **Built-ins instead of hand-rolled code**
4. **Simpler structure**: state, abstractions, and duplicated sources of truth
5. **Making it feel faster**
6. **Smaller items**
7. **Not worth changing**: things that look wrong but are right, each with its reason. Include Rejected candidates someone is likely to raise again.
8. **Unproven**: each with the check that would settle it
9. **Open decisions**: choices that belong to the user, each with your recommendation

Sections 1 to 6 hold Proven findings only. Each one states, in plain words:

- what happens today and who notices, with file and line
- the fix and its rough size
- the receipt that settled it, such as the commit, the caller list, or the measurement
- what it costs, or "no visible change"

End by asking which numbers to hand off, and suggest an order.

**Done when** every candidate is in the report or was Rejected, and `git status` matches how you found it.

## Step 5: Hand off

When the user picks findings, read [`HANDOFF.md`](HANDOFF.md) and write the briefs. An Unproven pick goes through Step 3 first.
