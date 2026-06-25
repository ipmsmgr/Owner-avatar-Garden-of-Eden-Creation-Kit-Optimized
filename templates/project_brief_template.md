# Project Brief Template

Use this template to convert the user's idea and intake answers into a buildable project brief.

```markdown
# Project Brief: [PROJECT NAME]

## 0. Project Naming

- User-provided name: [name or none]
- LLM-generated working name allowed: yes/no
- Final project name to reference while building: [PROJECT NAME]
- Suggested slug/package-safe name: [project-slug]
- Naming notes: [package, CLI, folder, docs, or branding implications]

## 1. Summary

[One-paragraph description of what the project is and why it exists.]

## 2. Problem Statement

[What problem does this solve?]

## 3. Target Users

- [Primary user type]
- [Secondary user type, if applicable]

## 4. Project Mode

- [x] New Project Genesis

## 5. Application Type

Select all that apply:

- [ ] CLI
- [ ] Web app
- [ ] API/service
- [ ] Library/package
- [ ] Notebook/demo
- [ ] Desktop app
- [ ] Mobile app
- [ ] Automation/script
- [ ] Other: [describe]

## 6. Core User Workflow

1. [User action]
2. [System behavior]
3. [Output/result]

## 7. Inputs

| Input | Source | Required? | Notes |
|---|---|---:|---|
| [input] | [user/API/file/etc.] | yes/no | [notes] |

## 8. Outputs / Artifacts

| Output | Format | Required? | Notes |
|---|---|---:|---|
| [output] | [format] | yes/no | [notes] |

## 9. Data Storage / Persistence

- Storage needed: yes/no/unknown
- Proposed storage: [file/database/local/browser/etc.]
- Data retention expectations: [describe]

## 10. External Services / APIs

| Service | Purpose | Required? | Credentials needed? |
|---|---|---:|---:|
| [service] | [purpose] | yes/no | yes/no |

## 11. Authentication / Permissions

[Describe whether users need accounts, roles, API keys, permissions, or no auth.]

## 12. Technical Preferences

- Language: [preferred or DEFAULTED]
- Framework: [preferred or DEFAULTED]
- Database: [preferred or DEFAULTED]
- UI style: [preferred or DEFAULTED]
- Deployment target: [preferred or DEFAULTED]

## 13. Required Features for Version 1

- [Feature 1]
- [Feature 2]
- [Feature 3]

## 14. Explicit Non-Goals for Version 1

- [Non-goal 1]
- [Non-goal 2]

## 15. Constraints

- [Constraint 1]
- [Constraint 2]

## 16. Assumptions and Defaults

| Item | Type | Rationale | Needs confirmation? |
|---|---|---|---:|
| [item] | DEFAULTED/INFERRED | [why] | yes/no |

## 17. Open Questions

| Question | Blocking? | Notes |
|---|---:|---|
| [question] | yes/no | [notes] |

## 18. Definition of Done

The first working version is complete when:

- [ ] [condition]
- [ ] [condition]
- [ ] README explains setup, run, and test commands.
- [ ] AGENTS.md exists and captures project-specific coding-agent rules.
- [ ] Tests or validation checks pass, or failures are explicitly documented.
```
