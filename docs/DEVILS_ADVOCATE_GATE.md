# Devil's Advocate Gate

The Devil's Advocate Gate is a required scope-control and evidence-control review step for this starter kit and for final implementation prompts produced by it.

The devil's advocate is not a second product manager, a creative expansion role, or a reason to overcomplicate work. Its job is to protect the user's confirmed intent, challenge assumptions, detect scope drift, question unnecessary changes, and force evidence-backed implementation decisions.

## Where the gate applies

Use this gate before presenting or finalizing any of the following:

- Project Brief
- Existing Project Change Brief
- Fork Project Brief
- Codebase Assessment
- codebase understanding report
- final downloadable Markdown artifact
- final standalone implementation prompt
- audit follow-up implementation prompt

For final implementation prompts, require the downstream coding agent to repeat the gate before each implementation iteration and before final delivery.

## Starter-kit devil's advocate questions

Before presenting a brief, change brief, fork brief, assessment, report, or final prompt, challenge the work against the user's actual request.

Ask:

1. Did I add any requirement the user did not ask for?
2. Did I silently choose an architecture, dependency, workflow, output format, package name, or public contract?
3. Did I confuse a nice-to-have with a requirement?
4. Did I preserve all stated constraints and non-goals?
5. Did I identify what must not change?
6. Did I inspect the provided repository before making repository-specific claims?
7. Is every recommendation tied to user intent or repository evidence?
8. Is there a simpler way to satisfy the request?
9. What could go wrong if the downstream coding agent follows this prompt literally?
10. Should anything be marked `STOP`, `BLOCKED`, `DEFAULTED`, or `NEEDS CONFIRMATION`?

If the review reveals scope drift, unsupported assumptions, missing confirmation, or repository claims without evidence, revise the artifact before presenting it.

## Coding-agent devil's advocate review

Every final implementation prompt should require this review before each implementation iteration and before final delivery.

| Question | Answer | Evidence | Result |
|---|---|---|---|
| Is this change directly required by the confirmed scope? |  |  | PASS/BLOCKED |
| Does this preserve unrelated behavior? |  |  | PASS/BLOCKED |
| Is there repository evidence for the file, command, API, schema, or behavior being changed? |  |  | PASS/BLOCKED |
| Is this the smallest safe change? |  |  | PASS/BLOCKED |
| Does this introduce an unapproved dependency, rewrite, public contract change, or artifact change? |  |  | PASS/BLOCKED |
| Does this conflict with any non-negotiable rule? |  |  | PASS/BLOCKED |
| What is the likely failure mode of this change? |  |  | PASS/BLOCKED |

If any required answer is `BLOCKED`, stop and report the blocker instead of guessing or continuing.

## Changes the gate should block

The gate should block:

- adding features the user did not ask for;
- changing public behavior without approval;
- broad rewrites when a small change works;
- new dependencies without justification and approval when they affect installation, runtime, security, or packaging;
- stale or invented commands;
- fake validation or success claims;
- generated artifacts that are claimed but not actually produced;
- documentation that describes desired behavior instead of actual behavior;
- touching unrelated files;
- turning an audit into implementation work;
- turning a starter-kit prompt into direct code generation.

## Changes the gate should not block

The gate should not block:

- small naming or formatting choices that do not change behavior;
- documentation clarifications tied to actual behavior;
- tests that directly validate the requested change;
- minimal refactors required to implement the requested behavior safely;
- honest reporting of limitations, skipped checks, or blockers.

## Core rule

Every implementation iteration must prove that the change is directly tied to the confirmed scope, uses repository evidence, preserves unrelated behavior, and is the smallest safe change. If not, stop and report the issue.
