<p align="center">
  <img src="assets/logo.png" width="128" alt="Obelisk">
</p>

<h1 align="center">Obelisk</h1>

<p align="center">
  <em>A coding agent and personal assistant that runs on your own computer.</em>
</p>

<p align="center">
  <a href="https://github.com/buggs119/Obelisk-Release/releases"><img src="https://img.shields.io/github/v/release/buggs119/Obelisk-Release?include_prereleases&style=flat-square&color=111111&label=beta" alt="Latest beta"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-111111?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-111111?style=flat-square" alt="macOS on Apple Silicon">
  <img src="https://img.shields.io/badge/models-local-111111?style=flat-square" alt="Runs local models">
</p>

<p align="center">
  <a href="https://github.com/buggs119/Obelisk-Release/releases"><strong>Download</strong></a> &middot;
  <a href="#install">Install</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="docs/README.md">Guides</a> &middot;
  <a href="#privacy-and-safety">Privacy</a> &middot;
  <a href="#beta-testing">Beta testing</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/agent-dark.png">
    <img src="assets/agent-light.png" width="880" alt="Obelisk fixing a bug: it reads the file, edits it, runs the tests and reports the result, with its task list alongside.">
  </picture>
</p>

---

Obelisk is a desktop app with two sides. **Agent** works on your code: it reads and edits files, runs commands and tests, and keeps going until the task is done. **Cowork** helps with everything else: research, writing, planning and email.

Both run on a model on your own hardware. There's no AI subscription and no usage bill, and your code and conversations aren't sent to an AI service.

## Install

