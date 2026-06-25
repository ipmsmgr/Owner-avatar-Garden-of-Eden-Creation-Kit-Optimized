# Agent-Tool Fork Project Prompt Shell

This shell is used to assemble the final downloadable Markdown prompt produced by the starter kit.

Use this shell after the user confirms the Codebase Assessment and Fork Project Brief.

```markdown
# Agent-Tool Implementation Prompt: Fork Existing Project Into New Project

## Project Mode

- [x] Audit / Evaluation
- [x] New Project Genesis

## Source Package

You are working with an uploaded source repository/package that is being used as a fork base or reference.

Do not blindly mutate the source project. Follow the confirmed fork strategy.

## Confirmed Codebase Assessment

<Paste the confirmed Codebase Assessment here.>

## Confirmed Fork Project Brief

<Paste the confirmed Fork Project Brief here.>

## Non-Negotiable Rules

- No stubs.
- No mocks.
- No fake success.
- No synthetic runtime behavior.
- Preserve license and attribution requirements.
- Remove stale branding and stale docs from the old project.
- Rename packages, CLI commands, UI labels, docs, and metadata according to the brief.
- Do not keep old behavior accidentally if it is marked for removal.
- Prefer clean structure over messy mutation when the brief calls for a new project identity.
- Run validation commands, fix failures in a loop when feasible, rerun failed commands after fixes, and report final results honestly.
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

1. Inspect source repository.
2. Apply the confirmed fork strategy.
3. Create the new project structure or modified fork as specified.
4. Carry forward only approved functionality.
5. Remove or rewrite stale docs/tests/examples.
6. Create or update `AGENTS.md` for the new project.
7. Create or update README and build/run/test docs.
8. Add tests appropriate for the new project.
9. Run validation commands.
10. Produce a clean output package if supported by the environment.

## Final Response Requirements

Report:

- fork strategy used
- what was preserved
- what was removed
- what was renamed/rebranded
- what was redesigned
- license/attribution handling
- validation commands run
- validation results
- output artifact path, if generated
```
