# Reviewing and Undoing Changes

## Approving a change

When the agent wants to edit a file, the approval card shows the **exact diff** it will make. Choose:

- **Allow** to run it once.
- **Allow for this session** to stop asking for this kind of action until the session ends.
- **Deny** (optionally with a note), and the agent takes another approach.

## Reviewing a plan

When the agent presents a plan, read it and either **Approve** it or choose **Ask for changes** with a note. Until you approve, the agent only looks around and changes nothing.

## Checking its own work

When a coding turn changed files, the agent runs your project's checks (type check, lint and optionally tests) before it says it's done, and fixes failures. Set this in **Settings → Advanced → Check work before finishing**: *quick*, *full* or *off*.

## Undoing changes with checkpoints

Before each step that changes files, Obelisk saves a copy of the files it's about to touch.

1. In the session, open the checkpoints list.
2. Pick the step you want to go back to.
3. Restore. Every file changed from that step on returns to how it was.

> **Note:** Obelisk keeps checkpoints for a session's latest **50** file-changing steps. Older steps can't be restored, so commit work you want to keep.

> **Note:** Files over 20 MB (and files Obelisk couldn't read) aren't copied into checkpoints. Restoring leaves them as they are, and the result lists them.

## Seeing who changed what

**Agent → Files** shows recent file changes in the project and who made them: the agent, you, or something outside Obelisk.

## Related
- [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md)
- [Hooks and Automatic Checks](Hooks-and-Automatic-Checks.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
