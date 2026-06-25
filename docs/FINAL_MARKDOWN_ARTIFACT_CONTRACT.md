# Final Markdown Artifact Contract

This starter kit is an artifact-generation kit. Its required final deliverable is always a downloadable Markdown file.

The type of Markdown artifact depends on the selected workflow.

## Workflow-to-artifact mapping

| Workflow | Required final artifact |
|---|---|
| New project from idea | Final standalone implementation prompt |
| Existing project change | Final standalone implementation prompt |
| Fork existing project into new project | Final standalone implementation prompt |
| Audit/evaluation before implementation | Codebase assessment/report, or follow-up implementation prompt only if requested |
| Codebase understanding only | Codebase assessment/report |

## Required filenames

For implementation prompt workflows:

```text
final_new_project_prompt.md
final_existing_project_change_prompt.md
final_fork_project_prompt.md
final_audit_followup_prompt.md
<project_slug>_final_prompt.md
```

For audit/understanding-only workflows:

```text
codebase_assessment.md
codebase_understanding_report.md
<project_slug>_codebase_assessment.md
```

## Required implementation prompt contents

A downloadable Markdown implementation prompt must be standalone. It must not require the coding agent to read this starter kit.

It must include, as applicable:

- project mode
- confirmed project brief, change brief, fork brief, or audit-derived implementation scope
- confirmed project naming decision and package-safe slug when relevant
- codebase assessment if an existing repository was inspected
- implementation goals
- explicit non-goals
- non-negotiable rules
- assumptions and confirmed defaults
- stop conditions
- repository inspection rules
- diff discipline
- required agentic implementation loop
- required devil's advocate review
- regeneration readiness rules
- validation matrix
- documentation requirements
- repository cleanliness gate
- final response/reporting requirements for the coding agent

## Required agentic implementation loop

Every final implementation prompt must require the coding agent to work in this loop:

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
6. Repeat the fix/rerun cycle until all required checks pass or a check is blocked by a documented environment, dependency, credential, network, source, or tool limitation.
7. Do not move to packaging or final response while an in-scope failure remains unfixed.
8. Do not claim success for any command that was not actually run.
9. Report every command run, final result, skipped check, and known limitation.

## Required Devil's Advocate Gate

Every final implementation prompt must include a required Devil's Advocate Review based on `docs/DEVILS_ADVOCATE_GATE.md`. The review must require the coding agent to prove that each implementation iteration is directly tied to the confirmed scope, supported by repository evidence, preserves unrelated behavior, and is the smallest safe change.

If the review exposes an unrequested feature, unsupported assumption, missing repository evidence, unapproved dependency, broad rewrite, public-contract change, fake validation, or conflict with a non-negotiable rule, the coding agent must stop and report the blocker instead of guessing.

## Required audit/understanding report contents

A downloadable Markdown audit/understanding report must be standalone. It must include:

- scope of the assessment
- repository or source materials inspected
- what could not be inspected, if anything
- project summary
- architecture and component map
- evidence-backed build/run/test commands found
- current capabilities
- important workflows
- risks, gaps, and unknowns
- documentation and test assessment
- recommended next steps
- suggested path: modify, fork, rewrite, or leave as-is
- optional follow-up questions or implementation-prompt options

## Required user checkpoint

Before creating the final downloadable Markdown artifact, the LLM must show the user the brief or assessment and ask for confirmation or correction.

After confirmation, the LLM must assemble the final artifact and provide it as a downloadable `.md` file.

## What not to do

- Do not leave the user with only a chat response when file output is available.
- Do not require the user to manually fill out the master template.
- Do not generate implementation code in this starter-kit workflow.
- Do not produce a repository zip in this starter-kit workflow.
- Do not rely on hidden context, prior conversation, or this kit being available to the next coding agent.
- Do not force implementation-prompt output for a user who selected audit/understanding-only mode.

## If file creation is unavailable

If the current tool cannot create downloadable files, the LLM must still output the complete final Markdown artifact in the chat and clearly label the intended filename.

## Agent Tool Naming Requirement

Ask the user which coding agent or LLM tool will run the final prompt only if producing an implementation prompt. If the user does not know, keep the final prompt tool-neutral and use `the coding agent` or `{{AGENT_TOOL_NAME}}`. Do not hard-code a vendor-specific tool name in generated prompts unless the user explicitly selected that tool.
