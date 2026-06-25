# Existing Project Expansion / Change Workflow

Use this workflow when the user has an existing project and wants to add, remove, fix, improve, refactor, document, or package something.

## Goal

Transform a vague change request into a confirmed implementation prompt that a coding agent can execute safely against the existing repository.

## Starter-kit flow

```text
Existing repo uploaded
  -> inspect repository
  -> create Codebase Assessment
  -> ask focused change questions
  -> create Existing Project Change Brief
  -> user confirms/corrects
  -> final downloadable implementation prompt
```

The starter kit does not modify the repository. The final prompt tells the downstream coding agent how to modify the repository, validate the changes, document them, apply the cleanliness gate, and package any requested artifacts.

## Required repository inspection

Before proposing implementation details, inspect available evidence such as:

- README and docs
- dependency files (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, etc.)
- source layout
- test layout
- scripts and task runners
- CI configuration
- notebooks, examples, demos, or generated artifacts
- existing agent instructions (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, etc.)

## Intake questions

Ask only the questions needed to safely define the change:

1. What should this project be called in the final prompt? If the repository name is acceptable, record that; otherwise use the user's preferred name or ask whether the LLM should make a reasonable working-name guess.
2. What new capability, fix, or improvement is wanted?
3. What current behavior must not change?
4. Should the change be backward compatible?
5. What commands or workflows should still work after the change?
6. Should tests, docs, examples, notebooks, or UI be updated?
7. Should the final prompt ask the coding agent to produce a patch, updated zip, branch-ready repo, or another artifact?
8. Are there constraints such as no new dependencies, no API changes, or no UI changes?

## Implementation prompt mode

Use the master template with:

```markdown
Project Mode:
- [x] Existing Project Change
```

The generated implementation prompt must include the required agentic implementation loop from the master template: inspect, implement, validate, fix, rerun, and repeat until all required checks pass or a blocker is honestly documented.

Remove unrelated mode bodies unless the change also requires audit, documentation, or notebook/demo updates.

## Must-have safeguards

- Do not invent files, functions, modules, commands, or behavior.
- Do not rewrite unrelated architecture.
- Do not reformat unrelated files.
- Do not delete functionality without explicit user approval.
- Preserve public APIs unless the user approves breaking changes.
- Update docs and tests to match actual behavior.
- If the repository is too incomplete to proceed safely, stop and report what is missing.

- Run `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final implementation prompt.
