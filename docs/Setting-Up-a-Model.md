# Setting Up a Model

Obelisk does its thinking with a model that runs on your own computer. You pick it once in Setup, and you can change it any time.

## On Windows

1. When Setup opens, Obelisk scans your graphics card, video memory and RAM.
2. It lists models ranked for your hardware. The best fit for tool use is marked **Recommended**.
3. Click a model to download it. Obelisk also downloads a matching llama.cpp build and starts it for you: CUDA for NVIDIA cards, Vulkan for AMD and Intel, or CPU.
4. When the download finishes, Obelisk runs a short self-test to make sure the model can use tools.

> **Tip:** Downloads resume if they're interrupted, so you can leave Setup open while they finish.

## On Mac

On Mac, Obelisk uses **oMLX** to run models.

1. Install and start oMLX.
2. In Setup, enter the oMLX server details. Any key is stored in your macOS keychain.
3. Pick a model from those oMLX offers.

## Use a server you already run

If you already run an OpenAI-compatible server (llama-server, LM Studio or Ollama's `/v1` endpoint), choose **Use a model server that's already running** in Setup and enter its address, for example `http://127.0.0.1:8080`.

## Change the model later

- **Settings → Models → Agent model** sets the model the coding agent uses.
- **Settings → Models → Assistant model** can give Cowork a model of its own. If the two don't fit in memory together, Obelisk unloads the idle one first.
- **Add from Hugging Face** and **Add from Ollama** (Windows) download models that aren't in the catalog.
- **Downloaded models** lists what's on disk, where you can delete models you no longer use.
- **Runtime** (Windows) switches between CUDA, Vulkan and CPU builds.

## Where it shows

The bottom-left corner shows the model in use. The obelisk above its name shows its state, which is also written under the name:

| Obelisk | Meaning |
|---|---|
| Gold tip | **Running** |
| Light climbing it | **Loading** |
| Red tip | **Stopped**: the model server stopped unexpectedly |
| Plain stone | **Not loaded** |

## Related
- [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md) runs a model on another computer.
- [Troubleshooting](Troubleshooting.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
