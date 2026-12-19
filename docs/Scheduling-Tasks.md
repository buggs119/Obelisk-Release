# Scheduling Tasks

Scheduled tasks run on their own, for example a nightly dependency check or a morning inbox summary.

## Create a schedule

1. Open **Agent → Schedule** (for coding work) or **Cowork → Schedule** (for assistant work).
2. Give it a **Name**.
3. For an Agent schedule, pick the **Project** it works in.
4. Describe what it should do, or (in Cowork) pick a saved [epic](Creating-Epics.md).
5. Choose when it runs under **Repeat** and **On these days**.
6. Under **Connections it may use**, tick only what it needs: web, GitHub or a mail account.
7. Save.

> **Note:** A scheduled task can only use the connections you tick. Obelisk refuses any other, even if the model tries.

## Run it now

Click **Run it once now** to test a schedule without changing when it next runs.

## Good to know

- Obelisk must be running for a schedule to fire. If it wasn't running at that time, the schedule shows it was missed.
- Each run is a normal session you can open and read afterwards.

## Related
- [Creating Epics](Creating-Epics.md)
- [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
