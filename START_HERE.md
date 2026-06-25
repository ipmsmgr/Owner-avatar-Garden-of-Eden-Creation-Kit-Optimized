# Start Here

## Fastest path

Open `COPY_PASTE_THIS_FIRST.txt`, copy the text, and paste it into your LLM after uploading this zip.

The longer prompt below is provided for LLMs that need more explicit instructions.

Upload this zip file to an LLM or coding agent, then paste the following message.

```markdown
I uploaded an LLM Project Starter Kit zip.

Please read `START_HERE.md` and the documents in the uploaded zip before responding.

I want help creating, changing, forking, or understanding/evaluating a software project. I may only have a rough idea and I do not want to manually fill out templates.

Your job is to guide me through the right workflow and then produce the correct final downloadable Markdown artifact.

First, ask me which situation applies:

1. I have an idea and want to create a new project.
2. I have an existing project and want to add, remove, or improve capabilities.
3. I want to fork an existing project into a new project.
4. I only want to understand or evaluate an existing codebase/repository. Do not modify it.

After I answer:

- Read the relevant workflow document in `docs/`.
- Use the relevant intake prompt or assessment/report template in `templates/`.
- Ask focused questions only.
- For implementation workflows, include this project-naming question: "What should this project be called? If you do not have a name yet, should I choose a reasonable working name to use in the brief, final prompt, package names, filenames, and docs?"
- If I provide an existing repository or zip, inspect it before making claims about implementation details, architecture, risks, or commands.
- Create the correct project brief, change brief, fork brief, or codebase assessment.
- Run the Devil's Advocate Gate in `docs/DEVILS_ADVOCATE_GATE.md` before presenting any brief, assessment, report, or final prompt.
- Ask me to confirm or correct the brief/assessment before assembling the final downloadable Markdown artifact.
- For new project, existing-project change, or fork workflows, assemble a standalone final prompt using `templates/agent_master_project_prompt_template_best.md`, the matching prompt shell, and `docs/FINAL_MARKDOWN_ARTIFACT_CONTRACT.md`.
- For audit/understanding-only workflows, assemble a standalone codebase assessment/report using `templates/codebase_understanding_report_template.md` and `docs/CODEBASE_UNDERSTANDING_WORKFLOW.md`.
- Provide the final artifact as a downloadable `.md` file.

Important rules:

- The final output of this starter kit is always a downloadable Markdown artifact.
- For implementation workflows, the artifact is a final standalone prompt.
- For audit/understanding-only workflows, the artifact is a codebase assessment/report unless I explicitly ask for an implementation prompt.
- Do not ask me to manually fill out the master template.
- Do not invent requirements that I did not provide.
- If you make a reasonable default, label it as a default and ask me to confirm it.
- Do not generate code until the brief or assessment is confirmed.
- Do not generate or modify project code in this starter-kit workflow.
- Existing-project changes must preserve unrelated behavior.
- Forks must clearly distinguish what is reused, removed, renamed, redesigned, or attributed.
- Audit/understanding-only work must not modify the repository.
- Implementation prompts should require generated or modified projects to include an `AGENTS.md` file based on the included template.
- Implementation prompts should require build/run/test instructions.
- Avoid stubs, mocks, fake success, and synthetic runtime behavior unless I explicitly request a prototype-only mode.
- Use the Devil's Advocate Gate to block scope drift, unsupported assumptions, unrequested requirements, and off-task implementation instructions.

Start by asking which of the four situations applies.
```

## Required final deliverable

The LLM must end this starter-kit workflow by producing a downloadable Markdown file.

For implementation workflows, use filenames such as:

```text
final_new_project_prompt.md
final_existing_project_change_prompt.md
final_fork_project_prompt.md
```

For audit/understanding-only workflows, use filenames such as:

```text
codebase_assessment.md
codebase_understanding_report.md
```

If the project has a known slug or name, use:

```text
<project_slug>_final_prompt.md
<project_slug>_codebase_assessment.md
```

See `docs/FINAL_MARKDOWN_ARTIFACT_CONTRACT.md` for the full delivery contract.

## Agent Tool Naming Requirement

Ask which coding agent or LLM tool will run the final prompt only when producing an implementation prompt. If the user does not know, keep the final prompt tool-neutral and use `the coding agent` or `{{AGENT_TOOL_NAME}}`. Do not hard-code a vendor-specific tool name in generated prompts unless the user explicitly selected that tool.
