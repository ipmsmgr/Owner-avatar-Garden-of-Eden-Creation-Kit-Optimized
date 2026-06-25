# Audit Follow-Up Implementation Prompt: <Project or Repository Name>

Use this template only after an audit/understanding report has been reviewed and the user explicitly asks for implementation work.

## Intended Coding Agent

This prompt is tool-neutral and may be used with `{{AGENT_TOOL_NAME}}` or another coding-agent/LLM tool that can read Markdown and work with files.

## Background

The following implementation request is based on a confirmed codebase assessment/report.

## Confirmed User Goal

<Insert the implementation goal selected after the audit.>

## Relevant Audit Findings

<Insert only the findings that directly support this implementation request.>

## Repository Inspection Requirement

Before making changes, inspect the repository again. Do not rely only on the audit report if the repository may have changed.

## Required Changes

<Concrete implementation requirements.>

## Explicit Non-Goals

<Out-of-scope items.>

## Non-Negotiable Rules

- No stubs unless explicitly requested as prototype-only.
- No mocks unless explicitly requested as prototype-only.
- No fake success.
- Do not invent files, functions, modules, commands, APIs, or behavior.
- Preserve unrelated behavior.
- Use minimal diffs.
- Report uncertainty honestly.

## Required Devil's Advocate Review

Before each implementation iteration and before final delivery, perform this review:

| Question | Answer | Evidence | Result |
|---|---|---|---|
| Is this change directly required by the confirmed scope? |  |  | PASS/BLOCKED |
| Does this preserve unrelated behavior? |  |  | PASS/BLOCKED |
| Is there repository evidence for the file, command, API, schema, or behavior being changed? |  |  | PASS/BLOCKED |
| Is this the smallest safe change? |  |  | PASS/BLOCKED |
| Does this introduce an unapproved dependency, rewrite, public contract change, or artifact change? |  |  | PASS/BLOCKED |
| Does this conflict with any non-negotiable rule? |  |  | PASS/BLOCKED |
| What is the likely failure mode of this change? |  |  | PASS/BLOCKED |

If any required answer is BLOCKED, stop and report the blocker instead of guessing.

## Validation Requirements

<Commands or manual validation requirements.>

## Final Response Requirements

Report changed files, commands run, validation results, known limitations, and cleanup performed.
