# Installing Obelisk

Obelisk runs on **macOS (Apple Silicon)** and **Windows (64-bit)**.

## Download

1. Open the [Obelisk releases page](https://github.com/buggs119/Obelisk-Release/releases/latest).
2. Download the file for your computer:

| Computer | File |
|---|---|
| Mac with Apple Silicon (M1 or newer) | `Obelisk_<version>_aarch64.dmg` |
| Windows | `Obelisk_<version>_x64-setup.exe` |

## Install on Mac

1. Open the `.dmg` file.
2. Drag **Obelisk** into **Applications**.
3. Open Obelisk from Applications. It isn't notarized by Apple yet, so macOS may block it the first time. If so, go to **System Settings → Privacy & Security** and click **Open Anyway**.

On Mac, Obelisk runs models through **oMLX**, which you install separately. [Setting Up a Model](Setting-Up-a-Model.md) walks you through it.

## Install on Windows

1. Run `Obelisk_<version>_x64-setup.exe`.
2. Follow the installer. If Windows SmartScreen appears, choose **More info → Run anyway**.
3. Start Obelisk from the Start menu.

> **Note:** Obelisk needs the WebView2 runtime, which Windows 11 already includes.

## What happens next

On first start Obelisk opens **Setup**. It checks your hardware and recommends models that fit. Continue with [Setting Up a Model](Setting-Up-a-Model.md).

## Related
- [Updating Obelisk](Updating-Obelisk.md)
- [Troubleshooting](Troubleshooting.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
