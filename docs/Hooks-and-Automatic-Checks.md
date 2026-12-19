# Hooks and Automatic Checks

Hooks run your own commands around the agent's actions.

## Stop hooks

A **stop hook** runs when the agent says it's finished. If it fails, the agent keeps working until it passes. This is the easiest way to say "done means the tests pass".

1. Open **Settings → Agent** (or **Settings → Assistant**).
2. Under **Stop hooks**, add a command such as `npm test` or `cargo test`.

## Tool hooks

In **Settings → Advanced → Hooks**, add a command that runs:

| Event | When |
|---|---|
| `pre_tool` | Before a tool runs. A non-zero exit **blocks** the call, and what it prints goes back to the agent. |
| `post_tool` | After a tool runs. |
| `session_end` | When a session ends. |

## Check work before finishing

**Settings → Advanced → Check work before finishing** makes the agent run the project's checks before it says it's done:

- **Quick:** type check and lint.
- **Full:** also the tests.
- **Off.**

## Related
- [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
