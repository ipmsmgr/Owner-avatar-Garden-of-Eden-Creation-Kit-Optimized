# Existing Project Change Checklist

Use this before, during, and after modifying an existing repository.

<!-- Apply `checklists/devils_advocate_gate.md` before finalizing this workflow. -->

## Before implementation

- [ ] Repository was inspected.
- [ ] Codebase Assessment was created.
- [ ] Existing Project Change Brief was created.
- [ ] Devil's Advocate Gate was run against the assessment and brief.
- [ ] User confirmed or corrected the brief.
- [ ] Build/run/test commands were identified or marked unknown.
- [ ] Files likely to change were identified.
- [ ] Behavior to preserve was identified.

## During implementation

- [ ] Only scoped files were changed.
- [ ] No unrelated reformatting.
- [ ] No unrelated dependency changes.
- [ ] No invented commands, modules, functions, or behavior.
- [ ] Tests/docs/examples were updated if behavior changed.
- [ ] `AGENTS.md` was added or updated if needed.

## After implementation

- [ ] Validation commands were run, failed commands were rerun after fixes where feasible, or inability to run them was explained.
- [ ] Changed files were summarized with reasons.
- [ ] Known limitations were reported.
- [ ] Repository cleanliness gate passed.
- [ ] Clean output package was created if supported.
