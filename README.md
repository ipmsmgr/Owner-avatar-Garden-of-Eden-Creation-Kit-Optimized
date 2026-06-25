# Garden of Eden Creation Kit - Optimized (GECK-O)

This zip is a self-contained starter kit for turning a plain-language software idea, an existing codebase, an intended fork, or a codebase-understanding request into a guided LLM/coding-agent workflow.

It is designed for users who have ideas or repositories but may not know how to write formal requirements, architecture documents, agent instructions, audit scopes, or agent-tool implementation prompts.

The user should not manually fill out the master template. The LLM should read this kit, interview the user, produce the correct brief or assessment, ask for confirmation, and then produce the correct final artifact as a downloadable Markdown file.

## Do not want to read?

Open `COPY_PASTE_THIS_FIRST.txt`, copy the text, and paste it into your LLM after uploading this zip.

That is the shortest supported workflow. The LLM should read the rest of the kit for you.

## Supported workflows

```text
1. Idea only            -> New project generation prompt
2. Existing repository  -> Expand/change existing project prompt
3. Existing repository  -> Fork into a new project prompt
4. Existing repository  -> Understand/evaluate only; no modification
```

## Recommended use

1. Upload this entire zip file to an LLM or coding agent.
2. Open `COPY_PASTE_THIS_FIRST.txt` and paste the text into the LLM.
3. Tell the LLM which situation applies: new project, existing project, fork, or audit/understanding only.
4. Answer the LLM's focused intake questions, including the project-name/working-title question for implementation workflows.
5. Review and confirm the generated brief or assessment.
6. Have the LLM generate the final Markdown artifact as a downloadable file.

## High-level workflow

```text
User idea or repository
  -> LLM reads this kit
  -> LLM selects workflow mode
  -> LLM asks focused questions, including project naming for implementation workflows
  -> LLM inspects codebase if one is provided
  -> LLM creates a brief or assessment
  -> user confirms/corrects
  -> LLM assembles the correct final downloadable Markdown artifact
  -> implementation workflows: user gives final prompt to a coding agent
  -> audit-only workflows: user receives a codebase assessment/report
```

## Included documents

| File | Purpose |
|---|---|
| `COPY_PASTE_THIS_FIRST.txt` | Shortest user-facing instruction. |
| `START_HERE.md` | General entry prompt for all workflows. |
| `START_HERE_NEW_PROJECT.md` | Entry prompt for users with only an idea. |
| `START_HERE_EXISTING_PROJECT.md` | Entry prompt for users expanding/changing an existing repo. |
| `START_HERE_FORK_PROJECT.md` | Entry prompt for users forking an existing repo into a new project. |
| `START_HERE_AUDIT_ONLY.md` | Entry prompt for users who only want to understand/evaluate a repo. |
| `docs/LLM_ORCHESTRATOR_INSTRUCTIONS.md` | Instructions for the LLM reading this kit. |
| `docs/DEVILS_ADVOCATE_GATE.md` | Required scope-control and evidence-control review gate. |
| `docs/PROJECT_CREATION_WORKFLOW.md` | New-project workflow. |
| `docs/EXISTING_PROJECT_WORKFLOW.md` | Existing-project expansion/change workflow. |
| `docs/FORK_PROJECT_WORKFLOW.md` | Fork-as-new-project workflow. |
| `docs/AUDIT_FIRST_WORKFLOW.md` | Audit/evaluation workflow before implementation. |
| `docs/CODEBASE_UNDERSTANDING_WORKFLOW.md` | Audit-only workflow for understanding a repository without modifying it. |
| `docs/FINAL_MARKDOWN_ARTIFACT_CONTRACT.md` | Required final downloadable Markdown artifact contract. |
| `docs/FINAL_PROMPT_OUTPUT_CONTRACT.md` | Compatibility file pointing to the final Markdown artifact contract. |
| `templates/new_project_intake_prompt.md` | Beginner-friendly intake for new project generation. |
| `templates/existing_project_intake_prompt.md` | Intake for existing-project changes. |
| `templates/fork_project_intake_prompt.md` | Intake for fork-as-new-project work. |
| `templates/project_brief_template.md` | New project brief template. |
| `templates/existing_project_change_brief_template.md` | Existing project change brief template. |
| `templates/fork_project_brief_template.md` | Fork project brief template. |
| `templates/codebase_assessment_template.md` | Assessment template for existing repositories. |
| `templates/codebase_understanding_report_template.md` | Final report template for audit/understanding-only workflows. |
| `templates/agent_master_project_prompt_template_best.md` | Strict master template for implementation prompts. |
| `templates/agent_new_project_prompt_shell.md` | New-project implementation prompt shell. |
| `templates/agent_existing_project_prompt_shell.md` | Existing-project implementation prompt shell. |
| `templates/agent_fork_project_prompt_shell.md` | Fork-project implementation prompt shell. |
| `templates/final_prompt_markdown_artifact_template.md` | Template for final downloadable implementation prompt artifacts. |
| `templates/final_markdown_artifact_template.md` | Generic final downloadable Markdown artifact template. |
| `templates/audit_followup_prompt_template.md` | Optional follow-up prompt if the user wants changes after an audit. |
| `templates/AGENTS.md.template` | Project-specific coding-agent instruction template. |
| `templates/README_PROJECT_TEMPLATE.md` | README template for generated or modified projects. |
| `checklists/devils_advocate_gate.md` | Checklist for blocking scope drift and unsupported assumptions. |
| `checklists/project_generation_checklist.md` | Creation/verification checklist. |
| `checklists/existing_project_change_checklist.md` | Existing project change checklist. |
| `checklists/fork_project_checklist.md` | Fork project checklist. |
| `checklists/codebase_understanding_report_checklist.md` | Audit-only final report checklist. |
| `checklists/final_markdown_artifact_checklist.md` | Generic final artifact checklist. |
| `checklists/final_prompt_artifact_checklist.md` | Implementation-prompt artifact checklist. |
| `checklists/repository_cleanliness_gate.md` | Clean packaging and artifact exclusion rules. |
| `examples/example_idea_to_brief.md` | Example: vague idea to Project Brief. |
| `examples/example_existing_project_change_brief.md` | Example: existing repo change brief. |
| `examples/example_fork_project_brief.md` | Example: fork project brief. |
| `examples/example_codebase_understanding_report.md` | Example: audit-only report excerpt. |

## Core rule

The required output of this starter kit is always a final downloadable Markdown artifact.

For new project, existing-project change, and fork workflows, the artifact is a final assembled prompt. Do not generate code or modify a repository in this starter-kit workflow. The generated final prompt may then be handed to a coding agent to create, change, fork, or audit a project.

For audit/understanding-only workflows, the artifact is a codebase assessment/report. Do not force an implementation prompt if the user only wants to understand the codebase.

Do not assemble the final artifact until the relevant brief or assessment has been confirmed by the user, unless the user explicitly instructs the agent to make a best-effort artifact without confirmation.

## Intended tools

This kit is tool-agnostic. It may be used with ChatGPT, Claude, coding-agent tools, Copilot-style agents, OpenCode-style agents, Claude Code-style agents, OpenClaws, local/open-source LLM tooling, or other LLM/coding-agent systems that can read Markdown documents and optionally create files.
