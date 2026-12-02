<p align="center">
  <img src="assets/readme/icon.png" width="128" alt="Code[Relay] app icon">
</p>

<h1 align="center">Code[Relay]</h1>

<p align="center">
  <b>Your terminal, from any screen.</b><br>
  Use the terminal on your own Mac or Linux machines from another Mac, an iPhone, or an Android phone, with sessions
  that survive disconnects.
</p>

<p align="center">
  <a href="https://github.com/miguelriotinto/coderelay-app/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-notarized_DMG-black?style=for-the-badge&logo=apple" height="40" alt="Download for Mac"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/server-self--hosted-green" alt="Self-hosted server">
  <img src="https://img.shields.io/badge/data%20collected-none-green" alt="No data collected">
</p>

<p align="center">
  <img src="assets/readme/hero.png" width="760" alt="Code[Relay] for Mac: a server and its sessions in the sidebar, next to Claude Code running in a relay session">
</p>

---

This repository hosts the notarized downloads of **Code[Relay] for Mac**. Code[Relay] is a small server that keeps
your terminal sessions alive on the machine that does the work, and native apps that attach to them from anywhere.
The relay is yours: nothing runs in someone else's cloud, and a dropped connection only means reattaching to exactly
where you were.

## What it does

- **Sessions that outlive the connection.** Every session is a real login shell on your machine, kept running by the
  relay. Reattach and the full scrollback is replayed in one go.
- **Made for coding agents.** Code[Relay] recognises Claude Code, Codex, opencode, Copilot CLI, Cursor Agent and
  Droid, and shows when each one is working, finished, or waiting for you.
- **Several servers, one window.** Pair more than one machine and switch between their sessions from one sidebar.
- **Pair with a code.** `claude-relay setup` prints a single-use pairing code that expires in five minutes; each
  device gets its own token you can revoke.
- **Clipboard both ways.** Paste images into a session, and copies made in tmux, vim or kitty land on your Mac.

## Install

**[Download the latest version](https://github.com/miguelriotinto/coderelay-app/releases/latest)** — `CodeRelay-<version>.dmg` under *Assets*.

Drag Code[Relay] onto Applications and open it from there. It's signed with Developer ID and notarized by Apple.
Requires macOS 14 or later, on Apple silicon or Intel. Every release lists its version, build number and SHA-256.

### You also need the relay

Code[Relay] connects to the relay server on the computer whose terminal you want to use. On a Mac:

```bash
brew install miguelriotinto/coderelay/coderelay
claude-relay setup     # starts the server, prints a pairing code
```

Then in the app: **Servers… › Pair** with the host, port and code. For Linux servers, the Linux client and the
Android app, see [miguelriotinto/CodeRelay](https://github.com/miguelriotinto/CodeRelay#installation).

## Privacy

- **The developer collects no data.** No analytics, no tracking, no advertising, no crash reporting, and no account.
- **Your terminal goes only to your server.** What you type, the output, and pasted images travel directly between
  the app and the relay you run.
- **Tokens stay in your Keychain.** Server bookmarks and settings stay on your Mac.
- **Push notifications are optional.** When you turn them on, Apple delivers alerts your own server writes.

Read the full [Privacy Policy](https://github.com/miguelriotinto/CodeRelay/blob/main/PRIVACY.md).

## Questions

<details>
<summary><b>The app can't connect to my server</b></summary>

On the server, run `claude-relay status` to check the relay is running, and `claude-relay setup` for a fresh pairing
code. Plain `ws://` works only on your local network; to reach a server over Tailscale or the internet, turn on TLS
(see [When TLS is required](https://github.com/miguelriotinto/CodeRelay#when-tls-is-required)).
</details>

<details>
<summary><b>Does my code go through your servers?</b></summary>

No. There are no Code[Relay] servers. The app talks only to the relay you installed on your own machine.
</details>

<details>
<summary><b>How do I revoke a device?</b></summary>

On the server, `claude-relay token list` shows every paired device. Remove one with `claude-relay token delete <token-id>`.
</details>

## Support

Questions, problems, or ideas? Write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**, or
[open an issue](https://github.com/miguelriotinto/CodeRelay/issues/new) in the main repository, where the source,
the Linux client and server, and the Android app live. Release notes are in
[Releases](https://github.com/miguelriotinto/coderelay-app/releases).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
