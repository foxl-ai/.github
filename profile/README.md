<p align="center">
  <a href="https://foxl.ai"><img src="assets/readme/foxl.svg" width="64" height="64" alt="Foxl" /></a>
</p>

<h1 align="center">Foxl</h1>

<p align="center">
  <strong>Your day. A little lighter.</strong><br />
  Your personal AI agent for orders, bookings, mail, your calendar and meeting notes.<br />
  It works on your own computer, and your phone keeps you posted.
</p>

<p align="center">
  <a href="#get-started"><strong>Download Foxl</strong></a> &nbsp;·&nbsp;
  <a href="https://foxl.ai">Website</a> &nbsp;·&nbsp;
  <a href="https://docs.foxl.ai/docs">Documentation</a> &nbsp;·&nbsp;
  <a href="https://foxl.ai/changelog">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/foxl-ai/foxl/releases/latest"><img src="https://img.shields.io/github/v/release/foxl-ai/foxl?style=flat&label=latest%20release&color=0969E3&logo=github&logoColor=white" alt="Latest Foxl release" /></a>
  <a href="https://github.com/foxl-ai/foxl/releases"><img src="https://img.shields.io/github/downloads/foxl-ai/foxl/total?style=flat&label=downloads&color=0969E3&logo=github&logoColor=white" alt="Total downloads" /></a>
  <a href="https://discord.gg/6J53VyV2Fy"><img src="https://img.shields.io/badge/join%20us-5865F2?style=flat&label=discord&logo=discord&logoColor=white" alt="Join the Foxl Discord" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/desktop-dark.webp" />
    <img src="assets/readme/desktop-light.webp" width="100%" alt="Foxl on a Mac, in a chat called Saturday move checklist. Asked to look through the move folder and say what to get done tonight, Foxl worked for 23 seconds and answers with a table of three tasks, why each is for tonight and how long it takes: book the freight elevator at Maple Street for Saturday 9 to 12, forward the mail to 412 Maple Street, and book the internet install at Maple Street. The rest can wait for its day." />
  </picture>
</p>
<p align="center"><sub>One request, a folder of moving notes, and a short table of what to do tonight. The Foxl 0.11.0 desktop app on a made-up week: the names, addresses and the chat's words were written for the picture.</sub></p>

## Agents for the rest of us

Agents today are built for the people who build agents: a terminal, an API key, a
configuration file, and a new vocabulary to learn before anything useful happens.

We think the agent should come to you instead. It belongs where the work already
is, with your files, your browser, and your meetings, and it should keep going
while you are away and then tell you plainly what it did.

That is the barrier we are taking away. Not the model and not the tooling, but
the distance between an ordinary person and work that is finished.

## What we build

| | | |
| :--- | :--- | :--- |
| **Hand it off** | Ask once. Approve it in one tap. Foxl does the errand on your own computer, with the files, browser, and permissions you give it, and brings you one clear card when it needs your OK. | [foxl.ai][web] |
| **The Foxl computer** | Keeps going while your Mac sleeps. A chat can work in the cloud on your Foxl credits, kept apart from your Mac's files and memory. Your Mac stays free and is the default. | [How it works][foxl-computer] |
| **On your phone** | Your desk keeps working. Take Foxl with you: the brief a schedule writes, the steps that wait for your OK, and your meeting notes. | [Connect your phone][phone] |
| **Notes** | Your next meeting. With you in mind. Record a meeting, follow live captions with a translation under each line, and leave with the decisions, owners and dates. | [foxl.ai/notes][notes] |

One version number, one changelog, one agent on your computer, in the cloud, and on your phone.

## The ideas behind Foxl

Good software should leave you more room for the work that matters.

- **Make room for attention.** One calm workspace, with detail available as the work calls for it.
- **Keep you in control.** You choose the model and the permissions. When a step needs your OK, Foxl asks on one clear card, and the chat shows what it did.
- **Let context carry forward.** Memory stays yours to read and edit, as plain Markdown on your own machine.
- **Respect your choices.** Foxl's own models, an account you already use, a provider API key, or a model running on your own hardware.

## Get started

```sh
brew install --cask foxl-ai/tap/foxl
```

Or take the direct download for [macOS][macos], [Windows][windows], or
[Linux][linux]. On iPhone and iPad, get Foxl from the [App Store][ios-store] or
join the [TestFlight beta][ios]. On Android, install the
[APK][android]. In a browser, open [app.foxl.ai][app].

## Open at the edges

Foxl is proprietary software. The parts that ask for access to your machine are not.

| Repository | What it is |
| :--- | :--- |
| [**foxl**](https://github.com/foxl-ai/foxl) | Releases and downloads for every platform |
| [**skills**](https://github.com/foxl-ai/skills) | The skill library your agent installs from. MIT-0 |
| [**browser-extension**](https://github.com/foxl-ai/browser-extension) | Lets the agent work in your real Chrome tabs. Apache-2.0 |
| [**homebrew-tap**](https://github.com/foxl-ai/homebrew-tap) | The Homebrew cask, published by the release pipeline |
| [**signal-cli**](https://github.com/foxl-ai/signal-cli) | A small Signal CLI in Rust, with MCP support |

## Talk to us

[Get help or share feedback](https://foxl.ai/support) &nbsp;·&nbsp;
[Join Discord](https://discord.gg/6J53VyV2Fy) &nbsp;·&nbsp;
[Security and privacy](https://foxl.ai/security)

For a security issue, write to [security@foxl.ai](mailto:security@foxl.ai) privately.

<p align="center"><sub>© 2026 Foxl AI · Made in San Francisco.</sub></p>

[web]: https://foxl.ai
[notes]: https://foxl.ai/notes
[foxl-computer]: https://docs.foxl.ai/docs/desktop/foxl-computer
[phone]: https://docs.foxl.ai/docs/get-started/desktop-relay
[app]: https://app.foxl.ai
[macos]: https://github.com/foxl-ai/foxl/releases/latest/download/Foxl-latest-universal.dmg
[windows]: https://github.com/foxl-ai/foxl/releases/latest/download/Foxl-latest-setup.exe
[linux]: https://github.com/foxl-ai/foxl/releases/latest/download/Foxl-latest.AppImage
[ios-store]: https://apps.apple.com/app/id6778292200
[ios]: https://testflight.apple.com/join/VpG4EK19
[android]: https://github.com/foxl-ai/foxl/releases/latest/download/Foxl-latest.apk
