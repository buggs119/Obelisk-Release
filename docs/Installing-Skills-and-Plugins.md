# Installing Skills and Plugins

Skills and plugins extend what Obelisk can do. Obelisk understands the Claude Code formats.

## Install

1. Open **Connections → Skills & plugins**.
2. Paste a GitHub link (`https://github.com/owner/repo`) or an npm package name.
3. Obelisk inspects it and lists what's inside. If it's a marketplace or a collection, filter and pick the items you want.
4. Install.

## Ask the Agent to install one

In an Agent session, paste the link and ask the Agent to install it, for example "Install https://github.com/owner/repo". Obelisk asks you to approve the install, even with auto-approve on. The Agent then reads what the plugin needs. For each program that's missing, such as a decompiler like Ghidra, it asks whether to install it, and installs only what you agree to, on your computer. Then it sets up the plugin to use them and checks that it works.

## What each part does

| Part | In Obelisk |
|---|---|
| **Skills** (`SKILL.md`) | The agent sees each skill's name and description, and loads the full skill when it needs it. |
| **Commands** | Added to the `/` menu. |
| **Agents** | Offered as specialized helpers the agent can hand work to. |
| **Hooks** | Run around tool use, for example to block an action. |
| **MCP servers** | Add tools from local MCP servers. |

> **Safety:** Plugins with hooks or MCP servers install **turned off**. Review them, then turn them on. An update that adds hooks or MCP servers turns the plugin off again for review. From a master, you can install, update and turn off a worker's plugins, but a plugin that runs programs can only be turned on at the worker itself.

## Built-in skills

Obelisk comes with the **humanizer** skill ([blader/humanizer](https://github.com/blader/humanizer), by Siqi Chen, MIT). Before the agent or assistant writes anything other people will read outside Obelisk (documentation, wiki pages, reports, chart labels, emails, posts, commit messages, pull request text), it loads this skill and edits out the habits that make text read as machine-written. Its replies to you in the chat aren't changed.

To stop it doing this on its own, turn off **Settings → Agent** (or **Assistant**) **→ Writing for other people**. You can still ask for the humanizer by name. A skill you install with the same name replaces the built-in one.

## Project skills

Skills in a project's `.claude/skills/` folder are picked up automatically for that project.

## Related
- [Adding MCP Servers](Adding-MCP-Servers.md)
- [Slash Commands](Slash-Commands.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
