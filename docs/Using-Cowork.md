# Using Cowork

**Cowork** is Obelisk's personal assistant for research, writing, planning and email. It runs the same way as the coding agent but without coding tools.

## Start a conversation

1. Open **Cowork** in the sidebar.
2. Click **New session** and type what you need.

You can sort Cowork sessions into folders in the sidebar the same way as Agent sessions; see [Working with the Agent](Working-with-the-Agent.md).

Each Cowork session works in a folder of its own (by default `Documents/Obelisk Cowork`), where it keeps any files it makes.

You can send your next message while Cowork is still working; it goes when the current task finishes. See [Queue messages](Working-with-the-Agent.md#queue-messages).

## What it can do

- Research and summarize, using web search when allowed.
- Draft documents and save them in the session folder.
- Read, sort and draft email (see [Connecting Email](Connecting-Email.md)). Sending always asks you first.

## Help with errors in Obelisk

Error messages in Obelisk have an **Ask Cowork** button. It opens a new Cowork chat with the error and where it appeared already typed in; add anything you want and send it. Cowork checks Obelisk's state (the model, MCP servers, accounts, Nodes), explains the error and walks you through the fix, then checks that it worked. It can't change your settings itself, and it never asks for passwords or tokens.

## Send work to the Agent

Cowork doesn't change your code itself, but it can hand the work to the Agent. When a conversation turns to changing code in one of your projects (for example, to use what you just researched), Cowork writes up the task and shows a **Send to Agent** card. You can also click **Send to Agent** under any Cowork reply; the card then holds your question and that reply.

On the card, edit the task if you want, pick the project and click **Send to Agent**. Obelisk opens Agent in that project and starts a new session with the task as its first message.

## Its own memory

Cowork has a memory separate from the coding agent's. Typing `/remember` in Cowork saves to Cowork memory. See [Managing Memory in the Brain](Managing-Memory-in-the-Brain.md).

## Its own model

You can give Cowork a different model under **Settings → Models → Assistant model**. With paired computers, Cowork can also use a model on a worker; see [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md#choose-among-a-workers-models).

## Personality

**Settings → Assistant** sets the assistant's name and personality, and whether it may use emojis. The personalities are described in [Working with the Agent](Working-with-the-Agent.md#personality); Cowork's choice and its notes about you are separate from the Agent's.

## Related
- [Creating Epics](Creating-Epics.md)
- [Using Voice](Using-Voice.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
