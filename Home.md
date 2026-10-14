![index, committed](https://img.shields.io/badge/index-committed-2ea44f) ![verified 2026-10-14](https://img.shields.io/badge/verified-2026--10--14-6e7781) [![stable a4e75b18](https://img.shields.io/badge/stable-a4e75b18-6e7781)](https://github.com/rebaserHEAD/NexusForever/commit/a4e75b18)

This is a fork of [NexusForever](https://github.com/NexusForever/NexusForever), the WildStar server emulator written in C#. Like upstream, it supports client build 16042, the game's final patch. We track upstream's `game_rework`, build features on top of it, and offer the ones that fit back to upstream. Everything checked in game also lands on one branch, `stable`, so you can play on all of it while the pull requests wait.

> [!NOTE]
> This wiki covers what the fork adds and how we work on it. For the project itself, upstream's [server setup guide](https://www.emulator.ws/installation/server-guide) and [Discord](https://discord.gg/8wT3GEQ) are the places to go.

## Start here

| If you want to | Read |
|---|---|
| Run a server on your own machine | [Running it locally](Running-it-locally) |
| Drive a server without a client in the loop | [Using the web console](Using-the-web-console) |
| Write a change upstream will take | [Contributing](Contributing) |
| See what's next, and what we leave to upstream | [Roadmap](Roadmap) |

## What the fork adds

Everything here is on `stable`. The badges show each pull request's state upstream as it stands now.

| Change | Upstream |
|---|---|
| [Galactic Archive](Galactic-Archive): articles unlock from achievements and quests, saved per character | [![#587](https://img.shields.io/github/pulls/detail/state/NexusForever/NexusForever/587?label=%23587)](https://github.com/NexusForever/NexusForever/pull/587) [![#588](https://img.shields.io/github/pulls/detail/state/NexusForever/NexusForever/588?label=%23588)](https://github.com/NexusForever/NexusForever/pull/588) |
| [Web console](Web-console) commands can run as an online character | [![#589](https://img.shields.io/github/pulls/detail/state/NexusForever/NexusForever/589?label=%23589)](https://github.com/NexusForever/NexusForever/pull/589) |
| [Account entitlements](Account-entitlements): every character gets the base set of a full account, so trading and the marketplace open | [![#590](https://img.shields.io/github/pulls/detail/state/NexusForever/NexusForever/590?label=%23590)](https://github.com/NexusForever/NexusForever/pull/590) |
| The game listeners bind to loopback in the Aspire host | Kept local |

## Every page

### Guides

Steps to a goal.

- [Running it locally](Running-it-locally) - from a fresh clone to a character in the world, on one Windows machine.
- [Using the web console](Using-the-web-console) - run GM commands without a client in the loop, by hand or from a script.
- [Adding a player feature](Adding-a-player-feature) - packets, tables, saved state, the player's manager and handlers, with the silent steps marked.
- [Verifying a feature](Verifying-a-feature) - predict from the game tables, drive from the server, compare row by row, then look in game.
- [Taking a change upstream](Taking-a-change-upstream) - from a fresh branch to an open pull request, by way of `stable`.
- [Syncing with upstream](Syncing-with-upstream) - bring upstream's latest into `game_rework` and `stable`.

### Explanation

Why things are the way they are.

- [Server architecture](Server-architecture) - nine processes, three client connections, the broker, and the one thread that runs the game.
- [Login handshake](Login-handshake) - from a password to a character in the world: three servers and two tokens.
- [Game tables](Game-tables) - how the server loads the client's tables, and the one switch that decides which.
- [Branches and workflow](Branches-and-workflow) - why the fork runs a clean line for upstream beside a line to play on.
- [Upstream branches](Upstream-branches) - which upstream branch holds which work, and where a change should go.
- [Contributing](Contributing) - how upstream takes changes, where its rules come from, which wins when they disagree, and what we add on top.
- [Galactic Archive](Galactic-Archive) - how articles unlock, save and come back after a world change.
- [Account entitlements](Account-entitlements) - why every account looked like a trial, and the base set that fixes it.

### Reference

Facts to look up.

- [Server architecture processes and projects](Server-architecture-processes-and-projects) - every process's ports, databases and queue, start order, config keys, project layers.
- [Game tables file formats](Game-tables-file-formats) - byte layouts of `.tbl`, `.bin` and `.nfmap`.
- [Databases](Databases) - the seven databases, who owns each, the naming rules, and every table.
- [Web console](Web-console) - endpoints, message format, which commands need a character, replies.
- [Galactic Archive messages and storage](Galactic-Archive-messages-and-storage) - rule types, opcodes, the two flag words, the saved table.
- [Contributing code style](Contributing-code-style) - upstream's C# from the file down to the line, written rules and unwritten habits.
- [Contributing code patterns](Contributing-code-patterns) - layers, registration, message models, handlers, the world thread, saves, commands and scripts, old pattern and new.
- [Contributing pull requests](Contributing-pull-requests) - targets, scope, titles, what reviewers ask for, how pull requests land, what's refused, bug reports.

### Design

What we intend to build.

- [Roadmap](Roadmap) - what we build next on open ground, and what we leave to upstream.
- [Trading design](Trading-design) - player-to-player trading: built, not yet run. Echoed offers, re-checked items, one transaction for both characters.

## About

### This wiki

- [Documentation standards](Documentation-standards) - page kinds, the status ladder and the header badges. Read it before you write a page.
- [Documentation standards house style](Documentation-standards-house-style) - chapters, callouts, tables, diagrams, spelling and voice.

### What you bring

A WildStar 16042 client. The repository holds server code only: no client, no client files and no game data. You extract the game tables and maps from your own copy ([Running it locally](Running-it-locally)).

### Licence

NexusForever is licensed under the AGPL-3.0, and so is this fork. If you run a modified server that other people connect to, you owe them its source.

WildStar and everything in its client belong to NCSOFT. This project isn't affiliated with or endorsed by NCSOFT or Carbine Studios.
