# Code[Relay] for Mac

Notarized downloads of **Code[Relay] for Mac** — use the terminal on your own
Mac or Linux machines from another Mac, an iPhone or an Android phone, with
sessions that survive disconnects.

## Download

**[Download the latest version](https://github.com/miguelriotinto/coderelay-app/releases/latest)** — `CodeRelay-<version>.dmg` under Assets

Open the DMG and drag **Code[Relay]** to **Applications**. It is signed with
Developer ID and notarized by Apple, so it opens without a Gatekeeper warning.
Requires macOS 14 or later; runs natively on Apple silicon and Intel.

Every release lists its version, build number and SHA-256. The same app is
on TestFlight and the Mac App Store.

## You also need the relay

Code[Relay] connects to the CodeRelay server on the computer whose terminal you
want to use:

```bash
brew install miguelriotinto/coderelay/coderelay
claude-relay setup     # starts the server, prints a pairing code
```

Then in the app: **Servers… › Pair** with the host, port and code.

## Source, issues, other platforms

Source code, the Linux client and server, and the Android app live in
[miguelriotinto/CodeRelay](https://github.com/miguelriotinto/CodeRelay).
Please file issues there. This repository only hosts the Mac app's downloads.
