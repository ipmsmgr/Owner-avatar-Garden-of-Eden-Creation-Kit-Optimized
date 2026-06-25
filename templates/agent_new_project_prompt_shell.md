# Agent-Tool New Project Prompt Shell

This shell is used to assemble the final downloadable Markdown prompt produced by the starter kit.

Use this shell after the user confirms the Project Brief.

```markdown
# Agent-Tool Implementation Prompt: New Project Genesis

## Project Mode

- [x] New Project Genesis

## Confirmed Project Brief

<Paste the confirmed Project Brief here.>

## Non-Negotiable Rules

- No stubs.
- No mocks.
- No fake success.
- No synthetic runtime behavior.
- Keep version 1 narrow and working.
- Prefer simple architecture unless the brief requires otherwise.
- Do not invent external services, datasets, or credentials.
- Create an `AGENTS.md` file for future coding-agent work.
- Create README with build/run/test instructions.
- Add tests appropriate for the selected stack.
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

1. Create the project repository structure.
2. Implement the confirmed version 1 scope.
3. Add configuration/dependency files for the selected stack.
4. Add tests.
5. Add README and usage docs.
6. Add `AGENTS.md`.
7. Run validation commands.
8. Produce a clean output package if supported by the environment.

## Final Response Requirements

Report:

- project created
- files created and why
- commands to install/run/test
- validation commands run
- validation results
- known limitations
- output artifact path, if generated
```
