# Orchestratus Momento

A window where a person runs agent sessions: the session list, the conversation feed, the open file and the input field stand side by side. Windows and Android, the same sessions.

**Stage: beta.** Product site and downloads: [orchestratusmomento.vostrukhin.com](https://orchestratusmomento.vostrukhin.com)

This repository is a description of the product. The product code is closed and does not live here.

## The problem

An agent session today is a browser tab or a chat window. The context of the work lives around it: which file is open, what was said two hours ago, what was selected, what was typed but not sent. Moving between machines means losing that context and starting again.

Orchestratus makes the session the centre: the person sees the list of sessions, the feed of one session, the file under discussion and the input field at once, and moves between a computer and a phone without losing the place.

## What it does

- **One screen.** Session list, conversation feed, the open file and the input field stand side by side. Switching takes one click.
- **Model of your choice.** The model and the key are yours: requests go straight to the provider, there is no middleman.
- **Switch without friction.** Computer and phone are one session. Reading position and the draft stay where you left them.
- **The human context.** Draft, selection and pins are kept by themselves. Close the window or move to another machine and everything is there.
- **A quiet feed.** Tool calls fold into plaques on demand: detail from two to five, nothing extra distracts.
- **Groups and archive.** Sessions are grouped by meaning, favourites on top, finished ones move to the archive.
- **Several machines.** The server holds the sessions, thin clients connect over the network: Windows, Android, a second machine.
- **Several agents at once.** More than one agent works on a task at the same time, each with its own session and its own model.

## How it is built

- WPF client (.NET 9), Kotlin Android client (Compose, Hilt).
- A Node.js bridge to the agent core.
- HTTP exchange with a news stream; a machine-pair token in the header.
- The server owns the sessions; clients are thin and reconnect to the same state.

## Scope

- Stage is beta: features work, a release date is not announced.
- The product code, the server and the clients are closed source.
- Questions and early access: [@vvvostr](https://t.me/vvvostr).
