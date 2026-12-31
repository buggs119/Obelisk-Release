# Release Notes

What changed in each version, newest first. Obelisk updates itself; see [Updating Obelisk](Updating-Obelisk.md).

---

## v2.1.15

### New

- **The Agent installs plugins for you.** Give it a link to a plugin and ask it to install it. Obelisk asks you to approve the install. The Agent then asks before installing each program the plugin needs (a decompiler such as Ghidra, say), installs only what you agree to, on your computer, and sets up the plugin to use them. Available in every edition. See [Installing Skills and Plugins](Installing-Skills-and-Plugins.md).

### Fixed

- **Chats on a worker's model no longer compact all the time.** The master sized the conversation by its own model, often much smaller than the worker's, so a new chat started more than half full and compacted at almost every step. It now uses the worker's model's size. Update Obelisk on your workers too.

---

## v2.1.14

### New

- **Load and Unload buttons for models.** In **Settings → Models**, **Unload** frees the memory your model uses, and **Load** loads it again (your next message also loads it). On the master, a worker's **Manage** page has the same buttons. Unload stops every model on that computer, including any model server Obelisk lost track of. Available in every edition.

### Fixed

- **RTX 50-series graphics cards run models much faster.** On Windows, Obelisk used a llama.cpp build made before these cards, so they ran far below their speed. Obelisk now downloads the newer CUDA 13 build for them, the next time you switch models or pick the runtime in **Settings → Models**.
- **The speed shown is the model's real writing speed.** It counted the time spent reading your message and the files it was given, so it could show a few tokens a second for a model writing many times faster.
- **A worker shows its model as running when any of its models is loaded,** not only its Agent model, so a model the master asked for no longer uses memory while the worker says nothing is loaded.
- **The server log keeps the lines about the graphics card,** which show how much of the model is on it, even when the log gets long.

Update Obelisk on your workers too.

---

## v2.1.13

### New

- **Agent chats without a project.** For a one-off question, click **No project** above your projects on the Agent page, then **New chat**. Each chat works in a folder of its own, so you don't have to create a project first. Available in every edition.

### Fixed

- **Big models that don't fit on your graphics card run faster.** A dense model larger than the card's memory, such as Qwen3.8 27B on a 16 GB card, could run at a few tokens a second, and on some computers it failed to load. Obelisk now puts only the layers that fit on the card and runs the rest on the processor. It's still slower than a model that fits entirely. This may also fix chats that failed when switching to such a model. Update Obelisk on your workers too.

---

## v2.1.12

### Fixed

- **A second model no longer slows everything down.** A computer with one model loaded that was given another could run at a tenth of its speed, because both stayed in memory and the newer one ended up partly in slow system memory. Now each computer keeps only one model in memory: before another one loads, the one in use finishes its reply and is unloaded. If the Agent and Cowork use different models, switching between them takes a moment while the other loads. On a Mac, Obelisk unloads the models it used before in oMLX, but never pinned ones or ones you use with other apps. Update Obelisk on your workers too.

---

## v2.1.11

### New

