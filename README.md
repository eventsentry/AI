# AI
Official AI resources for EventSentry: skills, instructions and tools that help AI agents and assistants work with EventSentry.


## Skills descriptions
[eventsentry-webreports](skills/eventsentry-webreports/SKILL.md): Teaches an AI agent (Claude, ChatGPT, Copilot and others) how to query EventSentry Web Reports through its JSON API: event logs, logons, syslog, process tracking, services, AD users and changes, inventory and more. It covers creating the API token, building query URLs, the `search.query` filter syntax, time ranges, paging and how to query without loading the server. Read the "For people" section at the top of the file first: it explains the setup and has example prompts. Raw link to give to an agent: [SKILL.md](https://raw.githubusercontent.com/eventsentry/AI/main/skills/eventsentry-webreports/SKILL.md)


## How to use a skill
- **Claude Code:** copy the skill's folder to `%USERPROFILE%\.claude\skills\` (Windows) or `~/.claude/skills/` (macOS/Linux).
- **Other agents:** add the file to the agent's instructions, or give it the raw link and ask it to follow it.

Each skill has a `doc_version` and a `latest_url` in its header, so an agent can check whether its copy is current.
