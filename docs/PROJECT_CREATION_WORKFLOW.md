# New Project Creation Workflow

Use this workflow when the user has a project idea but no existing repository.

## Goal

Turn a vague idea into a confirmed Project Brief and then into a standalone implementation prompt that a coding agent can use to create the repository.

## Starter-kit flow

```text
Plain-language idea
  -> focused intake questions
  -> Project Brief
  -> user confirmation/correction
  -> final downloadable implementation prompt
```

The starter kit does not create the repository. The final prompt tells the downstream coding agent how to create the repository, validate it, document it, apply the cleanliness gate, and package any requested artifacts.

## Intake guidance

Ask only enough questions to produce a first working version:

1. What should this project be called? If the user does not have a name yet, ask whether the LLM should choose a reasonable working name to use in the brief, final prompt, package names, filenames, and docs.
2. What problem does the project solve?
3. Who will use it?
4. What should the user be able to do?
5. What inputs does it accept?
6. What outputs should it produce?
7. Should it be a CLI, web app, API, library, notebook, desktop app, or something else?
8. Are there preferred technologies or technologies to avoid?
9. Does it need persistence, accounts, external APIs, auth, or deployment?
10. What is explicitly out of scope?
11. What means “done” for version 1?

## Defaulting policy

If the user does not know an answer, propose a default and label it as such.

Example:

```text
Default recommendation: start with a CLI plus a simple README because it is easier to test and expand. Please confirm or choose another interface.
```

## Implementation prompt mode

Use the master template with:

```markdown
Project Mode:
- [x] New Project Genesis
```

The generated implementation prompt must include the required agentic implementation loop from the master template: inspect, implement, validate, fix, rerun, and repeat until all required checks pass or a blocker is honestly documented.

Remove unrelated mode bodies unless the user specifically requests docs, notebooks, audit, or a project fork.

## Final implementation prompt should require the coding agent's generated repository to include

- `AGENTS.md`
- `README.md`
- dependency/configuration files for the selected stack
- source code
- tests
- examples or sample data only if real and appropriate
- `.gitignore`
- build/run/test instructions
- documentation for assumptions and limitations

## Rules

- Do not generate or modify project code in this starter-kit workflow.
- Do not assemble the final implementation prompt until the Project Brief is confirmed.
- Do not invent external APIs or datasets.
- Do not create fake working behavior.
- Keep version 1 narrow enough to validate.
- Prefer simple architecture unless the project truly needs complexity.

- Run `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final implementation prompt.
