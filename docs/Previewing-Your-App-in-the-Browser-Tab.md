# Previewing Your App in the Browser Tab

The **Browser** tab shows sites running on your own computer, such as the dev server the agent just started.

## Open a page

- When the agent starts a dev server, its address appears in **Agent → Browser** automatically.
- The agent can also open a page for you, and the tab switches to it.
- You can type a `localhost` address yourself.
- The agent can open a page it saved as a file, such as `site/index.html` or the folder it's in. Obelisk serves the files from the session's folder on a local address, so links to images, styles and scripts next to the page work too.

## Letting the agent check the page

The agent can read the page's text, its console errors and a screenshot, so it can verify its own changes. Screenshots only reach the model if it (or the vision model in Settings) can see images.

## Limits

- The Browser tab only opens addresses on this computer. Other links open in your normal browser.
- A page saved as a file is served only from its session's folder (or the project). Hidden files, such as `.env`, are never served.
- When you're viewing a worker from the master, its Browser tab shows the worker's dev servers.

## Related
- [Working with the Agent](Working-with-the-Agent.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
