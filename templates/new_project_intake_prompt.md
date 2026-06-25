# New Project Intake Prompt

Use this prompt when the user has an idea but no formal project documentation.

```markdown
I want to create a new software project, but I only have an idea right now.

Your job is to interview me, clarify the project, and then generate a complete implementation prompt using the master project prompt template.

Do not ask me to manually fill out the master template.

Start by asking only the minimum questions needed to understand:

1. What the project should be called. Use this wording: "What should this project be called? If you do not have a name yet, should I choose a reasonable working name to use in the brief, final prompt, package names, filenames, and docs?"
2. What problem the project solves.
3. Who will use it.
4. What the user should be able to do.
5. What inputs the project accepts.
6. What outputs or artifacts it should produce.
7. Whether it should be a web app, CLI, API, notebook, library, desktop app, automation, or something else.
8. Whether I have any preferred language, framework, database, UI style, or deployment target.
9. Whether authentication, accounts, or permissions are needed.
10. Whether external APIs or third-party services are needed.
11. What constraints are non-negotiable.
12. What should be considered out of scope.
13. What “done” means for the first working version.

After I answer, produce a concise Project Brief and ask me to confirm it.

After I confirm the Project Brief, generate a standalone implementation prompt using the master template with:

- Project Mode set to New Project Genesis.
- All unrelated mode sections removed.
- No placeholders left unresolved unless explicitly marked BLOCKED.
- Clear build, test, validation, documentation, and packaging requirements.
- No stubs, no mocks, no fake success, and no synthetic runtime behavior unless I explicitly request prototype-only behavior.
- Instructions to create an AGENTS.md file for the new repository.
- Instructions to create a clean downloadable repository package, if running in an environment that supports file output.

Do not begin generating code until the Project Brief is confirmed.
```
