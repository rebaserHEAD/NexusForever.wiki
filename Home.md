**Status:** committed\
**Verified:** 2026-10-14 against `stable` @ `a4e75b18`

This is a fork of [NexusForever](https://github.com/NexusForever/NexusForever), the WildStar server emulator written in C#. Like upstream, it supports client build 16042, the game's final patch. We track upstream's `game_rework`, build features on top of it, and offer the ones that fit back to upstream. Everything checked in game also lands on one branch, `stable`, so you can play on all of it while the pull requests wait.

> **Note:** This wiki covers what the fork adds and how we work on it. For the project itself, upstream's [server setup guide](https://www.emulator.ws/installation/server-guide) and [Discord](https://discord.gg/8wT3GEQ) are the places to go.

## What the fork adds

| Change | Upstream |
|---|---|
| [Galactic Archive](Galactic-Archive): articles unlock from achievements and quests, saved per character | [#587](https://github.com/NexusForever/NexusForever/pull/587) and [#588](https://github.com/NexusForever/NexusForever/pull/588), open |
| [Web console](Web-console) commands can run as an online character | [#589](https://github.com/NexusForever/NexusForever/pull/589), open |
| [Account entitlements](Account-entitlements): every character gets the base set of a full account, so trading and the marketplace open | [#590](https://github.com/NexusForever/NexusForever/pull/590), open |
| The game listeners bind to loopback in the Aspire host | Kept local |

All of it is on `stable`.

## Guides

- [Running it locally](Running-it-locally) - from a fresh clone to a character in the world, on one Windows machine.
- [Using the web console](Using-the-web-console) - run GM commands without a client in the loop, by hand or from a script.
- [Verifying a feature](Verifying-a-feature) - predict from the game tables, drive from the server, compare row by row, then look in game.
- [Taking a change upstream](Taking-a-change-upstream) - from a fresh branch to an open pull request, by way of `stable`.
- [Syncing with upstream](Syncing-with-upstream) - bring upstream's latest into `game_rework` and `stable`.

## Explanation

- [Branches and workflow](Branches-and-workflow) - why the fork runs a clean line for upstream beside a line to play on.
- [Galactic Archive](Galactic-Archive) - how articles unlock, save and come back after a world change.
- [Account entitlements](Account-entitlements) - why every account looked like a trial, and the base set that fixes it.

## Reference

- [Web console](Web-console) - endpoints, message format, which commands need a character, replies.
- [Galactic Archive messages and storage](Galactic-Archive-messages-and-storage) - rule types, opcodes, the two flag words, the saved table.

## Design

- [Roadmap](Roadmap) - what we build next on open ground, and what we leave to upstream. `discussion`.

## About this wiki

- [Documentation standards](Documentation-standards) - page kinds, status, the header block and house style. Read it before you write a page.

## What you bring

A WildStar 16042 client. The repository holds server code only: no client, no client files and no game data. You extract the game tables and maps from your own copy ([Running it locally](Running-it-locally)).

## Licence

NexusForever is licensed under the AGPL-3.0, and so is this fork. If you run a modified server that other people connect to, you owe them its source.

WildStar and everything in its client belong to NCSOFT. This project isn't affiliated with or endorsed by NCSOFT or Carbine Studios.
