# Agent-Tool Existing Project Change Prompt Shell

This shell is used to assemble the final downloadable Markdown prompt produced by the starter kit.

Use this shell after the user confirms the Codebase Assessment and Existing Project Change Brief.

```markdown
# Agent-Tool Implementation Prompt: Existing Project Change

## Project Mode

- [x] Existing Project Change

## Source Package

You are working with the uploaded existing repository/package.

Do not invent files, functions, modules, commands, or behavior. Inspect the repository before modifying code.

## Confirmed Codebase Assessment

<Paste the confirmed Codebase Assessment here.>

## Confirmed Existing Project Change Brief

<Paste the confirmed Existing Project Change Brief here.>

## Non-Negotiable Rules

- No stubs.
- No mocks.
- No fake success.
- No synthetic runtime behavior.
- Preserve unrelated behavior.
- Use minimal diffs.
- Do not reformat unrelated files.
- Do not remove features unless explicitly required.
- Update tests/docs/examples/notebooks when behavior changes.
- Run available validation commands, fix failures in a loop when feasible, rerun failed commands after fixes, and report final results honestly.
- Clean cache/build artifacts before packaging.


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

## Required Agentic Implementation Loop

The coding agent must work in this loop:

1. Inspect the repository or generated project structure.
2. Identify relevant install, build, run, test, lint, typecheck, packaging, and artifact-validation commands.
3. Make the smallest coherent implementation change.
4. Run the relevant validation commands.
5. If validation fails:
   - capture the exact failing command;
   - capture the relevant error output;
   - identify the likely root cause;
   - make the smallest targeted fix;
   - rerun the same failed command.
6. Repeat the fix/rerun cycle until all required checks pass or a check is blocked by a documented environment, dependency, credential, network, or source limitation.
7. Do not move to packaging or final response while an in-scope failure remains unfixed.
8. Do not claim success for any command that was not actually run.

## Required Work

1. Inspect repository structure and existing behavior.
2. Implement only the confirmed change.
3. Update tests or add tests if appropriate.
4. Update documentation to match actual behavior.
5. Update `AGENTS.md` if repository guidance is missing or stale.
6. Run validation commands discovered in the repository.
7. Produce a changed-file summary.
8. Produce a clean output package if supported by the environment.

## Final Response Requirements

Report:

- what changed
- files changed and why
- validation commands run
- validation results
- known limitations
- cleanup performed
- output artifact path, if generated
```
