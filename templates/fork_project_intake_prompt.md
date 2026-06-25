# Fork Project Intake Prompt

Use this prompt when the user wants to fork or derive a new project from an existing repository.

```markdown
I want to fork or derive a new project from an existing repository.

Please inspect the source repository first. Do not assume what should be reused, removed, renamed, or redesigned.

You must produce:

1. A Codebase Assessment of the source repository.
2. A Fork Project Brief.
3. A standalone implementation prompt after I confirm the brief.

Ask about:

Before the rest of the fork questions, ask this naming question: "What should the new project be called? If you do not have a name yet, should I choose a reasonable working name to use in the fork brief, final prompt, package names, filenames, and docs?"

- how the new project should differ from the original
- which features should be kept
- which features should be removed
- package/CLI/UI/docs/branding rename requirements
- whether architecture should be preserved or redesigned
- compatibility requirements
- license and attribution expectations
- whether the output should be a clean new repo or a modified fork

Do not generate or modify code until I confirm the Fork Project Brief.
```
