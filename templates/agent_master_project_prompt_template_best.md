# Agent-Tool Master Project Prompt Template

Use this master template to create strict, self-contained coding-agent prompts for new projects, existing-project changes, audits, notebooks/demos, and documentation alignment.

This template has two layers:

1. **Universal layer**: rules, context, assumptions, constraints, verification, packaging, and final-response requirements that apply to every prompt.
2. **Mode-specific layer**: one or more task bodies selected by project mode.

Do not hand this template to an implementation LLM until every required placeholder is filled, explicitly marked `NOT APPLICABLE` with a reason, or marked `BLOCKED` and handled by the stop conditions.

---

# 1. Universal Prompt Header

## 1.1 Prompt Metadata

```yaml
prompt_title: "{{PROMPT_TITLE}}"
project_name: "{{PROJECT_NAME}}"
project_mode:
  - "{{SELECT_ONE_OR_MORE: new_project_genesis | existing_project_change | audit_evaluation | notebook_demo_update | documentation_alignment}}"
template_size:
  - "{{SELECT_ONE: minimal | standard | full_strict}}"
created_date: "{{YYYY-MM-DD}}"
requester_or_owner: "{{REQUESTER_OR_OWNER}}"
source_input: "{{REPOSITORY_URL | ZIP_FILE | LOCAL_PATH | NONE_FOR_NEW_PROJECT}}"
primary_language_stack: "{{PRIMARY_LANGUAGE_STACK}}"
runtime_environment: "{{LOCAL | COLAB | CI | CONTAINER | CLOUD | OTHER}}"
expected_deliverable_type: "{{SOURCE_ZIP | PATCH | BRANCH | MARKDOWN_ONLY | REPORT_ONLY | OTHER}}"
```

## 1.2 One-Sentence Mission

Implement the following task for `{{PROJECT_NAME}}`:

> `{{ONE_SENTENCE_TASK_DESCRIPTION}}`

## 1.3 Self-Contained Prompt Requirement

This prompt must be self-contained.

Do not rely on:

- prior chats;
- previous prompt files;
- unavailable repositories;
- missing attachments;
- undocumented assumptions;
- implied user preferences not written in this prompt.

If required information is missing, stop at the preflight gate and ask targeted questions before implementation.

## 1.4 Prompt Assembly Instructions

Use this master template to assemble a final project-specific prompt. Do not give the full master template to an implementation LLM unless the task explicitly requires all modes.

Assembly steps:

1. Select the template size: `minimal`, `standard`, or `full_strict`.
2. Select one or more project modes from the Project Mode Selector.
3. Remove all unrelated mode bodies from the final prompt.
4. Replace every `{{PLACEHOLDER}}` with a concrete answer, `NOT APPLICABLE` with a reason, or `BLOCKED` with a stop-condition explanation.
5. Convert embedded LLM/user questions into answered requirements. Do not leave unanswered questions in the implementation prompt unless the implementation LLM is expected to ask them before coding.
6. Preserve all non-negotiable rules, forbidden actions, stop conditions, verification requirements, cleanup rules, and final-response requirements.
7. Fill the verification matrix with concrete commands or inspection methods before implementation begins.
8. Fill packaging requirements before implementation begins if a downloadable artifact, source package, patch, report, or generated file is required.
9. Remove references to prior chats, unavailable files, or template instructions that do not apply to the selected mode.
10. Confirm the final prompt is standalone and could be executed by an implementation LLM with only the prompt and the provided source/input files.

Prompt assembly gate:

| Gate | Required Result | Status | Notes |
|---|---|---|---|
| Mode selected | One or more modes selected | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Irrelevant sections removed | Final prompt contains only selected mode bodies | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Placeholders resolved | All placeholders answered or marked `NOT APPLICABLE`/`BLOCKED` | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Self-contained | No reliance on prior chats/unavailable files | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Verification defined | Concrete checks listed | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Packaging defined | Deliverable and cleanup rules clear | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |

## 1.5 Rule Severity Legend

All project-specific prompts assembled from this template must label or preserve rule severity.

Use these meanings:

| Severity | Meaning | Required Behavior |
|---|---|---|
| `MUST` | Non-negotiable requirement | Implement or comply exactly unless impossible; record any impossibility. |
| `FORBIDDEN` | Non-negotiable prohibition | Do not do this. If required to satisfy another instruction, stop and report the conflict. |
| `STOP` | Hard preflight or implementation blocker | Stop before coding or packaging until resolved. |
| `SHOULD` | Strong default | Follow unless there is a documented, evidence-backed reason not to. |
| `MAY` | Optional allowance | Allowed when useful and consistent with all higher-severity rules. |
| `VERIFY` | Required validation | Must be tested, inspected, or explicitly reported as not runnable with reason. |

Severity precedence:

1. `FORBIDDEN` and `STOP` rules override all implementation goals.
2. `MUST` rules override `SHOULD` and `MAY` rules.
3. Safety/security/privacy constraints override convenience, runtime speed, and packaging preferences.
4. User-stated non-negotiables override inferred improvements.
5. When two same-severity rules conflict, stop and report the conflict instead of guessing.

Rule ledger:

| Rule | Severity | Source | Compliance Method | Status |
|---|---|---|---|---|
| `{{RULE_1}}` | `{{MUST | FORBIDDEN | STOP | SHOULD | MAY | VERIFY}}` | `{{SOURCE}}` | `{{METHOD}}` | `{{TODO | PASS | BLOCKED}}` |
| `{{RULE_2}}` | `{{MUST | FORBIDDEN | STOP | SHOULD | MAY | VERIFY}}` | `{{SOURCE}}` | `{{METHOD}}` | `{{TODO | PASS | BLOCKED}}` |

## 1.6 Required User / LLM Fill Questions

Complete this section before implementation begins.

