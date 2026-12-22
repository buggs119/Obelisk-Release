# Using Serial Boards

Boards like the Raspberry Pi Pico, Arduino, ESP32 and Flipper Zero show up as **serial ports** when plugged in with a data cable.

## Open a console

1. Plug the board in.
2. Open **Agent → Devices**. It appears under **Serial ports** (click **Rescan** if not).
3. Click it to open its console.

## Use the console

- Type and press **Enter** to send a line. Choose what Enter sends: **CR**, **LF** or **CR+LF**.
- **Ctrl-C** stops the running program.
- **Ctrl-D** sends end of input (a soft reset in MicroPython).
- **Clear** empties the view.

## Let the agent use it

The agent can read from and write to the board too. It asks before typing into a device unless you allow that in **Settings → Permissions**.

## Send it to the agent

Click **Send to Agent** at the top of the board's console. A card opens with what the agent needs to know about the board (its port, USB id and maker, and how to talk to it). Type what you want to do after **What I want to do:** (for example, read its files, dump its firmware or change how it works), pick the project and send it. A new Agent session starts with all of it.

Other USB devices and SSH devices have the same button. See [Adding an SSH Device](Adding-an-SSH-Device.md).

## Related
- [Adding an SSH Device](Adding-an-SSH-Device.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
