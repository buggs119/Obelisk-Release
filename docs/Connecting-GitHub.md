# Connecting GitHub

Connecting GitHub lets Obelisk clone your repositories, push branches, open pull requests and read CI results.

## 1. Create a token

1. On GitHub, open **Settings → Developer settings → Personal access tokens**.
2. Create a **fine-grained token** (recommended):
   - Choose the repositories Obelisk may use.
   - Grant **Contents**, **Pull requests** and **Issues**: *Read and write*. Metadata read is added automatically.
3. Or create a **classic token** with the `repo` scope.

## 2. Add it to Obelisk

1. Open **Connections → Accounts**.
2. Click **Add connection** and pick **GitHub**.
3. Paste the token (`github_pat_…` or `ghp_…`) and click **Connect**.

The token is kept in your computer's credential store, never in Obelisk's settings files or exports.

## More than one account

You can connect several GitHub accounts, such as a personal and a work account.

1. In **Connections → Accounts**, open the GitHub card and click **Add another account**.
2. Paste a token for the other account and click **Add**.

The first account is the **primary** one; the others are **secondary**. Obelisk uses the primary account, except for repositories that belong to a secondary account (`github.com/<that-login>/…`), which use that account automatically. Click **Make primary** on a secondary account to swap them. Each token is kept in your computer's credential store.

## What the agent can do

- Clone, pull and push over HTTPS with its git tool, signed in automatically.
- Call the GitHub API: issues, pull requests, reviews and CI status.
- Open a pull request for its branch, read failing checks and reply to review comments.

Changes on GitHub (creating, editing or deleting) ask for your approval unless you change that in **Settings → Permissions**.

> **Security:** The token is given only to Obelisk's own git commands. Ordinary shell commands the agent runs can't read it.

### Shell commands and the gh CLI

Since v2.0.13, shell commands don't get your token. The agent uses its own git tool to clone, pull and push, and its GitHub tool for issues and pull requests, so you don't need to do anything.

If you want to use `gh` or `git push` yourself in a terminal, sign in there separately (for example with `gh auth login`).

## Disconnect

Open **Connections → Accounts** and click **Remove** next to the account. Removing the primary account makes the next one primary. Revoke the token on GitHub as well if you no longer need it.

## Related
- [Cloning a Repository](Cloning-a-Repository.md)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
