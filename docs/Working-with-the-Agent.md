# Working with the Agent

## Sessions and projects

- Each **project** is a folder. Its sessions are listed under it in **Agent → Sessions**.
- A session is named automatically: after the first reply, Obelisk gives it a short title that sums up what it's about. To name it yourself, double-click it or use **Rename**. A name you set is never changed.
- To sort sessions, click **New folder** above the list. Put a session in a folder with **Move**, or drag it onto the folder. See [Sorting sessions into folders](#sorting-sessions-into-folders).
- The agent can look back at earlier sessions in the same project when it's useful.


## Sorting sessions into folders

Folders help you keep a project's sessions in order, for example by feature or by product.

1. Click **New folder** above the session list, type a name and press Enter.
2. Hover a session and click **Move**, then pick the folder. Or drag the session onto the folder.
3. Click a folder to collapse or expand it. The number beside it is how many sessions it holds; a green dot means one of them is working.

- To take a session out, use **Move → Out of its folder**, or drag it below the folders.
- Hover a folder to **Rename** or **Delete** it. Deleting a folder never deletes its sessions; they go back to the main list.
- Each project has its own folders, and Cowork has its own too.

> **Note:** Folders are kept on this computer. They aren't part of exports or backups.

## The chat bar

Below the message box:

| Item | What it does |
|---|---|
| **Auto-approve** | Runs the agent's actions without asking first. Risky actions still ask (see [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md)). |
| **Model name** | Click to see the full model name, where it runs, thinking effort and speed. |
| **Tokens** | The total tokens this session has used. Hover to see how many were read and written. Usage history is kept for 400 days. |
| **Context meter** | How full the model's context is. Click it for details. |

## Suggested messages

When a task finishes, the empty message box may show a suggested next message in grey. Press **Tab** or the right arrow key to use it, or just type your own.

## Ask a question

You can ask about the work at any time, such as "Why did you use a map there?" The agent answers and stops: it doesn't go back to the task or its to-do list. It may still read files to find the answer.

- To pick up unfinished work, say "continue" or "finish the rest".
- To have something changed, say so: "Can you make the header blue?" counts as a task.

It works the same in Cowork.

## Copying commands

When you need to run a command yourself, the agent puts it in a code block of its own. Click the copy button in the block's corner to copy it.

## While it works

- The status line shows what it's doing, with a live count of the tokens in the reply it's writing. The count starts over for each reply.
- Click **Stop** to end the turn. You can still type `/remember` while it runs.
- You can write your next message right away. See [Queue messages](#queue-messages).
- If the agent gets stuck repeating the same step, Obelisk turns it around. If it's truly blocked, it stops and explains what's wrong and what you can do.

## Queue messages

You don't have to wait for Obelisk to finish. Send a message while it's working and it waits in a list above the message box. When the current task ends, the first message in the list goes, then the next one after that.

- **Edit** puts a waiting message back in the message box. **Remove** drops it.
- If you stop the task, or it ends with an error, waiting messages stay in the list. Click **Send now** when you're ready.
- It works in Agent, in Cowork and in a worker's chats.

> **Note:** Waiting messages aren't saved. Closing Obelisk loses them.

## Thinking effort

Some models can think harder before answering. Open the model button in the chat bar and click **Check thinking**. Obelisk tests what the model supports and then offers the levels it really honours. Your choice is remembered per model.

## Context and compaction

A model can only hold so much conversation at once. As the meter fills, Obelisk automatically **compacts** older messages into a summary. To compact sooner, type `/compact`.

## Attaching files

Click the paperclip to attach files. Images go to the model as pictures (if it can see them); other files are passed by path.

## Planning

For big, risky or unclear tasks, the agent may write a plan first and wait for your approval. You can approve it or click **Ask for changes**. Small tasks are just done.

## Related
- [Reviewing and Undoing Changes](Reviewing-and-Undoing-Changes.md)
- [Slash Commands](Slash-Commands.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
