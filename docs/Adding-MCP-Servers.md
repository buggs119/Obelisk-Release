# Adding MCP Servers

MCP (Model Context Protocol) servers give the agent extra tools, such as access to a database or another app.

## Add a server

1. Open **Settings → Advanced → MCP servers**.
2. Add a server with the **command** that starts it and any arguments, for example `npx -y @modelcontextprotocol/server-filesystem /path/to/folder`.
3. Save. Its tools appear for the agent in new turns.

> **Note:** Obelisk runs local MCP servers only, meaning programs started on your own computer. It never connects to a remote (URL-only) server, from Settings or from a plugin.

## See which servers are running

Open **Connections → MCP servers**. Every MCP server on this computer is listed, from Settings and from plugins:

| Status | Meaning |
|---|---|
| **Running** | Started and working. Shows its process number, how long it's been up, and its tools (click the tool count to list them). |
| **Starting** | Obelisk is starting it. |
| **Stopped** | The program exited after it started. |
| **Didn't start** | It couldn't start; the reason is shown (often a command that isn't installed). |
| **Off** | Turned off in Settings, or its plugin is turned off. |
| **Not run: remote** | A remote server, which Obelisk doesn't connect to. |

Each server also shows the command it runs. Passwords and tokens aren't shown: variables like `${GITHUB_TOKEN}` stay as written, and environment variables are listed by name only.

Click **Restart all** to stop and start every server again, for example after installing a missing command. The list refreshes every few seconds.

The tab covers this computer only. A worker's MCP servers run on the worker.

## Permissions

MCP tools **ask before running** by default. In **Settings → Permissions** you can allow or deny all MCP tools at once, or set rules per tool.

## Related
- [Installing Skills and Plugins](Installing-Skills-and-Plugins.md) (plugins can include MCP servers)
- [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