Download the latest version from **[Releases](https://github.com/buggs119/Obelisk-Release/releases)**.

| Computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `Obelisk_<version>_x64-setup.exe` |
| Mac with Apple Silicon (M1 or newer), macOS 13 or later | `Obelisk_<version>_aarch64.dmg` |

### Windows

1. Run the installer. If SmartScreen appears, choose **More info → Run anyway**.
2. Open Obelisk. Setup checks your graphics card, memory and disk, then recommends models that fit.
3. Pick a model. Obelisk downloads it with the matching [llama.cpp](https://github.com/ggml-org/llama.cpp) build and starts it: CUDA for NVIDIA cards, Vulkan for AMD and Intel, or CPU.

### Mac

1. Install and start [oMLX](https://github.com/jundot/omlx), which runs the models.
2. Open the `.dmg` and drag Obelisk to **Applications**.
3. Open Obelisk. It isn't notarized by Apple yet, so macOS may block it the first time. If so, go to **System Settings → Privacy & Security** and click **Open Anyway**.
4. In Setup, connect to oMLX and pick a model. To switch later, click the model's name under the message box.

Already running a model server? Obelisk also works with llama-server, LM Studio, Ollama and others that offer an OpenAI-style API.

Obelisk checks for updates when it starts and installs them when you agree. Updates are signed.

Next: [set up a model](docs/Setting-Up-a-Model.md), then [give the agent its first task](docs/Your-First-Task.md). All the how-to guides are in **[docs](docs/README.md)**.

## Features

### Agent: work on your code

- **Finishes the job.** It works through a task list, runs your project's checks and fixes what fails before it says it's done.
- **Shows its changes.** You see the exact diff before a file is edited, and can approve it, deny it or ask for something else.
- **Undoes mistakes.** Files are backed up before each step that changes them, so you can go back.
- **Takes your next message early.** Write it while Obelisk is still working, in Agent or Cowork, and it goes when the current task finishes.
- **Answers questions.** Ask about the work at any time. It answers without restarting the task.
- **One-off chats.** Ask a quick question under **No project**, without creating a project first.
- **Keeps a handoff file.** Each project gets a `HANDOFF.md` with its current state, decisions and next steps, so new sessions pick up where you left off. You can turn this off.
- **Plans first when it matters.** For big or unclear tasks, it writes a plan and waits for your approval.
- **Previews your app.** The Browser tab opens your dev server, and the agent can read the page and its console errors.
- **Uses git and GitHub.** Clone repositories, push branches, open pull requests, read CI results, and use several accounts at once.

### Code graphs: see how a project fits together

Map a project's files, classes and functions, and what calls what. Graphs are built on your computer without a model, for 11 languages, and the agent can use them to work out what a change might affect.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/graphs-dark.png">
    <img src="assets/graphs-light.png" width="880" alt="A code graph: communities of related code, the most connected parts and surprising links between areas.">
  </picture>
</p>

### Cowork: everything that isn't code

- **Research, write and plan**, with each conversation's files in a folder of its own.
- **Email.** Read, search, sort and draft in Gmail and Proton Mail. Sending always asks you first.
- **Voice.** Talk instead of typing. Speech is turned into text on your computer.
- **Epics.** Save a task with several steps and run it again whenever you need it.
- **Help with Obelisk itself.** Click **Ask Cowork** on an error and it explains the problem and walks you through the fix.
- **Send to Agent.** When research turns into code, Cowork writes up the task and hands it to a new Agent session in the project you pick.

### Nodes: use all your computers

Pair the computers on your network and run them from one. Open a worker's chats, answer its approvals, use its model from here, or hand it a task and get the work back as a git branch. Connections are encrypted.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nodes-dark.png">
    <img src="assets/nodes-light.png" width="880" alt="The Nodes page: paired computers with their hardware, models and current work, with one model chosen for the Agent and another for Cowork.">
  </picture>
</p>

- **Several models per computer.** Use one model for coding and another for Cowork from the same worker. Each loads when it's called, and they take turns so only one is in memory and it runs at full speed. **Unload** frees a computer's memory when you're done, and **Load** brings the model back.
- **Connection checks.** Test every paired computer at once, or retry one that dropped off.
- **Remote desktop** to a paired Windows or Mac computer, if its user allows it.
- **Servers.** Let the agent use a computer over SSH, or run a model there with vLLM, llama.cpp or Ollama.
- **Clusters.** Join several Linux computers with NVIDIA GPUs to run one model that's too big for any of them.

### And the rest

| | |
|---|---|
| **Memory** | The Brain keeps your preferences, decisions and project facts. Browse it as a graph, and edit or delete anything. |
| **Personalities** | Nine ways for Obelisk to work with you, from straight to the point to a teacher who explains each step. Each gets to know how you like to work, and you can read or remove its notes. |
| **Learns from feedback** | Corrections and ratings become short lessons for next time. You can review them or turn this off. |
| **Schedules** | Run tasks on their own, such as a nightly dependency check or a morning inbox summary. |
| **Skills and plugins** | Install them from GitHub or npm, in the Claude Code format, or give the Agent a link: it installs the plugin and, with your OK, the programs it needs. |
| **MCP servers** | Add tools from local MCP servers. |
| **Devices** | Work with SSH machines and serial boards: Raspberry Pi Pico, Arduino, ESP32 and Flipper Zero. **Send to Agent** starts a session that already knows the device. |
| **Hooks** | Run your own commands around the agent's actions, such as tests that must pass before it can finish. |
| **Activity** | See token use by day, model and project. |
| **Backup** | Export your conversations, memories and settings to one file, and import it on another computer. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.png">
    <img src="assets/activity-light.png" width="880" alt="The Activity page: tokens used today, this week and in all, a year of daily use, and usage by model and project.">
  </picture>
</p>

## Privacy and safety

- **Models run on your hardware**: this computer, or others you connect to it.
- **It goes online for specific things**: downloading models and updates, web search and fetching, and the accounts you connect, such as GitHub and email.
- **Passwords and tokens** stay in your system's credential store, never in settings files or exports.
- **You choose what needs approval.** By default, reading is allowed, and editing files and running commands ask first. The project handoff file is the exception: it saves without asking, unless you turn it off or deny file writing.
- **Some actions always ask**, even with auto-approve on: sending email, `sudo`, force-pushing, erasing disks, and deleting outside the project.

## Beta testing

Obelisk is in beta and changes often. Expect rough edges, and commit your work before giving the agent a big task.

**Where testing helps most right now:**

- Setup on different graphics cards and Macs: did the recommended model fit and run well?
- Real tasks on your own projects: where did the agent get stuck?
- Pairing two or more computers with Nodes.
- Two models on one worker (since v2.1.12 they take turns): is each one as fast as on its own, and does every reply finish?
- Queued messages (since v2.1.9): do they go in order when a task ends?
- On a Mac: switching, adding and deleting models in oMLX while Obelisk is open.
- The new look (v2.1.10): is anything hard to read, too faint or cut off, in light or dark?
- Questions after a task (v2.1.10): does the agent answer and stop, with the model you use?
- The project handoff (v2.1.11): is `HANDOFF.md` accurate, and does a new session pick up well from it?
- Personalities (v2.1.11): do they feel different with your model, and are their notes about you right?
- Speed (v2.1.11): are the short extra model calls after a reply noticeable on your computer?
- Servers and clusters. They're new, and haven't been tried on much hardware yet.

**Found a problem?** [Open an issue](https://github.com/buggs119/Obelisk-Release/issues/new) with:

1. What you did, what you expected and what happened.
2. The error message, if there was one.
3. Your Obelisk version, operating system, graphics card and model.

Issues are public, so leave out passwords, tokens and private code.

### Common problems

| Problem | Try this |
|---|---|
| The model won't start | On Windows, switch between CUDA, Vulkan and CPU in **Settings → Models → Runtime**. On Mac, check that oMLX is running. |
| "Model not found" on a Mac | Update to v2.1.4 or later, then click the model's name under the message box and pick one that oMLX has. |
| It's slow or runs out of memory | Press **Unload** in **Settings → Models**, then send your message again. Pick a smaller model in Setup. If it's busy after each reply, turn off the project handoff, suggestions or learning in **Settings → Agent**. |
| A worker doesn't show up | Click **Retry connection** on its card in Nodes. Put both computers on the same private network, and allow Obelisk through the firewall on Windows. |
| A worker shows only one of its models | Update Obelisk to v2.1.9 or later on both computers. |
| Gmail won't connect | Use an [app password](https://myaccount.google.com/apppasswords), not your normal one. |

More fixes are in [Troubleshooting](docs/Troubleshooting.md), and each version's changes in the [release notes](docs/Release-Notes.md).

## About this repository

This repository holds the installers and update files; Obelisk's source code isn't public. The guides are in `docs`. `latest.json` tells installed copies which version is newest, and `catalog/models.json` is the list of models Setup recommends.

## License

Proprietary. All rights reserved.
