# Agent Tool Selection and Naming

This kit is tool-neutral. It should work with ChatGPT, Claude, local/open-source LLMs, and coding-agent tools that can read Markdown and operate on files.

## Required placeholder

Use this placeholder in generated prompts unless the user names a specific tool:

```text
{{AGENT_TOOL_NAME}}
```

## Ask the user once

During intake, ask:

```text
Which coding agent or LLM tool will run the final prompt? Examples: ChatGPT, Claude, an IDE coding assistant, a CLI coding agent, a local model, an open-source coding tool, or another agent/tool. If you are not sure, say "unknown" and I will keep the final prompt tool-neutral.
```

## Tool-neutral default

If the user does not know the tool name, use:

```text
the coding agent
```

Do not assume tool-specific capabilities such as shell access, file downloads, repository mounting, internet access, image/PDF parsing, or package installation unless the user or runtime confirms them.

## Final prompt rule

The final downloadable Markdown prompt must be self-contained and must include one of these:

```markdown
Agent Tool: {{AGENT_TOOL_NAME}}
```

or:

```markdown
Agent Tool: the coding agent
```

## Avoid vendor lock-in

Do not hard-code a specific agent brand in reusable templates. Brand names may appear only as examples in explanatory text, not as required execution instructions.


## Audit/understanding-only exception

Agent tool selection is only required when producing an implementation prompt. If the user only wants a codebase assessment/report and no repository modification, do not force the user to choose a coding agent/tool.
