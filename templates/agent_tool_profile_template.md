# Agent Tool Profile Template

Use this profile when assembling the final downloadable prompt.

```markdown
## Agent Tool Profile

Agent Tool Name: {{AGENT_TOOL_NAME_OR_THE_CODING_AGENT}}
Execution Environment:
- [ ] Chat LLM only, no file-writing tools
- [ ] Coding agent with repository/file access
- [ ] Coding agent with shell/terminal access
- [ ] Coding agent with package installation support
- [ ] Coding agent with internet access
- [ ] Unknown / must be discovered by the agent

Expected Final Output:
- [x] Downloadable Markdown prompt file
- [ ] Clean repository zip
- [ ] Patch/diff only
- [ ] Audit report only
- [ ] Other: {{OTHER_OUTPUT}}

Tool-Specific Constraints:
{{TOOL_SPECIFIC_CONSTRAINTS_OR_NONE}}
```
