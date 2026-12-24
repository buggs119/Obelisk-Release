# Pairing Computers with Nodes

**Nodes** link Obelisk on several computers on your local network. One computer is the **master**; the others are **workers**. From the master you can watch and use each worker's chats, models and graphs.

## Before you start

- Install Obelisk on each computer.
- They must be on the same private network (or see *Other networks* below).

## Pair a worker

1. **On the worker:** open **Nodes**, choose **Worker**, and click **Show pairing code**.
2. **On the master:** open **Nodes**, choose **Master**, and click **Add worker**.
3. Type the 8-digit code shown on the worker. The code works once, for 5 minutes.

The connection is encrypted and tied to each computer's own key.

## Manage a worker

From the master, open a worker's card to:

- Read and continue its Agent and Cowork chats, and answer its approvals.
- Choose, download and delete its models. It can keep several and load each one when it's called; see [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md#choose-among-a-workers-models).
- Manage its accounts, skills and plugins (**Manage**). Passwords and tokens stay on the worker.
- Update it to the latest Obelisk.

The worker's own permissions still apply.

## Check or retry a connection

Obelisk reconnects to workers by itself. To test or hurry it, on the master's **Nodes** page:

- **Check connections** tests every worker at once. Each card then shows how long the worker took to answer, or why it couldn't connect, with the time of the check. A summary appears beside the button.
- **Retry connection** tries one worker right away. It's on an offline worker's card, and in the "⋯" menu of an online one. The result appears on the card.

## Remote desktop

The master can open a worker's screen in its own remote desktop app.

1. **On the worker,** open **Nodes** and turn on **Allow remote desktop from the master**. It's off until you do, and the master can't turn it on.
   - A Windows worker also needs Remote Desktop turned on in **Windows Settings → System → Remote Desktop**. Windows Home can't accept Remote Desktop connections; it needs Windows Pro, Enterprise or Education.
   - A Mac worker needs Screen Sharing turned on in **System Settings → General → Sharing**.
2. **On the master,** open **Nodes**, click **⋯** on the worker's card and choose **Remote desktop**. Obelisk opens Remote Desktop Connection (Windows), Windows App (a Mac connecting to Windows) or Screen Sharing (a Mac connecting to a Mac), and you sign in with the worker's account as usual.

The connection goes through the encrypted link between the two copies of Obelisk, so no port is opened on your network. It closes when you close the remote desktop app, when the worker goes offline, or when you turn the setting off or unpair. Only a person can start it; the agent can't.

## Shared Brain and Activity

Memories are kept in sync across all paired computers, and the master's Activity page adds up every worker's usage.

## Lock the master

Set a master password under **Nodes** to require it before anyone controls your workers. It's asked again after a restart or 30 minutes unused.

## Other networks

A worker can allow its paired master in from other private networks, including VPNs such as Tailscale. Over a VPN, type the worker's address on the master, since discovery only works on the same network.

## Windows firewall

On Windows, allow Obelisk through the firewall when asked. Networks that Windows calls *Public* block it; the Nodes page tells you when that's the problem.

## Unpair

On the worker, open **Nodes** and click **Unpair**.

## Related
- [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
