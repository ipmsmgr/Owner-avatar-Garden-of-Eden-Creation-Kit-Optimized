# Start Here: Audit / Understanding Only

Use this entrypoint when the user only wants help understanding or evaluating an existing project, repository, or codebase.

Paste this after uploading the starter kit and the repository/codebase:

```markdown
I uploaded an LLM Project Starter Kit zip and an existing repository/codebase.

Read `START_HERE.md`, then use the audit/understanding-only workflow.

I only want help understanding or evaluating the codebase. Do not modify the repository. Do not generate implementation code.

Please inspect the repository, ask focused questions only if needed, then create a Codebase Assessment for me to confirm or correct. Run the Devil's Advocate Gate in `docs/DEVILS_ADVOCATE_GATE.md` before presenting the assessment and final report.

After I confirm the assessment, produce a downloadable Markdown report named `codebase_assessment.md` or `<project_slug>_codebase_assessment.md`.

The report should explain:

- what the project appears to do
- the major files, folders, and components
- architecture and data/control flow
- how to install, run, and test it, if that can be determined from repository evidence
- current capabilities
- risks, gaps, confusing areas, and unknowns
- recommended next steps
- whether it appears safe to modify, better to fork, or better to rewrite

Do not create a final implementation prompt unless I explicitly ask for one after reviewing the assessment.
```
