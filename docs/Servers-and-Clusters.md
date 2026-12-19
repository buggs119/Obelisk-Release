# Servers and Clusters

The **Nodes** page can also hold computers that don't run Obelisk, reached over SSH: a Linux box, a build machine or a GPU server.

- **Servers**: the agent can use a server for commands and files, and a **compute server** runs a model for your computer.
- **Clusters**: several computers run one model that's too big for any of them.

## Before you start

Add each computer in **Agent → Devices** first, with its address, user name and password or key. See [Adding an SSH Device](Adding-an-SSH-Device.md). Servers and clusters use those devices.

## Add a server

1. Open **Nodes** and click **Add server**.
2. Pick the computer (its SSH device) and give it a name.
3. Click **Check this computer** to see its operating system, NVIDIA GPUs and which model servers are installed.
4. Choose what it's for:
   - **The agent can use it**: the agent runs commands and moves files there with its SSH tools. Changes ask you first unless you allow them in **Settings → Permissions**.
   - **Compute server**: it runs a model for this computer.
5. Click **Save**.

## Run a model on a compute server

Pick how the model runs:

| Choice | Model | Needs on the server |
|---|---|---|
| **vLLM** | A Hugging Face model id (`Qwen/Qwen3-32B`) or a folder | An NVIDIA GPU and vLLM (`pip install vllm`) |
| **llama.cpp** | The path of a `.gguf` file | `llama-server` |
| **Ollama** | An Ollama model name (`qwen3:32b`) | Ollama. Obelisk starts it and pulls the model |
| **Already running** | The model's name | A model server you start yourself, with an OpenAI-style API |

Then on the server's card:

1. Click **Start model**. Large models take several minutes to load. Click **Log** to watch.
2. When it says **Running**, click **Use here**. The agent and Cowork on this computer now use that model. To use it for one session only, pick it under **Run on** in the chat's model menu.

The model server listens only on the server itself. Your computer reaches it through the SSH connection, so no port is opened on your network.

**Stop model** stops it (for Ollama, it unloads the model). **Stop using** goes back to this computer's model.

## Make a cluster

A cluster spreads one model across the GPUs of several computers, using Ray and vLLM.

Every computer in the cluster needs:

- Linux with NVIDIA GPUs.
- The same versions of vLLM and Ray (`pip install vllm` installs both).
- A network path to the first computer (the head) on Ray's port (6379 unless you change it).

Then:

1. Open **Nodes** and click **New cluster**.
2. Pick the **head** (it runs Ray's head and the model's API), and tick the other computers.
3. Click **Check these computers**: each one should show its GPUs and "vLLM and Ray ready".
4. Enter the **model** (a Hugging Face id, like `Qwen/Qwen3-235B-A22B`) and the number of **GPUs in each computer**.
5. Click **Save**, then **Start model** on the cluster's card.

Obelisk starts Ray on the head, joins the other computers to it, then starts vLLM. The model is split across the GPUs inside each computer and across the computers. Each computer downloads the model on first start. When the cluster shows **Running**, click **Use here** or pick it under **Run on**.

## If something goes wrong

- Click **Log** on the card to see the model server's output, or **Ask Cowork** on the error.
- "missing vllm and ray": install vLLM on that computer (`pip install vllm`).
- A cluster that doesn't start: check that every computer can reach the head's Ray port, and that they have the same vLLM version.
- Two models can't use the same port on one computer. Pick another port.

## Related
- [Adding an SSH Device](Adding-an-SSH-Device.md)
- [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md)
- [Using a Worker's Model and Handing Off Work](Using-a-Workers-Model-and-Handing-Off-Work.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
