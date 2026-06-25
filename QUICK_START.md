# Quick Start

## You do not need to read this kit

1. Upload this zip file to an LLM or coding agent.
2. Open `COPY_PASTE_THIS_FIRST.txt`.
3. Copy and paste that text into the LLM.
4. Answer the LLM's questions, including the project-name/working-title question for implementation workflows.
5. Confirm or correct the brief/assessment it creates after it runs the Devil's Advocate Gate.
6. Download the final Markdown artifact the LLM creates.

## Required output

The starter-kit workflow must always end with a downloadable Markdown file.

The artifact depends on the workflow:

```text
New project              -> final standalone implementation prompt
Existing project change  -> final standalone implementation prompt
Fork project             -> final standalone implementation prompt
Audit/understanding only -> codebase assessment/report
```

The kit is not primarily supposed to output code. For implementation workflows, it outputs the high-quality prompt that a coding agent will use. For audit/understanding-only workflows, it outputs the final codebase assessment/report.

## Typical filenames

```text
final_new_project_prompt.md
final_existing_project_change_prompt.md
final_fork_project_prompt.md
codebase_assessment.md
codebase_understanding_report.md
```

## Agent Tool Naming Requirement

Ask which coding agent or LLM tool will run the final prompt only when producing an implementation prompt. If the user does not know, keep the final prompt tool-neutral and use `the coding agent` or `{{AGENT_TOOL_NAME}}`. Do not hard-code a vendor-specific tool name in generated prompts unless the user explicitly selected that tool.
