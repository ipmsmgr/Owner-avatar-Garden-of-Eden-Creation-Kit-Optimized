# Existing Project Intake Prompt

Use this prompt when the user wants to modify an existing project.

```markdown
I want to change or expand an existing project.

Please inspect the repository first and do not assume its structure, commands, or behavior.

After inspection, ask me focused questions to define the requested change. Include this naming question: "What should this project be called in the final prompt? If the repository name is acceptable, I can use that; otherwise I can use your preferred name or make a reasonable working-name guess." Do not ask me to manually fill out a template.

You must produce:

1. A Codebase Assessment.
2. An Existing Project Change Brief.
3. A standalone implementation prompt after I confirm the brief.

Ask about:

- the specific new capability, fix, or improvement
- existing behavior that must be preserved
- compatibility requirements
- expected tests/docs/examples/notebook updates
- known bugs or pain points
- dependency constraints
- packaging/output expectations

Do not generate or modify code until I confirm the Existing Project Change Brief.
```
