# Final Assembled Prompt Artifact Template

Use this template for the final downloadable Markdown file produced by this starter kit.

```markdown
# Final Project Prompt: <Project Name or Working Title>

## Intended Coding Agent

This prompt is tool-agnostic and may be used with {AGENT_TOOL_NAME} or another coding-agent/LLM tool that can read Markdown and work with files.

## Project Mode

- [ ] New Project Genesis
- [ ] Existing Project Change
- [ ] Fork Existing Project Into New Project
- [ ] Audit / Evaluation Before Implementation

## Confirmed User Goal

<Insert the confirmed plain-language goal.>

## Confirmed Brief or Assessment

<Insert the confirmed project brief, existing-project change brief, fork brief, or audit scope.>

## Source Materials

<List uploaded repositories, files, URLs, documentation, screenshots, or examples the coding agent must use.>

## Non-Negotiable Rules

- No stubs unless explicitly requested as prototype-only.
- No mocks unless explicitly requested as prototype-only.
- No fake success.
- No synthetic runtime behavior.
- Do not invent files, functions, modules, commands, APIs, or behavior.
- If working with an existing repository, inspect the repository before modifying code.
- Preserve unrelated behavior.
- Use minimal diffs.
- Report uncertainty honestly.

## Implementation or Audit Requirements

<Insert the concrete work the coding agent must perform.>

## Explicit Non-Goals

<Insert out-of-scope items.>

## Assumptions and Confirmed Defaults

| Item | Assumption or Default | Confirmed by User? | Notes |
|---|---|---:|---|
|  |  |  |  |

## Stop Conditions

Stop and ask for clarification if:

- required source materials are missing
- project mode is unclear
- requirements conflict
- implementation would require credentials, paid services, or private APIs not provided
- repository evidence contradicts the requested change
- safety, license, or attribution risk is unclear

## Diff Discipline

- Do not reformat unrelated files.
- Do not rename files unless required.
- Do not move code unless the brief requires it.
- Keep changes small and traceable.
- Every changed file must have a reason.
- Summarize each changed file in the final response.

## Regeneration Readiness

Update or create documentation so the resulting project could be regenerated or continued by another LLM/coding agent with minimal ambiguity.

At minimum, include or update:

- README
- AGENTS.md or equivalent agent instructions
- setup/build/run/test instructions
- architecture notes if non-obvious
- known limitations
- future work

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

## Validation Matrix

| Validation | Command or Method | Required? | Expected Result |
|---|---|---:|---|
| Install dependencies |  | Yes |  |
| Run tests |  | Yes |  |
| Lint/typecheck |  | If available |  |
| Smoke test |  | Yes |  |
| Documentation check | Manual review | Yes |  |

## Repository Cleanliness Gate

Before packaging or final reporting:

- remove cache directories
- remove virtual environments
- remove build artifacts unless required
- remove secrets or local credentials
- remove temporary files
- confirm generated package does not include junk artifacts

## Final Response Requirements for the Coding Agent

Report:

- what was created or changed
- files created/changed and why
- commands run
- validation results
- known limitations
- cleanup performed
- output artifact paths
```


## Audit/understanding-only note

Do not use this implementation-prompt template when the user only wants to understand or evaluate a codebase and does not want modifications. Use `templates/codebase_understanding_report_template.md` instead.
