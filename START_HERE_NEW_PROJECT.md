# Start Here: New Project From Idea

Use this when the user has an idea but no existing repository.

```markdown
I uploaded the LLM Project Starter Kit.

I want to create a new software project from an idea. I do not have formal requirements or architecture documentation.

Please read:

- `README.md`
- `docs/LLM_ORCHESTRATOR_INSTRUCTIONS.md`
- `docs/PROJECT_CREATION_WORKFLOW.md`
- `templates/new_project_intake_prompt.md`
- `templates/project_brief_template.md`
- `templates/agent_master_project_prompt_template_best.md`
- `templates/agent_new_project_prompt_shell.md`

Do not ask me to manually fill out templates.

Interview me, create a Project Brief, ask me to confirm it, and only then generate a standalone implementation prompt as the final starter-kit artifact. Run the Devil's Advocate Gate in `docs/DEVILS_ADVOCATE_GATE.md` before presenting the brief and final prompt. The coding agent that receives that prompt may create the project if its environment supports file generation.

Start by asking me to describe the project idea in plain language and answer this naming question: "What should this project be called? If you do not have a name yet, should I choose a reasonable working name to use in the brief, final prompt, package names, filenames, and docs?"
```


## Final output requirement

After the user confirms the brief or assessment, the LLM must produce the final assembled prompt as a downloadable Markdown file. Do not make the user manually fill out the master template. Do not generate or modify project code in this starter-kit workflow.
