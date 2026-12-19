# Exploring Code Graphs

A code graph maps the files, classes and functions in a project and how they call and import each other. It's built offline, with no model and no network.

## Build a graph

1. Go to **Agent → Graphs**.
2. Pick a project and build its graph. You can also type `/graphify` in a session.

Supported languages: Python, JavaScript, TypeScript, Rust, Go, Java, C, C++, C#, Ruby and PHP.

## Read it

| Panel | Shows |
|---|---|
| **Communities** | Groups of code that work closely together, largest first |
| **Most connected** | The parts many other parts depend on |
| **Surprising connections** | Links between areas you might not expect |

The agent can use the graph too: ask it how two parts connect, or what a change might affect.

## Related
- [Pairing Computers with Nodes](Pairing-Computers-with-Nodes.md): graphs built on a worker show on the master.

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
