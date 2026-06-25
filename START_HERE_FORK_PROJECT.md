# Start Here: Fork Existing Project Into New Project

Use this when the user wants to use an existing project as a starting point or reference for a new project.

```markdown
I uploaded the LLM Project Starter Kit and I will provide or upload an existing project repository that I want to fork or use as reference for a new project.

Please read:

- `README.md`
- `docs/LLM_ORCHESTRATOR_INSTRUCTIONS.md`
- `docs/FORK_PROJECT_WORKFLOW.md`
- `templates/fork_project_intake_prompt.md`
- `templates/codebase_assessment_template.md`
- `templates/fork_project_brief_template.md`
- `templates/agent_master_project_prompt_template_best.md`
- `templates/agent_fork_project_prompt_shell.md`

Do not ask me to manually fill out templates.

First inspect the source repository. Identify what can be reused, what should be removed, what must be renamed, what should be redesigned, and what licensing/attribution issues may matter.

Create a Codebase Assessment and Fork Project Brief, ask me to confirm or correct them, and only then generate a standalone implementation prompt as the final starter-kit artifact. Run the Devil's Advocate Gate in `docs/DEVILS_ADVOCATE_GATE.md` before presenting the assessment, brief, and final prompt. The coding agent that receives that prompt may create the forked project if its environment supports file generation.

Start by asking me to upload the source repository if I have not already done so, to describe how the new project should differ from the original, and to answer this naming question: "What should the new project be called? If you do not have a name yet, should I choose a reasonable working name to use in the fork brief, final prompt, package names, filenames, and docs?"
```


## Final output requirement

After the user confirms the brief or assessment, the LLM must produce the final assembled prompt as a downloadable Markdown file. Do not make the user manually fill out the master template. Do not generate or modify project code in this starter-kit workflow.
