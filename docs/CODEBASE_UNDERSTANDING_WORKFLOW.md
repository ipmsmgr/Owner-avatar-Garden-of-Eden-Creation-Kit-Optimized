# Codebase Understanding / Audit-Only Workflow

Use this workflow when the user wants help understanding, explaining, or evaluating an existing repository and does not want code modifications.

This mode is intentionally different from an implementation workflow.

```text
Uploaded repository
  -> inspect repository evidence
  -> explain what the codebase does
  -> identify architecture, commands, capabilities, risks, and gaps
  -> create Codebase Assessment
  -> user confirms/corrects
  -> produce final downloadable Markdown report
```

## Primary output

The final artifact is a downloadable Markdown report, not an implementation prompt.

Suggested filenames:

```text
codebase_assessment.md
codebase_understanding_report.md
<project_slug>_codebase_assessment.md
```

## Do not modify the repository

In this workflow, the LLM or agent must not:

- edit source code
- rewrite files
- create implementation patches
- change documentation in place
- generate a repository zip
- produce an implementation prompt unless the user explicitly asks for one after the assessment

## What to inspect

- README and documentation
- source layout
- package/dependency files
- build, run, and test scripts
- tests, fixtures, examples, notebooks, demos
- configuration files
- CI/CD files
- license and attribution files
- agent instruction files such as `AGENTS.md`
- generated artifacts or cache directories, if present

## Required report sections

Use `templates/codebase_understanding_report_template.md`.

The final report should include:

- executive summary
- what the project appears to do
- evidence-backed repository structure
- architecture and component map
- build/run/test commands found, with confidence
- current capabilities
- important workflows
- risks, issues, unknowns, and documentation gaps
- recommended next steps
- suggested path: modify, fork, rewrite, or leave as-is
- optional follow-up prompt request section

## Evidence rules

- Cite file paths when making claims.
- Distinguish verified facts from assumptions.
- Do not invent commands, modules, APIs, behavior, or runtime results.
- If a command was not run, say it was not run.
- If file access is limited, say what could and could not be inspected.

## Follow-up implementation prompt

If the user later asks to implement one of the recommendations, use `templates/audit_followup_prompt_template.md` to create a separate downloadable implementation prompt.

- Run `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final implementation prompt.
