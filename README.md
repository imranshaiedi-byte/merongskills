# merongskills

Personal collection of OpenCode skills and slash commands.

## Included

- **Swarm** — maximum subagent orchestration and parallelization via `/swarm`.
- **Ask Neon** — say “go ask Neon” or use `/ask-neon` to get a second opinion from Gemini 4 Neon (High) on the current task. Requires a signed-in Antigravity CLI (`agy`) with access to that model.

## Install

Merge `.opencode/skills/` and `.opencode/commands/` into either:

- `~/.config/opencode/` for global use.
- A project's `.opencode/` directory for project-only use.

OpenCode reloads skills and commands automatically.

## Usage

```text
/swarm refactor the auth module, add tests, and update the documentation
/ask-neon
/ask-neon What observation would distinguish these two explanations?
```
