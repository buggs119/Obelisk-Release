# Slash Commands

Type `/` in the message box to see every command available.

## Built-in commands

| Command | What it does |
|---|---|
| `/remember <text>` | Saves something to memory. Works even while the agent is working. |
| `/new` | Starts a new session. |
| `/compact` | Summarizes older messages to free up context. |
| `/model` | Shows or changes the model. |
| `/graphify` | Builds or queries the project's code graph. |
| `/help` | Lists the commands. |
| `/epic-<name>` | Runs a saved [epic](Creating-Epics.md) (Cowork). |

## Your own commands

Obelisk reads Markdown command files in the Claude Code format. Each file becomes a command named after the file.

| Location | Applies to |
|---|---|
| `.claude/commands/` or `.zeus/commands/` in the project | That project |
| Obelisk's data folder, `commands/` | Every project |
| Installed plugins | Wherever the plugin is enabled |

**Example:** `.claude/commands/review.md`

```markdown
Review the changes on this branch for bugs and missing tests.
Summarize what you find as a short list.
```

Type `/review` to run it.

## Related
- [Installing Skills and Plugins](Installing-Skills-and-Plugins.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
