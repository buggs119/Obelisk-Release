# Permissions and Auto-Approve

You decide what the agent may do on its own.

## Per-tool permissions

In **Settings → Permissions**, each tool is set to one of:

| Setting | Meaning |
|---|---|
| **Allow** | Runs without asking |
| **Ask** | Asks you each time (default for changes and commands) |
| **Deny** | Never runs |

Reading is allowed by default; writing files, running commands and changes on GitHub ask. Deleting your memories also asks, and so does reading a file on an SSH device outside its home folder.

## Auto-approve

Tick **Auto-approve** in the chat bar to let the agent act without asking. Even then, these **always ask**:

- Sending an email.
- Shell commands that are risky, however they're written:
  - running as another user (`sudo`);
  - shutting down or restarting;
  - erasing or repartitioning disks;
  - deleting outside the project, or the whole project (including through `find … -delete`);
  - force-pushing, `git reset --hard` or `git clean -f`;
  - piping a download straight into a shell.
- Fetching a web address on your own computer or local network, including when a public page redirects there.

## Allow for this session

On any approval card, **Allow for this session** stops asking for that kind of action until the session ends.

## Scheduled tasks

A scheduled task can only use the connections you tick for it. See [Scheduling Tasks](Scheduling-Tasks.md).

## Related
- [Hooks and Automatic Checks](Hooks-and-Automatic-Checks.md)
- [Reviewing and Undoing Changes](Reviewing-and-Undoing-Changes.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
