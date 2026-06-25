# Fork Project Checklist

Use this when turning an existing repository into a new project or derivative.

<!-- Apply `checklists/devils_advocate_gate.md` before finalizing this workflow. -->

## Before implementation

- [ ] Source repository was inspected.
- [ ] Codebase Assessment was created.
- [ ] Fork strategy was selected.
- [ ] Fork Project Brief was created.
- [ ] Devil's Advocate Gate was run against the assessment and brief.
- [ ] User confirmed or corrected the brief.
- [ ] License/attribution considerations were identified.

## During implementation

- [ ] New project identity is consistently applied.
- [ ] Package/module names are updated.
- [ ] CLI/API/UI labels are updated.
- [ ] README/docs are updated.
- [ ] Old/stale references are removed or intentionally preserved with explanation.
- [ ] Preserved features remain functional.
- [ ] Removed features are not referenced by docs/tests/examples.
- [ ] `AGENTS.md` is created or updated for the new project.

## After implementation

- [ ] Build/run/test instructions work or limitations are reported.
- [ ] Validation commands were run, failed commands were rerun after fixes where feasible, or inability to run them was explained.
- [ ] License/attribution handling is documented.
- [ ] Repository cleanliness gate passed.
- [ ] Clean output package was created if supported.
