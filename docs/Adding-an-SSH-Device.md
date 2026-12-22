# Adding an SSH Device

Obelisk can run commands and copy files on another machine over SSH: a Raspberry Pi, a Mac, a Windows PC or any Linux computer.

## Before you start

Turn on SSH on the device:

| Device | How |
|---|---|
| Raspberry Pi | In Raspberry Pi Imager, **Edit settings → Services → Enable SSH**, or run `sudo raspi-config` → Interface Options → SSH |
| Mac | **System Settings → General → Sharing → Remote Login** |
| Windows | Install **OpenSSH Server** under Optional features and start the service |
| Linux | Install and start `openssh-server` |

## Add the device

1. Open **Agent → Devices** and click **+ Add** under **Over SSH**.
2. Choose the **Type**, then fill in **Name**, **Address** (like `raspberrypi.local` or `192.168.1.20`), **Port** and **User name**.
3. Choose to sign in with a **Password** or an **SSH key file**.
4. Click **Check and connect**.

## Confirm the host key

The first time, Obelisk shows the device's **host key** before sending any password.

1. On the device, run:
   ```
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```
2. Compare the `SHA256:…` value with the one Obelisk shows.
3. If they match, click **It matches, connect**. If they don't, click **Cancel**: someone may be intercepting the connection.

Obelisk remembers the key. If it ever changes, Obelisk refuses to connect and tells you. If the device was reinstalled, remove it and add it again.

## Use it

Ask the agent to run commands or copy files on the device by name. It asks before running commands on a device unless you allow that in **Settings → Permissions**. Reading and copying files from the device user's home folder doesn't ask; anywhere else on the device asks, like running a command.

To start a session about the device, open it in **Devices** and click **Send to Agent**. The card already says which device it is and how to reach it; add what you want to do, pick the project and send it.

## Related
- [Using Serial Boards](Using-Serial-Boards.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
