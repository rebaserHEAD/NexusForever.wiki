This is a fork of [NexusForever](https://github.com/NexusForever/NexusForever), the WildStar server emulator written in C#. Like upstream, it supports client build 16042, the game's final patch.

We track upstream's active development branch, `game_rework`, build features on top of it, and offer the ones that fit back to upstream as pull requests. Everything that has been checked in game also gets merged into one branch, `stable`, so you can play on all of it while the pull requests wait.

> **Note:** This wiki covers what the fork adds and how we work on it. For the project itself, upstream's [server setup guide](https://www.emulator.ws/installation/server-guide) and [Discord](https://discord.gg/8wT3GEQ) are the places to go.

## What the fork adds

| Change | On `stable` | Upstream |
|---|---|---|
| [Galactic Archive](Galactic-Archive): articles unlock from achievements and quests, saved per character | Yes | [#587](https://github.com/NexusForever/NexusForever/pull/587) and [#588](https://github.com/NexusForever/NexusForever/pull/588), open |
| [Web console](Web-console) commands can run as an online character | Yes | [#589](https://github.com/NexusForever/NexusForever/pull/589), open |
| [Account entitlements](Account-entitlements): every character gets the base set of a full account, so trading and the marketplace open | Yes | [#590](https://github.com/NexusForever/NexusForever/pull/590), open |
| The game listeners bind to loopback in the Aspire host | Yes | Kept local |

## Where to start

- **To run a server on your own machine:** [Running it locally](Running-it-locally).
- **To drive a server without a client in the loop:** [Web console](Web-console).
- **To see how branches and pull requests are laid out:** [Branches and workflow](Branches-and-workflow).
- **To see how a feature gets checked before it lands:** [How we verify a feature](How-we-verify-a-feature).
- **To see what's next, and what we stay out of:** [Roadmap](Roadmap).

## What you bring

A WildStar 16042 client. The repository holds server code only: no client, no client files and no game data. You extract the game tables and maps from your own copy (see [Running it locally](Running-it-locally)).

## Licence

NexusForever is licensed under the AGPL-3.0, and so is this fork. If you run a modified server that other people connect to, you owe them its source.

WildStar and everything in its client belong to NCSOFT. This project isn't affiliated with or endorsed by NCSOFT or Carbine Studios.
