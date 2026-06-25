# Fork Existing Project Into New Project Workflow

Use this workflow when the user wants to start from an existing repository but create a new project, product, variant, or heavily modified derivative.

## Goal

Help the user decide what to reuse, remove, rename, redesign, or attribute before generating a standalone fork implementation prompt for a coding agent.

## Starter-kit flow

```text
Source repo uploaded
  -> inspect source repo
  -> create Codebase Assessment
  -> ask fork-specific questions
  -> create Fork Project Brief
  -> user confirms/corrects
  -> final downloadable fork implementation prompt
```

The starter kit does not create the forked repository. The final prompt tells the downstream coding agent how to create the clean fork or modified derivative, validate it, document it, apply the cleanliness gate, and package any requested artifacts.

## Forking modes

Clarify which mode the user wants:

1. **Direct fork**: keep most structure and history; add modifications.
2. **Clean derivative**: reuse selected ideas/code but reorganize and rename.
3. **Reference-only rewrite**: use the repo as inspiration/reference, but create a new project structure.
4. **Audit first**: evaluate the repo before deciding.

## Required assessment

Before writing the fork prompt, identify:

- project purpose and current capabilities
- language/framework/runtime
- reusable modules
- parts to remove
- parts to rename/rebrand
- parts that should be redesigned
- tests/docs that can be carried forward
- build/run commands
- license and attribution considerations
- security or quality concerns

## Fork intake questions

Ask focused questions such as:

1. What should the new project be called? If the user does not have a name yet, ask whether the LLM should choose a reasonable working name to use in the fork brief, final prompt, package names, filenames, and docs.
2. What should the new project do differently?
3. Which features should be preserved?
4. Which features should be removed?
5. Should the package name, CLI commands, UI labels, docs, and branding be renamed?
6. Should the architecture remain similar or be redesigned?
7. Should the new project keep compatibility with the old project?
8. What license/attribution requirements apply?
9. Should the final prompt instruct the coding agent to produce a clean new repository or a modified fork of the original?

## Implementation prompt mode

Use the master template with one of these combinations:

```markdown
Project Mode:
- [x] Audit / Evaluation
- [x] New Project Genesis
```

or, for direct forks:

```markdown
Project Mode:
- [x] Existing Project Change
```

The generated implementation prompt must include the required agentic implementation loop from the master template: inspect, implement, validate, fix, rerun, and repeat until all required checks pass or a blocker is honestly documented.

## Must-have safeguards

- Do not blindly mutate the source repo into a new project without confirming the fork strategy.
- Do not remove license notices or attribution unless legally and explicitly appropriate.
- Do not keep old branding accidentally.
- Do not leave stale docs, package names, UI labels, tests, or examples that contradict the forked project.
- Prefer a clean, coherent new project when the requested fork significantly changes purpose or identity.

- Run `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final implementation prompt.
