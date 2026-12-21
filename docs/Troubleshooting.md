# Troubleshooting

## Ask Cowork

Most error messages have an **Ask Cowork** button. Click it to get an explanation and the steps to fix it. See [Using Cowork](Using-Cowork.md).

## The model won't start

- Check the line under the model's name in the bottom-left corner: red means the server stopped. Open **Settings → Models** and restart it.
- On Windows with an NVIDIA card, the runtime should be CUDA. If it isn't, pick **Automatic** under **Settings → Models → Runtime** and click **Switch**.
- On Windows, try another runtime under **Settings → Models → Runtime** (CUDA, Vulkan or CPU).
- On Mac, make sure oMLX is running.
- On Mac, if it says oMLX doesn't have the model any more, click the model's name under the message box and pick another, or download it again in oMLX.
- If the model is too large for your memory, pick a smaller one in Setup.

## The agent stopped to explain it's blocked

When the agent keeps hitting the same problem, it stops and explains what's blocking it. Read its explanation, fix the cause (a missing tool, a wrong path, a failing service), then reply to continue.

## The agent asks for approval with auto-approve on

That action is on the always-ask list. See [Permissions and Auto-Approve](Permissions-and-Auto-Approve.md).

## The agent asks before fetching a web address

Addresses on your own computer or local network (`localhost`, `192.168.x.x`, `10.x.x.x` and so on) always ask first, even with Auto-approve on. Approve it if you expect the fetch, for example to test a local app. The Browser tab is another way to look at local sites.

## The agent can't push with `gh` or shell `git push`

Since v2.0.13 the GitHub token isn't given to shell commands. The agent uses its git tool and GitHub tool instead. If it keeps trying shell commands, ask it to use its git tool. See [Connecting GitHub](Connecting-GitHub.md).

## The context meter is nearly full

Obelisk compacts automatically. To do it now, type `/compact`, or start a new session with `/new`.

## A worker doesn't show up

- On the master's **Nodes** page, click **Retry connection** on its card. If it still fails, the card says why.
- Both computers must be on the same private network.
- On Windows, allow Obelisk through the firewall, and make sure the network isn't set to *Public*.
- Over a VPN, type the worker's address on the master.

## "Model error … Retrying" when using a worker's model

Before v2.0.16, the first request after a pause (a long command, or waiting for your approval) often failed with "error sending request" and was retried. Update to v2.0.16 or later: see [Updating Obelisk](Updating-Obelisk.md). If the message keeps coming back after updating, check that the worker is on and awake, and that its model is running.

## An MCP server isn't working

Open **Connections → MCP servers**. A server that didn't start shows why (often a command that isn't installed); one marked **Stopped** exited after starting. Fix the cause, then click **Restart all**. See [Adding MCP Servers](Adding-MCP-Servers.md).

## SSH says the host key changed

If you reinstalled the device, remove it in **Agent → Devices** and add it again. If you didn't, don't connect: someone may be intercepting the connection.

## Email won't connect

- **Gmail:** use an app password, not your normal password, and make sure 2-Step Verification is on.
- **Proton:** Bridge must be running, and you need the Bridge password, not your Proton password.

## Still stuck

Note what you did and what you saw, including any message Obelisk showed, and [open an issue](https://github.com/buggs119/Obelisk-Release/issues/new). Issues are public, so leave out passwords, tokens and private code.

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