- **A handoff file for every project.** The Agent keeps a `HANDOFF.md` in each project's main folder: where things stand, how to run it, what was decided and why, and what's next. It reads the file in every session and updates it after work that changed files, and again before a long conversation is compacted, so much less gets lost. It's on by default and saves without asking. See [Working with the Agent](Working-with-the-Agent.md#the-project-handoff).
- **Nine personalities**. Choose how the Agent and Cowork talk with you: Professional, Technical, Teacher, Coach, Partner, Explorer, Reviewer, Companion or Sidekick. Teacher, for example, explains each step so you can follow and learn.
- **Personalities that get to know you**. Each one keeps short notes on how you like to work, and adapts. You can read and remove every note, or turn this off. See [Working with the Agent](Working-with-the-Agent.md#personality).
- **Allow emojis.** A new setting for the Agent and Cowork, off by default, so replies no longer contain emojis. To have them back, turn it on in **Settings → Agent** or **Settings → Assistant**.

### Fixed

- **Friendlier suggestions.** Suggested messages could end with something impatient, like "and stop asking me questions". They're now one polite request.

---

## v2.1.10

### Changed

- **A new look.** The sidebar and the tabs at the top form a darker frame around one lighter page. Greys are neutral, with a single violet for the main button and anything live, and there's a new typeface. In a chat, the agent's steps are a simple timeline instead of grey bars; click a step to see its output. Menus, tabs and pages move gently, unless your system is set to reduce motion. Nothing moved, and every feature works as before.

### Fixed

- **A question gets an answer.** Asking something after a task could send the agent back to work on it. Now it answers and stops. To pick up unfinished work, say "continue". See [Working with the Agent](Working-with-the-Agent.md#ask-a-question).
- **Ignored suggestions.** The last letters of a suggested message could stay on screen after what you typed. A suggestion for an earlier reply no longer appears after you've sent your next message.
- **To-do checkmarks** are centered in their circles.

---

## v2.1.9

### New

- **Queue messages.** Write and send your next message while Obelisk is still working. It waits above the message box, where you can edit or remove it, and goes when the current task finishes. See [Working with the Agent](Working-with-the-Agent.md#queue-messages).
- **Several models on one worker**. The **Nodes** page now shows every model downloaded on a worker. Choose one for the Agent and another for Cowork, or pick one for a single chat, all from the same worker. Under **Manage**, you can download more without changing what the worker itself uses. A model loads only when it's called; models that don't fit in memory together take turns. Update Obelisk on both computers to use it. See [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md#choose-among-a-workers-models).

### Changed

- **A bigger message box.** It starts two lines tall and grows as you type, so long messages stay readable. The text is slightly larger too.

---

## v2.1.8

### New

- **Send to Agent from Cowork.** When a Cowork conversation turns to changing code in one of your projects, Cowork writes up the task for the Agent and shows it as a **Send to Agent** card. Every Cowork reply also has a **Send to Agent** button. Edit the task if you like, pick the project and send it: Agent opens in that project and starts a new session working on it. See [Using Cowork](Using-Cowork.md#send-work-to-the-agent).
- **Send to Agent from Devices.** A serial board, a USB device or an SSH device has a **Send to Agent** button. It fills in what the Agent needs to know about the device; you add what you want to do (read its files, reverse engineer it, mod it), pick the project and send it. See [Using Serial Boards](Using-Serial-Boards.md#send-it-to-the-agent).
- **Copy commands in one click.** Code blocks in Agent and Cowork replies have a copy button in their corner. When you need to run a command yourself, the assistant puts it in a block of its own.

### Fixed

- A new session's first message could disappear from the screen while it loaded.

---

## v2.1.7

### Changed

- **A compact Activity page.** It's a short summary now: four small figures in a row (today, the last 7 days, all time and your streak), a year of days in small squares that stay the same size in any window, and thin bars by model and project. It no longer stretches across a wide window.

---

## v2.1.6

### Changed

- **A simpler look.** The interface goes back to its earlier, plainer style and trims it further: fewer lines and boxes, thinner text, labels beside the sidebar icons, and everything slightly smaller. Light and dark both have a faint purple tint.
- **A status bar for the model.** At the bottom left, a thin line under the model's name replaces the obelisk: green when running, yellow while loading, red if the server stopped, dashed when no model is loaded. See [Setting Up a Model](Setting-Up-a-Model.md#where-it-shows).

Nothing moved, and every feature works as before.

---

## v2.1.5

### Fixes

- **The model status at the bottom left follows the chat you have open.** It shows the model that session uses, the computer it runs on and whether it's running. Before, it kept naming a worker's model even after you'd set the session to run on this computer.
- In Cowork, the status shows Cowork's own model if you've given it one.
- On Mac, the status notices within about 15 seconds when oMLX starts, stops or loses the model.

---

## v2.1.4

### Changed

- **Switch oMLX models from the chat (Mac).** Click the model's name under the message box and pick any model oMLX has. It's no longer a trip to Settings. See [Setting Up a Model](Setting-Up-a-Model.md#change-the-model-later).
- **A lighter look.** Text, headings and buttons use thinner lettering, and the sidebar icons have finer lines.

### Fixes

- **Mac: "Model not found" after changing models in oMLX.** Obelisk kept asking for the model you'd picked earlier even when oMLX no longer had it, so every message failed. Now it checks before each task. If oMLX has only one chat model, Obelisk switches to it and says so in the chat. If there are several, it asks you to pick one.
- On Mac, the status no longer says **Running** when the chosen model isn't in oMLX.

---

## v2.1.3

### Changed

- **Everything is a size smaller.** The new look in v2.1.2 made text, buttons and spacing bigger than they needed to be. They're now about 14% smaller, and the sidebar is narrower, so more fits on the screen.
- **A smaller obelisk.** It's a little over half the size, and only its tip lights up. It still shows your model's state: gold when running, a band of light climbing it while loading, red if the server stopped.

### Fixes

- The filter box on the **Graphs** page no longer shrinks to almost nothing in a small window.

---

## v2.1.2

### Changed

- **A new look.** Every page is redesigned, in dark and light: quieter surfaces, a new typeface and a slimmer sidebar. Everything works as before; the pages and settings haven't moved.
- **The obelisk shows your model's state.** At the bottom left, its tip glows gold while a model is running, light climbs it while one loads, and the tip turns red if the model server stopped by itself. The state is also written under it.
- **Activity is easier to read.** Today's tokens are compared with a usual day, and the past year's heatmap fills the page.

### Fixes

- **Check connections and Retry connection tell you how it went.** Both now show that they're working, then a result on each worker's card with the time: connected and how fast it answered, or why it couldn't connect. Before, a worker that was still offline looked as if nothing had happened. See [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md#check-or-retry-a-connection).

---

## v2.1.1

### New

- **Check your Nodes connections.** On a master's **Nodes** page, **Check connections** tests every worker at once and shows how long each took to answer, or why it couldn't be reached.
- **Retry one worker.** An offline worker's card has a **Retry connection** button that tries it right away, at its new address if your router gave it one. For an online worker, it's in the "⋯" menu. See [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md#check-or-retry-a-connection).

### Changed

- **The rainbow Activity heatmap is gone**, and so is **Settings → Profile → Appearance**, where it was the only option. The heatmap uses the theme's color.

### Fixes

- **NVIDIA graphics cards always get CUDA on Windows.** On a PC that also had integrated graphics, Setup could pick Vulkan or CPU instead. If yours did, open **Settings → Models → Runtime**, pick **Automatic** and click **Switch**.

---

## v2.1.0

### New

- **Servers and compute servers**. The **Nodes** page can hold computers that don't run Obelisk, reached over SSH, like a Linux box. The agent can use a server for commands and files. A compute server runs a model (vLLM, llama.cpp or Ollama) for your computer, and its replies come back through the SSH connection, so no port is opened on your network. Click **Use here**, or pick it under **Run on**. See [Servers and Clusters](Servers-and-Clusters.md).
- **Clusters**. Several Linux computers with NVIDIA GPUs can run one model too big for any of them: Obelisk joins them with Ray and spreads the model across their GPUs with vLLM. See [Servers and Clusters](Servers-and-Clusters.md#make-a-cluster).
- **Several GitHub accounts.** Add more than one on the GitHub card in **Connections**. One is primary; a repository that belongs to another account uses that account automatically. See [Connecting GitHub](Connecting-GitHub.md#more-than-one-account).
- **Ask Cowork about an error.** Error messages have an **Ask Cowork** button that opens a Cowork chat about the error. Cowork looks at what's wrong in Obelisk and works through the fix with you. See [Using Cowork](Using-Cowork.md#help-with-errors-in-obelisk).

### Changed

- **The top of the window is one toolbar row.** The page's tabs sit in it, the Mac window buttons sit further from the corner, and on Windows the window buttons sit at its right end.
- **Tidier worker cards on the Nodes page.** **Open chats** and **Manage** are along the bottom, with **Remote desktop** and **Remove worker** in a "⋯" menu. **Use here** sits next to the worker's model.

---

## v2.0.18

### New

- **Open a worker's screen from the master.** On the master's **Nodes** page, each Windows or Mac worker has a **Remote desktop** button. It opens your computer's own remote desktop app (Remote Desktop Connection or Windows App for a Windows worker, Screen Sharing for a Mac) through the encrypted connection between the two copies of Obelisk, so no port is opened on your network. The worker has to allow it first: on the worker, open **Nodes** and turn on **Allow remote desktop from the master**. It's off until you do, and only someone at the worker can turn it on. The agent can't use it. See [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md#remote-desktop).
- **The window's top edge is part of the app.** There's no separate title bar any more: the sidebar and the page run up to the top of the window. On a Mac the window buttons sit over the top of the sidebar. On Windows, Obelisk draws its own minimise, maximise and close buttons at the top right. Drag the top edge to move the window, and double-click it to maximise.
- **Shorter Activity lists.** **By model** and **By project** show your top five, then how many more there are.

### Safer

- **Tokens and passwords in web addresses are hidden from the agent.** A repository address with a token or password in it (`https://name:token@…`), which `git remote -v` or a git error can print, now shows as `https://[REDACTED]@…`, and so does any GitHub token, not just the one you connected.

### Fixes

- **Saving settings no longer loses a mail account, SSH device or model.** If you connected an account, added a device or installed a model while a settings page was open, saving that page could remove it. Now it stays.

---

## v2.0.17

### New

- **Pick which computer runs a session.** On a master, click the model name in the chat bar and choose under **Run on**: this computer or any paired worker. Each one shows its model and how many sessions it's running. A small task can go to a light worker while the bigger machines keep working, and other sessions don't change. Files, commands and approvals stay on the master. Choose before your first message to start a new session there. See [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md).
- **Writing that leaves Obelisk reads like a person wrote it.** When the agent or assistant writes documentation, wiki pages, reports, chart labels, emails, posts, commit messages or pull request text, it first loads the built-in humanizer skill (by Siqi Chen, MIT) and edits out the habits that give machine-written text away. Its replies to you in the chat are unchanged. Turn it off in **Settings → Agent** or **Assistant → Writing for other people**. See [Installing Skills and Plugins](Installing-Skills-and-Plugins.md).
- **Edition name.** The sidebar shows the edition under the OBELISK title. Current builds say **Preproduction**.

### Fixes

- **The agent can show a page it just wrote.** Opening a saved page in the Browser tab failed with "The Browser tab shows sites on this computer (localhost)". The agent can now open an HTML file or folder by its path, and Obelisk serves it on a local address. See [Previewing Your App in the Browser Tab](Previewing-Your-App-in-the-Browser-Tab.md).

---

## v2.0.16

### New

- **See your MCP servers.** **Connections → MCP servers** lists every MCP server on this computer, from Settings and from plugins, and shows whether it's running, how long it's been up, its process number, the command it runs and its tools. If one stopped or didn't start, it says why. **Restart all** starts them again. See [Adding MCP Servers](Adding-MCP-Servers.md).
- **MCP servers are local only, everywhere.** Obelisk only runs MCP servers that are programs on your own computer, and now can't connect to a remote one at all. A remote server in a plugin shows as "Not run: remote".

### Removed

- **The Tools page** (PDF Editor, Notes, Task Board, QR & Barcode) is gone, and so are the agent's matching abilities: filling PDFs, keeping notes, tracking its work on the Task Board, and making QR codes. Notes and tasks you saved are kept, untouched.

### Safer by default

- **Plugins that run programs** (hooks or MCP servers) can only be turned on at the computer they're on, not from a master. An update that adds hooks or MCP servers to a plugin turns it off until you review it, and a plugin you turned off stays off when it's reinstalled.
- **Importing a backup keeps this computer's safety settings.** Permissions, auto-approve, hooks, MCP servers and the SearXNG address stay as they are. See [Backing Up and Moving Your Data](Backing-Up-and-Moving-Your-Data.md).
- **Reading files on an SSH device outside its home folder asks.** Files in the device user's home folder can still be read without asking. See [Adding an SSH Device](Adding-an-SSH-Device.md).

### Fixes

- **Fewer "Model error … Retrying" messages when using a worker's model.** After a pause (a long command, or waiting for your approval), the next request went out on a connection the worker had already closed. Obelisk now opens a fresh one.

---

## v2.0.15

A security release, from an outside security test. Update when you can.

### Safer by default

- **Your GitHub token only goes to GitHub.** A crafted web page or email could have tricked the agent into sending the token to a look-alike address. Every GitHub call now checks the real address first. See [Connecting GitHub](Connecting-GitHub.md).
- **The app window is locked down.** It can only run Obelisk's own code and only talk to Obelisk, as a second line of defense if anything ever got injected into a page.
- **Deleting memories asks.** Like deleting notes and Task Board tasks, it now asks first. See [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md).
- **More risky commands always ask.** Deleting outside the project with `find` (`-delete`, `-exec rm`, or piped to `xargs rm`) is caught like `rm`.
- **The Browser tab's page check stays on this computer.** If a local site redirects elsewhere, the check stops and says so.

### Fixes

- **Undo never deletes a file that existed.** If a file couldn't be read before a step, restoring now leaves it alone. Files over 20 MB aren't copied into checkpoints. See [Reviewing and Undoing Changes](Reviewing-and-Undoing-Changes.md).
- **Big SSH copies work.** Copying files to or from a device no longer loads the whole file into memory.
- **Settings → Permissions:** "Read and list notes", "Save notes" and "Delete notes" now take effect (some of these rows did nothing before), and the duplicate activity row is gone.
- **Pull requests on oddly named branches** (with `#`, `&` or spaces) are found.

---

## v2.0.14

### New

- **Sessions name themselves.** After the first reply, a session gets a short title that sums up what it's about (like "Fix cart discount total"), instead of the first words of your message. A name you set yourself is never changed, and you can still rename any session.
- **Folders for sessions.** Click **New folder** above the session list, then use **Move** or drag sessions in. Folders collapse, show how many sessions they hold, and never delete their sessions. Each project, and Cowork, has its own. See [Working with the Agent](Working-with-the-Agent.md).

### What you might notice

- A new session's title changes once, shortly after the first reply.
- Folders are kept on this computer, not in exports or backups.

---

## v2.0.13

A security release. Update when you can.

### Safer by default

- **Scheduled tasks keep to their connections.** A schedule can only use the connections you ticked for it (web, GitHub, mail). Before, an unticked connection was hidden from the model but could still be used. See [Scheduling Tasks](Scheduling-Tasks.md).
- **Web fetches ask before reaching your own network.** Fetching an address on your computer or local network (like `localhost`, `192.168.x.x` or cloud metadata addresses) now always asks first, even with Auto-approve on. Redirects are checked too, and fetches stop reading after 5 MB.
- **Confirm a new SSH device's host key.** Adding a device shows its key fingerprint for you to compare before any password is sent. See [Adding an SSH Device](Adding-an-SSH-Device.md).
- **Risky shell commands are recognized however they're written.** Commands like `sudo`, shutdown, disk erasing, deleting outside the project, force-pushing and piping a download into a shell always ask, even when wrapped in `bash -c "…"` or chained with `&&`. Everyday commands like `rm -rf node_modules` don't. See [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md).
- **The GitHub token stays out of shell commands.** Only Obelisk's own git commands get it, so a command the agent runs can't read it. See [Connecting GitHub](Connecting-GitHub.md).
- **Notes are cleaned more strictly.** Pasted content can't carry hidden HTML into a note.

### Smaller changes

- **Live token count per reply.** The count beside the working line now covers only the reply being written and starts over for the next one. The chat bar keeps the session total.
- **The database stays a sensible size.** Checkpoints are kept for a session's latest 50 file-changing steps, and token usage history for 400 days. Older entries are removed at startup.
- **Proton Mail Bridge** works on any loopback address (such as `127.0.0.2`), not only `127.0.0.1`.

### What you might notice

- The agent pushes and pulls with its own git tool and talks to GitHub through its GitHub tool. Running `gh` or `git push` as a shell command no longer uses your connected token.
- Adding an SSH device has one extra step: confirming its host key.
- Token totals for sessions older than about a year may be lower than before.

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
