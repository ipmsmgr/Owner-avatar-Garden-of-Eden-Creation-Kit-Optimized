# Example: Idea to Project Brief

## User idea

```text
I want an app that helps small landscaping businesses remember which customers need follow-ups and when to call them.
```

## Example intake questions

1. What should this project be called? If you do not have a name yet, should I choose a reasonable working name to use in the brief, final prompt, package names, filenames, and docs?
2. Should this be a web app, desktop app, mobile app, CLI, or spreadsheet-like tool?
3. Who will use it: one person, a team, or multiple businesses?
4. What customer details should be stored?
5. What should trigger a follow-up reminder?
6. Should reminders be shown in the app, sent by email, or exported?
7. Does the first version need login/authentication?
8. Should the app store data locally or in a database?
9. Do you have a preferred tech stack?
10. What is out of scope for version 1?
11. What does a successful first version look like?

## Example Project Brief

```markdown
# Project Brief: Follow-Up Tracker

## 0. Project Naming

- User-provided name: Follow-Up Tracker
- LLM-generated working name allowed: not needed; user accepted this name
- Final project name to reference while building: Follow-Up Tracker
- Suggested slug/package-safe name: follow-up-tracker

## 1. Summary

Follow-Up Tracker is a simple web app for small landscaping businesses to track customers, jobs, and follow-up reminders.

## 2. Problem Statement

Small service businesses often forget to follow up with customers after estimates, seasonal work, or completed jobs. This project provides a lightweight reminder system.

## 3. Target Users

- Owner/operator of a small landscaping business
- Office assistant managing customer follow-ups

## 4. Project Mode

- [x] New Project Genesis

## 5. Application Type

- [x] Web app

## 6. Core User Workflow

1. User adds a customer.
2. User creates a follow-up reminder.
3. App shows upcoming and overdue follow-ups.
4. User marks a follow-up complete.

## 7. Inputs

| Input | Source | Required? | Notes |
|---|---|---:|---|
| Customer name | user | yes | text field |
| Phone/email | user | no | at least one recommended |
| Follow-up date | user | yes | date picker |
| Notes | user | no | free text |

## 8. Outputs / Artifacts

| Output | Format | Required? | Notes |
|---|---|---:|---|
| Customer list | web UI | yes | sortable/filterable |
| Reminder list | web UI | yes | upcoming and overdue |

## 9. Data Storage / Persistence

- Storage needed: yes
- Proposed storage: local SQLite database
- Data retention expectations: persistent across app restarts

## 10. External Services / APIs

None for version 1.

## 11. Authentication / Permissions

No authentication for version 1. Local single-user app.

## 12. Technical Preferences

- Language: DEFAULTED to Python
- Framework: DEFAULTED to FastAPI + simple frontend
- Database: DEFAULTED to SQLite
- Deployment target: local machine

## 13. Required Features for Version 1

- Add/edit/delete customers
- Add/edit/delete follow-up reminders
- View upcoming reminders
- View overdue reminders
- Mark reminders complete
- README with setup/run/test commands

## 14. Explicit Non-Goals for Version 1

- Email/SMS reminders
- Multi-user login
- Cloud deployment
- Mobile app

## 15. Definition of Done

- [ ] App runs locally.
- [ ] User can create customers.
- [ ] User can create follow-up reminders.
- [ ] Upcoming and overdue reminders are visible.
- [ ] Data persists in SQLite.
- [ ] README explains setup, run, and test commands.
- [ ] AGENTS.md exists.
```
