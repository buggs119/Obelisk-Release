# Using a Worker's Model and Handing Off Work

Once computers are [paired](Pairing-Computers-with-Nodes.md), the master can borrow a worker's model or hand it whole tasks.

## Use a worker's model

1. On the master, open **Nodes**.
2. On the worker's card, click **Use here** next to its model.

The agent on the master now runs on the worker's model. The chat bar and the bottom-left corner show the model with the worker's name, such as `qwen4-35b-a3b · desktop-pc`. If you set a session to run somewhere else, both show that computer's model while the session is open.

To switch back, click **Stop using** on the worker's card.

## Run one session on a chosen computer

**Use here** changes the default for every session. To send just one session somewhere else:

1. In that session, click the model name in the chat bar.
2. Under **Run on**, choose this computer, a worker, or a compute server or cluster (see [Servers and Clusters](Servers-and-Clusters.md)). Each one is listed with its model and how many sessions it's running. Offline workers can't be picked.

Only that session's model work moves. Its files, commands and approvals stay on the master, and other sessions keep running where they were. A session that's working can't be moved; stop it or wait for it to finish first. To start a new session on a worker, choose before you send the first message. **Default** puts the session back on the computer chosen on the Nodes page.

## Hand off a task

With workers paired, the coding agent can **delegate** a task:

1. Ask it to hand a task to a worker, or let it decide to split the work.
2. It asks for approval, then sends the project's code to the worker, including uncommitted changes, without touching your working copy.
3. The worker runs the task in its own session on a separate branch.
4. When it's done, the branch comes back as `obelisk/<worker>-<id>` for the agent (and you) to review and merge.

Delegated tasks are listed under **Handed to workers** on the Nodes page.

## Related
- [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
