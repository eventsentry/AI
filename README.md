# AI
Official AI resources for EventSentry: skills, instructions and tools that help AI agents and assistants work with EventSentry.

## Skills

| Skill | What it does |
|---|---|
| [eventsentry-webreports](skills/eventsentry-webreports/SKILL.md) | Query EventSentry Web Reports over its JSON API: event logs, logons, syslog, process tracking, services, AD users and changes, inventory and more |

## Using a skill

Each skill is a Markdown file with instructions for an AI agent. Its first section, "For people", explains the setup.

- **Claude Code:** copy the skill's folder to `%USERPROFILE%\.claude\skills\` (Windows) or `~/.claude/skills/` (macOS/Linux).
- **Other agents (ChatGPT, Copilot, ...):** add the file to the agent's instructions, or give it the file's raw link
  and ask it to follow it.

Each skill has a `doc_version` and a `latest_url` in its header, so an agent can check whether its copy is current.