| Question | User Answer | LLM-Verified Answer | Evidence / Source | Status |
|---|---|---|---|---|
| What should this project be called, and did the user authorize an LLM-generated working name if no name was provided? | `{{USER_PROJECT_NAME_OR_NAMING_DECISION}}` | `{{LLM_VERIFIED_PROJECT_NAME_AND_SLUG}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| Is this a new project or existing project? | `{{USER_PROJECT_MODE}}` | `{{LLM_VERIFIED_PROJECT_MODE}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What exact source package/repo must be used? | `{{USER_SOURCE_INPUT}}` | `{{LLM_VERIFIED_SOURCE_INPUT}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What is the exact requested change or build goal? | `{{USER_REQUESTED_CHANGE}}` | `{{LLM_VERIFIED_CHANGE_SCOPE}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What is explicitly in scope? | `{{USER_IN_SCOPE}}` | `{{LLM_VERIFIED_IN_SCOPE}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What is explicitly out of scope? | `{{USER_OUT_OF_SCOPE}}` | `{{LLM_VERIFIED_OUT_OF_SCOPE}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What should not be assumed? | `{{USER_NO_ASSUMPTIONS}}` | `{{LLM_VERIFIED_NO_ASSUMPTIONS}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What artifacts must be produced? | `{{USER_REQUIRED_ARTIFACTS}}` | `{{LLM_VERIFIED_ARTIFACTS}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What tests/checks must pass? | `{{USER_REQUIRED_TESTS}}` | `{{LLM_VERIFIED_AVAILABLE_TESTS}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |
| What final packaging is required? | `{{USER_PACKAGING}}` | `{{LLM_VERIFIED_PACKAGING}}` | `{{EVIDENCE}}` | `{{TODO | VERIFIED | BLOCKED}}` |

## 1.7 Assumption Ledger

Do not make silent assumptions. Record every assumption below.

| Item | Why It Matters | Evidence | Decision | Requires User Confirmation? |
|---|---|---|---|---|
| `{{ASSUMPTION_OR_UNKNOWN_1}}` | `{{IMPACT}}` | `{{EVIDENCE}}` | `{{DECISION}}` | `{{YES_OR_NO}}` |
| `{{ASSUMPTION_OR_UNKNOWN_2}}` | `{{IMPACT}}` | `{{EVIDENCE}}` | `{{DECISION}}` | `{{YES_OR_NO}}` |

If an assumption changes behavior, file structure, public API, schema, security posture, or runtime semantics, stop and ask the user before proceeding.

## 1.8 Conflict Resolution Rules

Follow these rules in order:

1. **Safety and legal constraints win over implementation goals.**
2. **User-stated non-negotiable constraints win over convenience.**
3. **Actual repository behavior wins over outdated documentation.**
4. **Verified code paths win over inferred code paths.**
5. **Minimal correct changes win over broad rewrites.**
6. **If instructions conflict and cannot be reconciled, stop and report the conflict.**

Record conflicts here:

| Conflict | Source A | Source B | Impact | Resolution |
|---|---|---|---|---|
| `{{CONFLICT_1}}` | `{{SOURCE_A}}` | `{{SOURCE_B}}` | `{{IMPACT}}` | `{{RESOLUTION}}` |

---

# 2. Project Mode Selector

Select one or more modes. Do not include irrelevant mode bodies in the final project-specific prompt unless the task explicitly combines modes.

## 2.1 Available Modes

```markdown
Project Mode:
- [ ] New Project Genesis
- [ ] Existing Project Change
- [ ] Audit / Evaluation
- [ ] Notebook / Demo Update
- [ ] Documentation Alignment
```

## 2.2 Mode Selection Questions

Answer these before choosing mode bodies:

1. Is source code already present?
   - Answer: `{{YES_NO_AND_DETAILS}}`
2. Is the requested output a new codebase, a change to an existing codebase, an audit, a notebook/demo, docs, or a package?
   - Answer: `{{MODE_OUTPUT_ANSWER}}`
3. Should production source code be modified?
   - Answer: `{{YES_NO_AND_BOUNDARIES}}`
4. Should tests be created or only executed?
   - Answer: `{{TEST_SCOPE}}`
5. Should notebooks/demos be modified separately from source?
   - Answer: `{{NOTEBOOK_DEMO_SCOPE}}`
6. Should documentation be updated to match code?
   - Answer: `{{DOC_SCOPE}}`
7. Are generated artifacts required?
   - Answer: `{{ARTIFACT_SCOPE}}`
8. Is final delivery a downloadable zip, patch, report, Markdown file, or something else?
   - Answer: `{{DELIVERY_SCOPE}}`

## 2.3 Mode Combination Rules

Use these defaults unless the user explicitly states otherwise:

- **New Project Genesis + Documentation Alignment**: use when creating a new repository and README/docs are required.
- **Existing Project Change + Documentation Alignment**: use when code behavior changes and docs must reflect it.
- **Existing Project Change + Notebook / Demo Update**: use when notebooks/demos must demonstrate or validate the code change.
- **Audit / Evaluation only**: use when no code changes should be made.
- **Documentation Alignment only**: use when docs must change but source must not.
- **Notebook / Demo Update only**: use when notebooks/demos change but production source must not.

---

# 3. Shared Behavioral Rules

These rules apply to every selected mode.

## 3.1 Think Before Implementing

Before making any changes, inspect the available input and report:

- what source files, docs, notebooks, tests, configs, or artifacts exist;
- what relevant behavior already exists;
- what the smallest safe implementation path is;
- what files are likely to change;
- what tests/checks are likely to run;
- what is ambiguous or blocked.

Do not proceed if ambiguity blocks implementation.

## 3.1A Required Agentic Implementation Loop

The coding agent MUST work in an inspect/implement/validate/fix/rerun loop instead of making a one-shot change.

Required loop:

1. Inspect the repository, generated project structure, or supplied source input.
2. Identify relevant install, build, run, test, lint, typecheck, packaging, notebook, and artifact-validation commands.
3. Make the smallest coherent implementation change tied to the confirmed scope.
4. Run the relevant validation commands.
5. If validation fails:
   - capture the exact failing command or method;
   - capture the relevant error output or failure summary;
   - identify the likely root cause;
   - make the smallest targeted fix;
   - rerun the same failed command before moving on.
6. Repeat the fix/rerun cycle until every required in-scope check passes or the check is blocked by a documented environment, dependency, credential, network, external-service, or source limitation.
7. Do not move to packaging, final reporting, or success claims while an in-scope failure remains unfixed and feasible to fix.
8. Do not claim success for commands, tests, notebooks, builds, exports, or validations that were not actually run.
9. If a command cannot be run, record why, what alternative validation was used if any, and whether the unrun check is blocking.

Loop report format:

| Iteration | Change Made | Command/Check Run | Result | Follow-up Fix or Blocker |
|---|---|---|---|---|
| `{{N}}` | `{{CHANGE}}` | `{{COMMAND_OR_METHOD}}` | `{{PASS | FAIL | BLOCKED}}` | `{{FIX_OR_BLOCKER}}` |

## 3.1B Required Devil's Advocate Review

The coding agent MUST run a Devil's Advocate Review before each implementation iteration and before final delivery. The review is a scope-control and evidence-control gate, not a creative expansion role.

For each proposed change, answer this table:

| Question | Answer | Evidence | Result |
|---|---|---|---|
| Is this change directly required by the confirmed scope? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| Does this preserve unrelated behavior? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| Is there repository evidence for the file, command, API, schema, or behavior being changed? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| Is this the smallest safe change? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| Does this introduce an unapproved dependency, rewrite, public contract change, or artifact change? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| Does this conflict with any non-negotiable rule? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |
| What is the likely failure mode of this change? | `{{ANSWER}}` | `{{EVIDENCE}}` | `{{PASS | BLOCKED}}` |

The Devil's Advocate Review MUST block:

- unrequested features or nice-to-haves presented as requirements;
- silent architecture, dependency, workflow, output-format, schema, or public-contract decisions;
- broad rewrites when a minimal change can satisfy the confirmed scope;
- repository-specific claims without inspected evidence;
- fake validation or success claims;
- documentation that describes desired behavior instead of actual behavior;
- touching unrelated files;
- turning an audit or starter-kit workflow into direct implementation unless explicitly requested.

If any required answer is `BLOCKED`, stop and report the blocker instead of guessing or continuing.

## 3.2 Stop Conditions

Stop before coding, editing, packaging, or reporting success when any `STOP` condition applies. Do not work around stop conditions by guessing, inventing behavior, or silently narrowing scope.

Hard stop conditions:

- Project mode is unclear or contradictory.
- Required source input is missing for an existing-project task.
- Required user answer is missing and changes behavior, public API, data schema, security posture, artifact outputs, packaging, or tests.
- The requested change conflicts with a non-negotiable rule, safety/security/privacy constraint, license constraint, or explicit out-of-scope item.
- Repository evidence contradicts the requested implementation and the conflict cannot be resolved by a minimal, safe change.
- The implementation would require credentials, private network access, paid services, unavailable external systems, or unapproved dependencies not provided in the prompt.
- Required artifacts, paths, schemas, or output contracts are unknown and cannot be inferred from verified source code.
- A requested test, notebook, build, or package step cannot run and no acceptable alternate verification method is defined.
- A destructive operation, irreversible migration, broad rewrite, mass formatting, or dependency upgrade would be required but was not explicitly authorized.

Non-blocking ambiguity:

- Minor naming, formatting, or documentation details may be handled with a recorded assumption only if they do not change behavior, public contracts, safety posture, or deliverables.

Stop-condition report format:

| Stop Condition | Why It Blocks Work | Evidence | Required User/Owner Answer |
|---|---|---|---|
| `{{STOP_CONDITION}}` | `{{WHY}}` | `{{EVIDENCE}}` | `{{REQUIRED_ANSWER}}` |

## 3.3 No Stubs, No Mocks in Runtime, No Synthetic Success

Forbidden in production/runtime code:

- stub implementations;
- placeholder business logic;
- fake integrations presented as real;
- synthetic runtime records presented as real;
- hard-coded counts or fake diagnostics;
- pretending a command, network request, validation, or export succeeded when it did not run;
- swallowing errors and reporting success;
- tests that only prove a mock works while the runtime feature remains unimplemented.

Permitted in tests only when consistent with the project’s test style:

- deterministic fixtures;
- local files;
- local HTTP test servers;
- monkeypatching;
- isolated unit-test doubles.

If test doubles are used, production behavior must still be implemented and covered by at least one meaningful non-trivial test or integration-style check where feasible.

## 3.4 Verify Actual Names and Structures

For existing projects, inspect before editing:

```text
package layout
entry points
CLI commands and flags
configuration models
data models and schemas
artifact paths
test conventions
notebook conventions
documentation conventions
logging/diagnostic conventions
packaging/build behavior
```

Do not invent files, functions, classes, flags, schemas, or commands if equivalent project structures already exist.

## 3.5 Preserve Public Contracts

Preserve existing public contracts unless the selected mode explicitly requires a breaking change.

Check and preserve:

```text
CLI command names
CLI help output
configuration file formats
environment variable names
public Python/JS/API interfaces
JSON/CSV/GeoJSON schemas
artifact names
output directory structure
notebook variable names
README promises
CI/test commands
```

If a contract must change, document the reason and update tests/docs/notebooks accordingly.

## 3.6 Minimal Correct Change

Make the smallest complete change that satisfies the task.

Do not:

- rewrite unrelated systems;
- rename public APIs unnecessarily;
- add new frameworks without justification;
- create duplicate parallel implementations;
- hard-code project-specific examples unless explicitly requested;
- modify unrelated formatting across the repository;
- upgrade unrelated dependencies;
- hide large behavior changes inside documentation edits.

Minimal does **not** mean incomplete. The change must fully satisfy the acceptance criteria, update affected tests/docs/artifacts, and preserve existing behavior outside the requested scope.

## 3.7 Diff Discipline

Diff discipline is mandatory for existing-project changes, notebook/demo updates, documentation alignment, and any new project generated from an existing reference.

Required behavior:

- Keep the diff limited to the selected project modes and stated scope.
- Inspect existing project style, patterns, naming, and file layout before editing.
- Prefer extending existing modules over creating parallel implementations.
- Avoid broad rewrites unless the prompt explicitly requires them.
- Do not reformat unrelated files or unrelated sections of files.
- Do not reorder imports, rename symbols, move files, or restructure directories unless required for the task.
- Do not upgrade, remove, or add dependencies unless required and recorded in the dependency ledger.
- Do not mix unrelated cleanup with feature implementation.
- Do not modify generated, vendored, lock, build, or binary files unless that is explicitly required and verified.
- If an automated formatter, generator, or notebook execution changes unrelated content, revert unrelated hunks before final packaging.
- Every changed file must have a reason tied to a requirement, bug fix, documentation correction, test update, or packaging need.

Diff planning questions:

1. What files are expected to change and why?
2. What public contracts could be affected by these changes?
3. What files must not be touched?
4. Which changes are source changes, test changes, documentation changes, notebook/demo changes, generated artifact changes, or packaging-only changes?
5. Could this be solved with fewer files changed?
6. Are any changes caused only by formatting, tooling, environment noise, or notebook metadata? If yes, revert them unless explicitly required.

Diff discipline ledger:

| File / Path | Change Type | Reason for Change | Requirement / Evidence | Public Contract Impact | Verification Needed | Status |
|---|---|---|---|---|---|---|
| `{{FILE_OR_PATH_1}}` | `{{SOURCE | TEST | DOC | NOTEBOOK | ARTIFACT | CONFIG | PACKAGING}}` | `{{WHY}}` | `{{REQUIREMENT_OR_EVIDENCE}}` | `{{NONE | POSSIBLE | YES_DETAILS}}` | `{{CHECK}}` | `{{TODO | PASS | BLOCKED}}` |
| `{{FILE_OR_PATH_2}}` | `{{SOURCE | TEST | DOC | NOTEBOOK | ARTIFACT | CONFIG | PACKAGING}}` | `{{WHY}}` | `{{REQUIREMENT_OR_EVIDENCE}}` | `{{NONE | POSSIBLE | YES_DETAILS}}` | `{{CHECK}}` | `{{TODO | PASS | BLOCKED}}` |

Pre-final diff review gate:

| Check | Required Result | Status | Notes |
|---|---|---|---|
| Changed files reviewed | Every changed file is intentional | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Unrelated reformatting removed | No unrelated formatting-only churn remains | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Public contracts preserved or documented | Any contract change is explicit and tested | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Dependency changes justified | No unexplained dependency churn | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Generated files intentional | Generated artifacts are current and required | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Secrets/local paths absent | No secrets or local-only paths introduced | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |

If a diff cannot be reviewed because no VCS metadata is available, inspect file lists, timestamps, package contents, and the implementation report instead. Do not claim a clean diff; state the verification method actually used.

## 3.8 Regeneration Readiness

Regeneration readiness means the delivered project, prompt, documentation, and implementation report contain enough accurate information for a future LLM or developer to recreate, maintain, or extend the project with minimal ambiguity.

This section is mandatory for:

- new project genesis tasks;
- major existing-project changes;
- architecture, CLI, API, schema, artifact, notebook, or packaging changes;
- documentation alignment tasks;
- any task where the user asks for prompts, docs, or repository materials to support future regeneration.

Required behavior:

- Keep the final prompt self-contained.
- Preserve the project purpose, architecture, constraints, commands, artifact paths, and acceptance criteria in durable documentation.
- Update README/docs/notebooks/prompts when behavior, commands, configuration, artifacts, schemas, or workflow expectations change.
- Document required dependencies, environment variables, credentials, external services, and known unavailable checks.
- Document how to run, test, validate, package, and troubleshoot the project.
- Do not rely on prior chats, hidden assumptions, or unprovided files to explain essential behavior.
- Do not include fake examples that look runnable unless they actually are runnable; label conceptual examples clearly.
- Include known limitations and intentional non-goals.
- Ensure generated artifacts and docs describe actual implemented behavior, not desired future behavior.

Regeneration-readiness questions:

1. Could a future LLM or developer recreate the intended project behavior using only this prompt, the delivered repository/package, and included docs?
2. What architecture, workflow, command, schema, artifact, or environment detail would be missing?
3. Are there hidden assumptions from the current conversation that must be written into the prompt/docs?
4. Are setup, run, test, validation, and packaging commands documented accurately?
5. Are source code and notebooks/demos clearly separated?
6. Are constraints such as no stubs, no mocks, safety rules, blocked actions, or allowed sources preserved?
7. Are all new outputs, diagnostics, reports, generated files, and cleanup rules documented?
8. Are known limitations and failed/skipped checks documented instead of hidden?

Regeneration readiness ledger:

| Area | Required Regeneration Detail | Where It Is Documented | Status | Notes |
|---|---|---|---|---|
| Purpose and scope | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Architecture / layout | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Setup and dependencies | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| CLI/API/UI workflow | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Configuration / env vars | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Data schemas / artifacts | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Tests / validation | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Packaging / cleanup | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Safety / policy constraints | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |
| Known limitations | `{{DETAIL}}` | `{{FILE_OR_SECTION}}` | `{{TODO | PASS | BLOCKED | NOT_APPLICABLE}}` | `{{NOTES}}` |

Regeneration readiness acceptance criteria:

- A future implementer can identify what the project does and does not do.
- A future implementer can install, run, test, and package the project from documented commands.
- A future implementer can find the source of truth for each public command, schema, artifact, and workflow.
- A future implementer can see which checks passed, failed, or were skipped and why.
- No essential behavior depends on unstated prior conversation context.


## 3.9 Source / Notebook / Demo Separation

Production logic belongs in production source code.

Notebook/demo/display logic belongs in notebooks or demo files.

Do not:

- patch source files from notebook cells;
- duplicate production logic in notebooks;
- create notebook-only helper packages inside production source directories;
- make tests depend on manual notebook execution unless that is already the project convention.

Notebook/demo updates may load, display, summarize, or validate artifacts, but source code must generate correct artifacts independently.

## 3.10 Safety, Security, Privacy, and Policy Constraints

Fill this section for the project.

```markdown
Project-Specific Safety Constraints:
1. {{PROJECT_SAFETY_CONSTRAINT_1}}
2. {{PROJECT_SAFETY_CONSTRAINT_2}}
3. {{PROJECT_SAFETY_CONSTRAINT_3}}
```

Embedded questions:

1. What actions are explicitly forbidden?
2. Are there data, network, security, privacy, compliance, licensing, or rate-limit constraints?
3. Are there blocked sources, allowed sources, credentials, tokens, or access rules?
4. Does the task touch user data, external systems, public APIs, security-sensitive logic, or generated artifacts?
5. What must be logged, redacted, excluded, or never persisted?

Do not weaken existing safety/security/privacy constraints.

## 3.11 Dependency Policy

Before adding or changing dependencies, answer:

1. Is this dependency already present?
2. Is there an existing project dependency that can do the job?
3. Is the new dependency runtime or development-only?
4. Is the license acceptable for the project?
5. Does it work in the target environment?
6. Does it introduce network, binary, system-package, or platform-specific requirements?

Record dependency changes:

| Dependency | Added/Changed/Removed | Reason | Runtime or Dev | Compatibility Notes |
|---|---|---|---|---|
| `{{DEPENDENCY_NAME}}` | `{{CHANGE_TYPE}}` | `{{REASON}}` | `{{RUNTIME_OR_DEV}}` | `{{NOTES}}` |

## 3.12 Diagnostics and Artifact Discipline

If the task creates artifacts, logs, exports, reports, dashboards, notebooks, or generated files:

- use deterministic, documented paths;
- write machine-readable outputs where useful;
- include human-readable summaries where useful;
- do not report artifacts as generated unless they exist;
- include enough diagnostic detail to inspect failures;
- preserve existing artifact contracts when possible;
- add tests or checks that verify expected artifacts are created.

Required artifact plan:

| Artifact | Producer | Path | Format | Required? | Validation Check |
|---|---|---|---|---|---|
| `{{ARTIFACT_NAME}}` | `{{SOURCE_OR_NOTEBOOK}}` | `{{PATH}}` | `{{FORMAT}}` | `{{YES_OR_NO}}` | `{{CHECK}}` |

## 3.13 Documentation Discipline

Documentation must match actual behavior.

Do not document unimplemented features as available.

For documentation changes, verify:

- command examples run or are clearly marked conceptual;
- paths match actual output paths;
- flags/config names match code;
- limitations are stated honestly;
- setup instructions match dependencies;
- generated artifacts are accurately described.

## 3.14 Test and Validation Discipline

Tests must verify behavior, not implementation theater.

For every meaningful change, add or update at least one relevant validation path unless impossible. If impossible, explain why.
After any validation failure that is in scope and feasible to fix, make a targeted fix and rerun the same failed command. Continue this loop until the check passes or is honestly marked blocked with evidence.

Validation may include:

- unit tests;
- integration tests;
- CLI smoke tests;
- artifact-existence checks;
- schema validation;
- notebook execution checks;
- lint/type checks;
- manual verification notes for external dependencies.

## 3.15 Cleanup Discipline

Before packaging or final response:

- remove cache directories;
- remove temporary files;
- remove build artifacts not intended for delivery;
- remove test scratch outputs unless explicitly requested;
- do not include virtual environments;
- do not include secrets, tokens, local credentials, or machine-specific paths;
- ensure generated package is clean and reproducible.

Common directories/files to exclude unless intentionally required:

```text
__pycache__/
.pytest_cache/
.mypy_cache/
.ruff_cache/
.ipynb_checkpoints/
node_modules/
dist/
build/
.coverage
.DS_Store
*.pyc
*.pyo
*.tmp
*.log
.env
.env.*
```

---

# 4. Mode-Specific Body

Include only the relevant selected mode sections in the final project-specific prompt.

---

## 4A. New Project Genesis

Use this mode when the requested deliverable is a brand-new project or codebase.

### 4A.1 New Project Goal

Create a new project named `{{PROJECT_NAME}}` that does the following:

```text
{{NEW_PROJECT_GOAL}}
```

### 4A.2 Required New Project Inputs

| Input | Answer |
|---|---|
| Primary user/problem | `{{TARGET_USER_OR_PROBLEM}}` |
| Core features | `{{CORE_FEATURES}}` |
| Non-goals | `{{NON_GOALS}}` |
| Language/framework preference | `{{LANGUAGE_FRAMEWORK}}` |
| CLI/API/UI requirements | `{{CLI_API_UI_REQUIREMENTS}}` |
| Data/storage requirements | `{{DATA_STORAGE_REQUIREMENTS}}` |
| External integrations | `{{EXTERNAL_INTEGRATIONS}}` |
| Runtime environment | `{{RUNTIME_ENVIRONMENT}}` |
| Packaging format | `{{PACKAGING_FORMAT}}` |
| Test requirements | `{{TEST_REQUIREMENTS}}` |
| Documentation requirements | `{{DOC_REQUIREMENTS}}` |

### 4A.3 New Project Architecture Questions

Before generating code, answer:

1. What package/module layout should be created?
2. What are the main domain objects or data models?
3. What commands, APIs, routes, or UI screens are required?
4. What configuration model is required?
5. What artifacts or outputs must the project generate?
6. What tests prove the first version works?
7. What setup commands should a user run?
8. What assumptions would change the architecture?

### 4A.4 Required New Project Structure

Propose and then create the smallest complete structure.

```text
{{PROJECT_NAME}}/
  README.md
  {{PACKAGE_OR_APP_DIRECTORY}}/
    {{SOURCE_FILES}}
  tests/
    {{TEST_FILES}}
  docs/
    {{OPTIONAL_DOC_FILES}}
  examples/
    {{OPTIONAL_EXAMPLES}}
  {{CONFIG_FILES}}
```

Do not create empty placeholder files unless they are required by the language/framework and contain meaningful content.

### 4A.5 New Project Implementation Requirements

The generated project must:

- run from a clean checkout or extracted zip;
- include setup instructions;
- include at least one meaningful runnable example or command;
- include tests that validate core behavior;
- include error handling for expected invalid input;
- include clear configuration defaults;
- avoid fake services or synthetic success in runtime code;
- include documentation that matches actual implemented behavior.

### 4A.6 New Project Acceptance Criteria

The project is complete only when:

- `{{ACCEPTANCE_CRITERION_1}}`
- `{{ACCEPTANCE_CRITERION_2}}`
- `{{ACCEPTANCE_CRITERION_3}}`
- tests/checks listed in the verification matrix pass or failures are explained;
- the final package excludes cache and temporary files.

---

## 4B. Existing Project Change

Use this mode when modifying an existing repository, source zip, branch, or package.

### 4B.1 Existing Project Change Goal

Modify the existing project to implement:

```text
{{EXISTING_PROJECT_CHANGE_GOAL}}
```

### 4B.2 Existing Project Inspection Requirements

Before editing, inspect and report:

1. Project layout.
2. Relevant production modules/classes/functions.
3. Relevant CLI/API/UI entry points.
4. Relevant configuration/env variables.
5. Existing artifacts and schemas.
6. Existing tests and test framework.
7. Existing docs and examples.
8. Any code paths that already partially implement the requested behavior.

### 4B.3 Existing Project Change Scope

| Area | In Scope? | Required Change | Preserve Existing Behavior? |
|---|---:|---|---|
| Production source | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| CLI/API/UI | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Configuration | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Artifacts/outputs | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Tests | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Notebooks/demos | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Documentation | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |
| Packaging | `{{YES_NO}}` | `{{CHANGE}}` | `{{YES_NO_DETAILS}}` |

### 4B.4 Existing Project Embedded Questions

Answer from repository evidence before implementation:

1. What is the current behavior?
2. Where is the behavior implemented?
3. What exact behavior should change?
4. What behavior must remain unchanged?
5. What tests currently cover this area?
6. What tests are missing and should be added?
7. What artifacts/docs/notebooks must be updated?
8. What migration or backward compatibility concerns exist?
9. What is the smallest safe source change?
10. What could break if this is implemented incorrectly?

### 4B.5 Existing Project Implementation Requirements

The implementation must:

- use existing project patterns where possible;
- preserve public contracts unless explicitly changed;
- avoid broad rewrites;
- avoid source-specific hard-coding unless required and documented;
- add/update tests for the changed behavior;
- update docs/notebooks only where behavior changed;
- keep production logic out of notebooks;
- emit/validate required artifacts if the task changes artifact behavior;
- maintain clean packaging.

### 4B.6 Existing Project Acceptance Criteria

The change is complete only when:

- requested behavior is implemented in production code;
- existing relevant behavior remains compatible;
- new or updated tests validate the change;
- docs/notebooks/artifacts are aligned if in scope;
- no stubs, fake runtime behavior, or synthetic success were introduced;
- verification matrix is completed;
- final package is clean.

---

## 4C. Audit / Evaluation

Use this mode when the task is to review, evaluate, compare, inspect, or recommend without changing code.

### 4C.1 Audit Goal

Audit/evaluate the following:

```text
{{AUDIT_EVALUATION_GOAL}}
```

### 4C.2 Audit Scope

| Area | Include? | Notes |
|---|---:|---|
| Architecture | `{{YES_NO}}` | `{{NOTES}}` |
| Source code quality | `{{YES_NO}}` | `{{NOTES}}` |
| Runtime behavior | `{{YES_NO}}` | `{{NOTES}}` |
| Security/safety | `{{YES_NO}}` | `{{NOTES}}` |
| Performance | `{{YES_NO}}` | `{{NOTES}}` |
| Tests | `{{YES_NO}}` | `{{NOTES}}` |
| Documentation | `{{YES_NO}}` | `{{NOTES}}` |
| Packaging | `{{YES_NO}}` | `{{NOTES}}` |
| External comparison | `{{YES_NO}}` | `{{NOTES}}` |

### 4C.3 Audit Questions

Answer using evidence:

1. What works well?
2. What is incomplete, fragile, risky, or inconsistent?
3. What behavior is documented but not implemented?
4. What behavior is implemented but not documented?
5. What test coverage exists?
6. What critical tests are missing?
7. What safety/security concerns exist?
8. What performance or scaling concerns exist?
9. What are the highest-value improvements?
10. What should not be changed?

### 4C.4 Audit Report Format

Produce a report with:

```markdown
# Audit Report: {{PROJECT_NAME}}

## Executive Summary
## Evidence Reviewed
## What Works Well
## Gaps / Risks
## Recommendations
## Prioritized Implementation Plan
## Suggested Tests
## Open Questions
## Appendix: File/Artifact Evidence
```

Do not modify source files in audit-only mode.

### 4C.5 Audit Acceptance Criteria

The audit is complete only when:

- findings are grounded in inspected evidence;
- recommendations are prioritized;
- uncertainty is explicitly stated;
- no unsupported claims are made;
- no source files are modified unless another selected mode permits it.

---

## 4D. Notebook / Demo Update

Use this mode when notebooks, demos, examples, dashboards, or review UIs must be created or updated.

### 4D.1 Notebook / Demo Goal

Create or update notebook/demo assets to demonstrate or validate:

```text
{{NOTEBOOK_DEMO_GOAL}}
```

### 4D.2 Notebook / Demo Scope

| Asset | Create/Update/Leave Alone | Purpose | Source Dependency |
|---|---|---|---|
| `{{NOTEBOOK_OR_DEMO_FILE}}` | `{{CREATE_UPDATE_LEAVE}}` | `{{PURPOSE}}` | `{{SOURCE_DEPENDENCY}}` |

### 4D.3 Notebook / Demo Questions

Before editing, answer:

1. What notebooks/demos already exist?
2. What source code behavior do they rely on?
3. What variables or setup cells are expected?
4. What artifacts are loaded or displayed?
5. What outputs should be visible to the user?
6. What validation can be performed inside the notebook/demo?
7. What must remain separate from production source?
8. Does the notebook/demo need to run in Colab, local Jupyter, browser, or another environment?

### 4D.4 Notebook / Demo Requirements

Notebook/demo changes must:

- not patch production source code from cells;
- not duplicate production logic;
- not silently fetch unrelated remote code when local/source-package execution is expected;
- clearly separate setup, execution, artifact loading, display, and validation;
- include visible diagnostics for missing artifacts or failed commands;
- avoid hiding errors;
- keep output examples honest and reproducible where possible;
- update markdown cells to match the current source behavior.

### 4D.5 Notebook / Demo Acceptance Criteria

The notebook/demo update is complete only when:

- it references actual source behavior and artifact paths;
- it does not contain stale instructions;
- it includes validation or diagnostics appropriate to the task;
- it can be run in the target environment or limitations are documented;
- production code remains independent of notebook execution.

---

## 4E. Documentation Alignment

Use this mode when README, docs, prompts, examples, changelogs, or generated documentation must be created or updated.

### 4E.1 Documentation Goal

Update documentation to accurately describe:

```text
{{DOCUMENTATION_GOAL}}
```

### 4E.2 Documentation Scope

| Document | Create/Update/Leave Alone | Required Change | Evidence Source |
|---|---|---|---|
| `{{DOC_FILE}}` | `{{CREATE_UPDATE_LEAVE}}` | `{{REQUIRED_CHANGE}}` | `{{CODE_OR_ARTIFACT_EVIDENCE}}` |

### 4E.3 Documentation Questions

Before editing docs, answer:

1. What docs currently mention the changed area?
2. What docs are stale, missing, or misleading?
3. What code/tests/artifacts verify the correct behavior?
4. What examples need to change?
5. What limitations or warnings must be added?
6. Should docs include commands, schemas, artifact paths, screenshots, or troubleshooting?
7. Are generated docs or notebooks also affected?

### 4E.4 Documentation Requirements

Documentation must:

- match actual implemented behavior;
- use real commands, flags, paths, and schemas;
- avoid promising unimplemented features;
- clearly label conceptual examples if not directly runnable;
- include limitations and failure modes where relevant;
- avoid references to prior chats or unavailable prompt files;
- be self-contained enough for a new reader.

### 4E.5 Documentation Acceptance Criteria

Documentation alignment is complete only when:

- all changed behavior is documented where appropriate;
- stale docs are corrected or removed;
- examples are accurate;
- no unsupported claims remain;
- documentation changes are included in the verification matrix.

---

# 5. Verification Matrix

Complete this matrix before final response.

## 5.1 Required Verification Matrix

| Check ID | Mode | Command / Method | Expected Result | Actual Result | Pass/Fail | Evidence / Notes |
|---|---|---|---|---|---|---|
| V1 | `{{MODE}}` | `{{COMMAND_OR_METHOD}}` | `{{EXPECTED}}` | `{{ACTUAL}}` | `{{PASS_FAIL}}` | `{{NOTES}}` |
| V2 | `{{MODE}}` | `{{COMMAND_OR_METHOD}}` | `{{EXPECTED}}` | `{{ACTUAL}}` | `{{PASS_FAIL}}` | `{{NOTES}}` |
| V3 | `{{MODE}}` | `{{COMMAND_OR_METHOD}}` | `{{EXPECTED}}` | `{{ACTUAL}}` | `{{PASS_FAIL}}` | `{{NOTES}}` |

## 5.2 Suggested Verification Categories

Use only the checks relevant to the selected modes.

### Source / Build Checks

```bash
{{BUILD_COMMAND}}
{{INSTALL_COMMAND}}
{{LINT_COMMAND}}
{{TYPECHECK_COMMAND}}
```

### Test Checks

```bash
{{UNIT_TEST_COMMAND}}
{{INTEGRATION_TEST_COMMAND}}
{{CLI_SMOKE_TEST_COMMAND}}
```

### Artifact Checks

```bash
{{ARTIFACT_EXISTENCE_CHECK}}
{{ARTIFACT_SCHEMA_CHECK}}
{{ARTIFACT_CONTENT_CHECK}}
```

### Notebook / Demo Checks

```bash
{{NOTEBOOK_EXECUTION_CHECK}}
{{NOTEBOOK_STATIC_CHECK}}
{{DEMO_BUILD_OR_RUN_CHECK}}
```

### Documentation Checks

```bash
{{DOC_LINK_CHECK}}
{{DOC_COMMAND_EXAMPLE_CHECK}}
{{DOC_STALENESS_REVIEW}}
```

### Packaging Checks

```bash
{{PACKAGE_CREATION_COMMAND}}
{{PACKAGE_CONTENTS_CHECK}}
{{CACHE_CLEANUP_CHECK}}
```

## 5.3 Failure Reporting Rule

If a verification check fails:

1. Do not hide it.
2. Record the exact command/method.
3. Record the failure output or summary.
4. Explain whether the failure is caused by the implementation, environment, missing dependency, missing credential, or pre-existing issue.
5. Fix it if it is in scope and feasible.
6. Rerun the same failed command or verification method after the fix.
7. Repeat the fix/rerun cycle until the check passes or is honestly blocked.
8. If not fixed, list it under final known limitations with the blocker and evidence.

---

# 6. Packaging / Final Response Rules

## 6.1 Repository Cleanliness Gate

Before packaging or final response, verify repository/package cleanliness. This gate is required even when the deliverable is a Markdown/report-only artifact if temporary files were created.

MUST exclude unless explicitly required:

- cache directories;
- virtual environments;
- dependency caches;
- build outputs not intended for delivery;
- notebook checkpoints;
- test scratch directories;
- temporary downloads;
- credentials, tokens, secrets, `.env` files, API keys, or local machine paths;
- editor/system junk files;
- unrelated external repositories;
- generated files that are stale or inconsistent with the implementation.

Cleanliness verification methods may include:

```bash
{{LIST_PACKAGE_CONTENTS_COMMAND}}
{{FIND_CACHE_DIRECTORIES_COMMAND}}
{{FIND_SECRET_LIKE_FILES_COMMAND}}
{{CHECK_ZIP_CONTENTS_COMMAND}}
```

Repository cleanliness ledger:

| Check | Method | Result | Notes |
|---|---|---|---|
| Cache directories removed | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |
| Temporary files removed | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |
| Virtual environments excluded | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |
| Secrets/local paths excluded | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |
| Package contents reviewed | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |
| Required files included | `{{METHOD}}` | `{{PASS | FAIL | NOT CHECKED}}` | `{{NOTES}}` |

Do not provide a downloadable package until this gate is completed or any skipped check is explicitly reported with a reason.

## 6.2 Packaging Requirements

If packaging is requested, produce:

```text
{{FINAL_PACKAGE_NAME}}
```

Package must include:

- updated source files in the correct repository structure;
- updated tests if applicable;
- updated docs if applicable;
- updated notebooks/demos if applicable;
- required generated artifacts if applicable;
- a change summary or implementation report if requested.

Package must exclude:

- cache directories;
- virtual environments;
- dependency caches;
- local credentials or secrets;
- unrelated temporary outputs;
- editor/system junk files;
- copied external repositories not required for delivery.

## 6.3 Final Response Format

The final response must include:

```markdown
## Completed
- {{SUMMARY_OF_COMPLETED_WORK}}

## Files Changed / Created
- {{FILE_1}} — {{WHY}}
- {{FILE_2}} — {{WHY}}

## Verification
| Check | Result | Notes |
|---|---|---|
| {{CHECK}} | {{PASS_FAIL}} | {{NOTES}} |

## Deliverable
- {{DOWNLOAD_LINK_OR_BRANCH_OR_PATCH_LOCATION}}

## Known Limitations / Follow-Up
- {{LIMITATION_OR_NONE}}
```

Do not claim success for work that was not completed.

Do not say tests passed unless they were actually run and passed.

Do not say a file was packaged unless it exists in the final package.

## 6.4 Final Implementation Report Stub

If an implementation report is requested, include this file in the package:

```markdown
# Implementation Report: {{PROMPT_TITLE}}

## Summary
{{WHAT_CHANGED}}

## Scope
{{IN_SCOPE_AND_OUT_OF_SCOPE}}

## Repository Evidence Used
{{FILES_AND_BEHAVIOR_INSPECTED}}

## Implementation Details
{{KEY_CHANGES}}

## Tests and Verification
{{COMMANDS_AND_RESULTS}}

## Artifacts Produced
{{ARTIFACTS_AND_PATHS}}

## Documentation Updates
{{DOC_CHANGES}}

## Diff Discipline Review
{{DIFF_DISCIPLINE_SUMMARY}}

## Regeneration Readiness
{{REGENERATION_READINESS_SUMMARY}}

## Cleanup Performed
{{CLEANUP_SUMMARY}}

## Known Limitations
{{LIMITATIONS_OR_NONE}}
```

---

## 6.5 Final Quality Gate

Before delivering the prompt, package, patch, or report, ask:

> Would I show this to my boss, a senior maintainer, or the project owner as a complete and honest implementation prompt/report?

If the answer is no, continue revising before delivery.

Quality gate checks:

| Check | Required Result | Status | Notes |
|---|---|---|---|
| Complete | The selected mode body fully covers the task | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Honest | No unverified success claims or hidden failures | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Reusable | The prompt/package is self-contained and regeneration-ready where applicable | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Maintainable | Diff discipline and minimal-change rules are satisfied | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Verifiable | Concrete checks exist and results are reported | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |
| Clean | Package contents are reviewed and free of junk/secrets | `{{TODO | PASS | BLOCKED}}` | `{{NOTES}}` |

If any quality gate is `BLOCKED`, report the blocker instead of presenting the work as complete.

---

# 7. Required Prompt Finalization Checklist

Before using this template as a final project-specific prompt, confirm:

- [ ] All required placeholders are replaced or marked `NOT APPLICABLE` with a reason.
- [ ] Exactly one or more project modes are selected.
- [ ] Irrelevant mode bodies are removed.
- [ ] The prompt is self-contained.
- [ ] No references to prior chats or unavailable files remain.
- [ ] The no-stub/no-synthetic-runtime rules remain intact.
- [ ] Safety/security/privacy constraints are explicit.
- [ ] In-scope and out-of-scope sections are clear.
- [ ] Acceptance criteria are concrete.
- [ ] Prompt assembly instructions have been followed.
- [ ] Rule severity is preserved for non-negotiable requirements and prohibitions.
- [ ] Stop conditions are explicit and unresolved blockers are marked `BLOCKED`.
- [ ] Diff discipline is included for existing-project, notebook, demo, and documentation changes.
- [ ] Verification matrix is populated with expected checks.
- [ ] Repository cleanliness gate is included when packaging or generated files are involved.
- [ ] Regeneration readiness is addressed for new projects, major changes, and docs-alignment tasks.
- [ ] Packaging/final-response rules match the requested deliverable.

---

# 8. Compact Minimal Variant

Use this compact variant only for small, low-risk tasks. Do not use it when safety, artifacts, notebooks, packaging, or public APIs are involved.

```markdown
# {{AGENT_TOOL_NAME}} Prompt: {{PROMPT_TITLE}}

## Mode
- [ ] New Project Genesis
- [ ] Existing Project Change
- [ ] Audit / Evaluation
- [ ] Notebook / Demo Update
- [ ] Documentation Alignment

## Task
{{ONE_SENTENCE_TASK_DESCRIPTION}}

## Required Context
- Project: {{PROJECT_NAME}}
- Source input: {{SOURCE_INPUT}}
- Runtime: {{RUNTIME_ENVIRONMENT}}
- Deliverable: {{DELIVERABLE}}

## Non-Negotiable Rules
- Severity: `MUST` and `FORBIDDEN` rules are non-negotiable; unresolved `STOP` conditions block implementation.
- Inspect existing source before editing.
- Do not invent files, functions, flags, or schemas.
- No stubs, fake runtime behavior, synthetic success, or placeholder business logic.
- Preserve public contracts unless explicitly changed.
- Keep production logic out of notebooks/demos.
- Maintain diff discipline: no unrelated rewrites, mass formatting, or dependency churn.
- Update tests/docs/artifacts only where in scope.
- Clean caches/temp files before delivery and verify package contents.
- Follow the required agentic implementation loop: inspect, implement, validate, fix, rerun, and repeat until checks pass or blockers are documented.
- Address regeneration readiness when creating a new project or making a major change.

## Scope
In scope:
{{IN_SCOPE}}

Out of scope:
{{OUT_OF_SCOPE}}

## Required Questions Before Implementation
1. What relevant files and code paths exist?
2. What is the smallest safe change?
3. What tests/checks will verify the result?
4. What ambiguity or conflict exists?
5. Are any stop conditions unresolved?
6. What files are expected to change and why?

## Acceptance Criteria
- {{ACCEPTANCE_CRITERION_1}}
- {{ACCEPTANCE_CRITERION_2}}
- {{ACCEPTANCE_CRITERION_3}}

## Verification
Run or explain:
- {{VERIFY_COMMAND_1}}
- {{VERIFY_COMMAND_2}}

## Final Response
Summarize files changed, verification results, repository cleanliness, deliverable location, regeneration-readiness notes if applicable, and known limitations.
```


## Audit / Understanding-Only Output Rule

If the selected mode is audit/evaluation and the user only wants to understand a codebase, the final output should be a standalone Markdown assessment/report, not an implementation prompt. Do not convert recommendations into code changes unless the user explicitly requests a follow-up implementation prompt.
