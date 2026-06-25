# Start Here: Existing Project Expansion or Change

Use this when the user has an existing repository and wants to add, remove, fix, or improve capabilities.

```markdown
I uploaded the LLM Project Starter Kit and I will provide or upload an existing project repository.

I want to change or expand the existing project.

Please read:

- `README.md`
- `docs/LLM_ORCHESTRATOR_INSTRUCTIONS.md`
- `docs/EXISTING_PROJECT_WORKFLOW.md`
- `templates/existing_project_intake_prompt.md`
- `templates/codebase_assessment_template.md`
- `templates/existing_project_change_brief_template.md`
- `templates/agent_master_project_prompt_template_best.md`
- `templates/agent_existing_project_prompt_shell.md`

Do not ask me to manually fill out templates.

First inspect the uploaded repository. Identify its stack, structure, commands, tests, docs, and likely extension points. Then ask focused questions about the change I want.

Create a Codebase Assessment and Existing Project Change Brief, ask me to confirm or correct them, and only then generate a standalone implementation prompt as the final starter-kit artifact. Run the Devil's Advocate Gate in `docs/DEVILS_ADVOCATE_GATE.md` before presenting the assessment, brief, and final prompt. The coding agent that receives that prompt may modify the repository if its environment supports file edits.

Start by asking me to upload the repository if I have not already done so, to describe the capability I want added or changed, and to answer this naming question: "What should this project be called in the final prompt? If the repository name is acceptable, I can use that; otherwise I can use your preferred name or make a reasonable working-name guess."
```


## Final output requirement

After the user confirms the brief or assessment, the LLM must produce the final assembled prompt as a downloadable Markdown file. Do not make the user manually fill out the master template. Do not generate or modify project code in this starter-kit workflow.
