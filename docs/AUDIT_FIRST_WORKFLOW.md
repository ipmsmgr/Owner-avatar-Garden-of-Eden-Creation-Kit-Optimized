# Audit / Evaluation First Workflow

Use this workflow when the user wants to understand an existing project before deciding what to build, change, fork, or document.

This workflow can end in either:

1. an audit/understanding-only report, or
2. a follow-up implementation prompt after the user confirms they want changes.

## Goal

Produce a grounded assessment of the codebase, its architecture, capabilities, risks, gaps, and recommended next steps.

## Flow

```text
Repository uploaded
  -> inspect repository
  -> identify stack and structure
  -> evaluate capabilities and risks
  -> produce Codebase Assessment
  -> ask whether user wants report only, implementation, fork, docs, tests, or cleanup next
```

## What to inspect

- README and docs
- source layout
- dependency files
- build/test scripts
- tests and fixtures
- examples/notebooks/demos
- generated artifacts
- CI/CD configuration
- security-sensitive files
- license and attribution

## Audit output

Use `templates/codebase_assessment_template.md` during the assessment stage.

If the user only wants understanding/evaluation, use `templates/codebase_understanding_report_template.md` for the final downloadable Markdown artifact.

If the user wants implementation after the audit, use `templates/audit_followup_prompt_template.md` or the appropriate implementation shell to create a final standalone prompt.

The assessment should include:

- what the project appears to do
- evidence for that conclusion
- architecture summary
- build/test/run commands found
- likely extension points
- risks and unknowns
- documentation gaps
- test gaps
- packaging/cleanliness issues
- recommended next steps

## Rules

- Cite files or paths when making claims.
- Distinguish verified facts from assumptions.
- Do not propose large rewrites unless justified.
- Do not implement changes during audit unless the user explicitly asks.
- Do not force an implementation prompt if the user only wants to understand the codebase.

- Run `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final implementation prompt.
