# Using a Worker's Model and Handing Off Work

Once computers are [paired](Pairing-Computers-with-Nodes.md), the master can borrow a worker's model or hand it whole tasks.

## Use a worker's model

1. On the master, open **Nodes**.
2. Under **Models this computer uses**, open the **Agent** menu and pick the worker's model.

The agent on the master now runs on the worker's model. The chat bar and the bottom-left corner show the model with the worker's name, such as `qwen4-35b-a3b · desktop-pc`. If you set a session to run somewhere else, both show that computer's model while the session is open.

To switch back, pick this computer in the same menu.

If a worker's card shows a single model with a **Use here** button, the worker has an older Obelisk or offers only the model it's set to. **Use here** and **Stop using** do the same as the menu.

## Choose among a worker's models

The master can use any model downloaded on a worker, and more than one at a time. For example, the Agent can use a coding model while Cowork uses a different one, both on the same worker.

On the master's **Nodes** page, under **Models this computer uses**:

- **Agent**: the model for coding sessions.
- **Cowork**: the model for Cowork. **Same as Agent** is the default.

Each worker's card lists its downloaded models, which one is loaded and which ones this computer uses.

**When models load.** The worker loads a model when it's called. Models stay loaded together while they fit in its graphics memory. If the next one doesn't fit, they take turns: a reply being written finishes first, then the models swap. Switching back and forth takes longer, because each model has to load again.

**Add or remove models.** Click **Manage** on the worker's card. **Models on …** lists each model with its size and context limit. **Download another** adds one without changing what the worker itself uses, and **Delete** removes one. On a Mac worker, download and delete models in oMLX instead.

> **Note:** Both computers need Obelisk v2.1.9 or later.

## Run one session on a chosen computer

The choice on the Nodes page is the default for every session. To send just one session somewhere else:

1. In that session, click the model name in the chat bar.
2. Under **Run on**, choose this computer, a worker, or a compute server or cluster (see [Servers and Clusters](Servers-and-Clusters.md)). Each one is listed with its models and how many sessions it's running. Offline workers can't be picked.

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
