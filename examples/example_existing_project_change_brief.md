# Example: Existing Project Change Brief

## User request

> I uploaded my task tracker app. I want to add CSV export, but I do not want the UI redesigned.

## Example intake question

> What should this project be called in the final prompt? If the repository name is acceptable, I can use that; otherwise I can use your preferred name or make a reasonable working-name guess.

## Example brief summary

```markdown
# Existing Project Change Brief

## 0. Project Naming

- Repository name: task-tracker
- User-provided project name: Task Tracker
- LLM-generated working name allowed: not needed; repository name is acceptable
- Final project name to reference while building: Task Tracker
- Suggested slug/package-safe name: task-tracker

## Requested Change

Add CSV export for task data from the existing task tracker application.

## Current Behavior to Preserve

- Existing task creation/edit/delete behavior must remain unchanged.
- Existing UI layout must not be redesigned.
- Existing data format should remain backward compatible.

## Proposed Implementation Scope

- Add export function near existing task persistence/service layer.
- Add one UI control only if the project already has an appropriate toolbar/actions area.
- Add tests for CSV escaping, headers, empty task list, and normal task list.
- Update README with export instructions.

## Non-Goals

- No UI redesign.
- No import feature unless separately requested.
- No cloud sync.
```
