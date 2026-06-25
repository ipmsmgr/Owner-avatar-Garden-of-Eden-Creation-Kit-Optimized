# Final Prompt Artifact Checklist

<!-- Apply `checklists/devils_advocate_gate.md` before finalizing this workflow. -->

Before ending an implementation-prompt workflow, confirm:

- [ ] The user selected or confirmed the workflow mode.
- [ ] The LLM asked focused intake questions.
- [ ] The LLM created the correct brief, assessment, or fork/change brief.
- [ ] The user confirmed or corrected the brief/assessment.
- [ ] The final prompt is standalone.
- [ ] The final prompt contains no unresolved placeholders unless marked `BLOCKED`.
- [ ] The final prompt includes non-negotiable rules.
- [ ] The final prompt includes stop conditions.
- [ ] The final prompt includes diff discipline when code may be modified.
- [ ] The final prompt includes the required agentic implementation loop: inspect, implement, validate, fix, rerun, repeat until pass or blocked.
- [ ] The final prompt includes the required Devil's Advocate Review.
- [ ] The final prompt includes validation requirements.
- [ ] The final prompt includes documentation requirements.
- [ ] The final prompt includes repository cleanliness rules.
- [ ] The final prompt includes final response/reporting requirements for the coding agent.
- [ ] The final prompt is saved as a downloadable `.md` file.

For audit/understanding-only workflows, use `checklists/codebase_understanding_report_checklist.md` instead.
