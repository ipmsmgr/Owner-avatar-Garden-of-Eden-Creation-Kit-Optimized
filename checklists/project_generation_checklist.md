# Project Generation Checklist

Use this checklist before final delivery of a generated project.

<!-- Apply `checklists/devils_advocate_gate.md` before finalizing this workflow. -->

## Intake and brief

- [ ] User idea captured.
- [ ] Intake questions answered or marked unresolved.
- [ ] Project Brief created.
- [ ] Devil's Advocate Gate was run against the Project Brief.
- [ ] User confirmed or corrected the Project Brief.
- [ ] Defaults and assumptions were labeled.
- [ ] Open questions were marked as blocking or non-blocking.

## Prompt assembly

- [ ] Project Mode selected.
- [ ] Unrelated mode sections removed.
- [ ] No unresolved placeholders remain unless marked BLOCKED.
- [ ] Non-negotiable rules included.
- [ ] Required Devil's Advocate Review included.
- [ ] Build/run/test expectations included.
- [ ] Documentation expectations included.
- [ ] Repository cleanliness gate included.
- [ ] Final response requirements included.

## Repository creation

- [ ] Source directory created.
- [ ] Tests or validation directory created.
- [ ] Implementation prompt requires the coding agent to fix validation failures, rerun failed commands, and repeat until checks pass or blockers are documented.
- [ ] README created.
- [ ] AGENTS.md created.
- [ ] .gitignore created.
- [ ] Project config files created.
- [ ] Docs directory created if needed.

## Validation

- [ ] Install command provided.
- [ ] Run command provided.
- [ ] Test command provided.
- [ ] Lint/typecheck command provided if applicable.
- [ ] Example workflow provided.
- [ ] Commands were run when environment allowed.
- [ ] Failures or unrun commands were explained.

## Final delivery

- [ ] Repository cleanliness gate passed.
- [ ] Package excludes caches, dependency folders, secrets, credentials, and local junk.
- [ ] Final response explains what was created.
- [ ] Final response explains how to run and test.
- [ ] Final response lists known limitations.
