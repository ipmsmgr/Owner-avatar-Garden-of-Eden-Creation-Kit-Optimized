# Example: Fork Project Brief

## User request

> I uploaded a recipe manager app. I want to fork it into a meal-planning app for weekly grocery lists.

## Example intake question

> What should the new project be called? If you do not have a name yet, should I choose a reasonable working name to use in the fork brief, final prompt, package names, filenames, and docs?

## Example brief summary

```markdown
# Fork Project Brief

## 0. Project Naming

- Source repository name: recipe-manager
- New project name: Weekly Meal Planner
- LLM-generated working name allowed: not needed; user provided the name
- Final project name to reference while building: Weekly Meal Planner
- Suggested slug/package-safe name: weekly-meal-planner

## New Project Identity

- New project name: Weekly Meal Planner
- New purpose: Plan weekly meals and generate grocery lists.

## Fork Strategy

- [x] Clean derivative using selected existing code

## Preserve

- Recipe data model as a starting point.
- Basic local storage approach.
- Existing test setup if functional.

## Remove

- Social sharing features.
- Old branding and old README language.

## Redesign

- Main workflow changes from recipe cataloging to weekly planning.
- Add grocery-list generation from selected meals.

## Acceptance Criteria

- User can add recipes.
- User can assign recipes to days of the week.
- User can generate a grocery list.
- Project branding and docs no longer refer to the original recipe manager name unless attribution requires it.
```
