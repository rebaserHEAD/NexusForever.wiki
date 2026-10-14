What we build next, what we leave alone, and why. Nothing past "Done" is committed: the order below is where we're leaning, and it changes as we learn.

## Where the branch stands

On `game_rework`, the wire is nearly mapped: 927 of the 943 named opcodes have a packet model. Behaviour is the thin part. About half of what a client can send gets handled, and a dozen whole features have complete packet models and no server code at all. So the open work is behaviour on a known wire format, not new layouts.

Gameplay is thin on `game_rework` on purpose. Upstream is rebuilding it on another branch, and that shapes everything below.

## What we stay out of

| Area | Why |
|---|---|
| Spells and effects, damage, crowd control, AI, movement, prerequisites, public events, death and resurrection, creature templates | Upstream is rebuilding these on `expedition-evil-from-the-ether`, which replaces those folders nearly wholesale. Work on them here would be thrown away at the merge |
| Loot | Being rebuilt on `loot-rework` |
| Upstream's infrastructure rework: static managers to dependency injection, the packet path, sockets, the event queue, database repositories, the command system | On the maintainer's own list. Outside fixes there tend to be redone their way |

## Open ground

Features with a known wire format, no server behaviour yet, no dependency on combat, and nobody upstream working on them:

- Player-to-player trading
- Crafting and tradeskills
- The marketplace: auctions and commodities
- The CREDD exchange
- Housing neighbours and plugs
- Instance settings and resets
- Reward tracks and rotations
- Add-on channels
- Leaderboards
- Support tickets
- The fortune card game

Duels, PvP flags, challenges, hazards and most path missions have the same shape, but they need combat to mean anything, so they wait until the expedition branch merges back.

## How we pick

```mermaid
flowchart TD
    IDEA(["A gap or an idea"]) --> LAYOUT{"Is the packet layout known?"}
    LAYOUT -- no --> WIRE["Map the layout first"]
    LAYOUT -- yes --> BRANCH{"Does the expedition or<br/>loot branch already touch it?"}
    BRANCH -- yes --> LEAVE["Leave it to that branch"]
    BRANCH -- no --> COMBAT{"Does it need damage, death,<br/>AI or spell effects?"}
    COMBAT -- yes --> WAIT["Wait for combat to merge back"]
    COMBAT -- no --> REWORK{"Is it on upstream's<br/>rework list?"}
    REWORK -- yes --> DISCUSS["Raise it upstream first"]
    REWORK -- no --> OPEN["Open ground: ours to build"]
```

Within open ground, two things decide the order:

- **How cheap it is to verify.** A single-player feature driven by the game tables can be checked against a prediction from those tables ([How we verify a feature](How-we-verify-a-feature)). Anything that needs two characters online needs two clients, and anything with no source in play yet needs a GM command to feed it.
- **What it unlocks.** Tradeskills feed the two largest kinds of quest objective that nothing on the server drives yet.

And one habit for every feature: check its packet models before building on them. The archive's models were complete and carefully commented, and still wrong by a field width.

## Done

- **[Galactic Archive](Galactic-Archive).** On `stable`; upstream [#587](https://github.com/NexusForever/NexusForever/pull/587) and [#588](https://github.com/NexusForever/NexusForever/pull/588).
- **[Web console](Web-console) commands as a character.** On `stable`; upstream [#589](https://github.com/NexusForever/NexusForever/pull/589).
- **[Account entitlements](Account-entitlements).** Every character gets the base set of a full account, so the client no longer treats it as a trial account. On `stable`; upstream [#590](https://github.com/NexusForever/NexusForever/pull/590).

## Next, in the order we're leaning

1. **Player-to-player trading.** Complete packet models, no server code, no table work and no combat. With the entitlements in place the client already opens the trade window and sends the first request. Two clients run side by side on one machine, so it can be checked locally.
2. **Reward tracks.** About the archive's size, and checkable the same way, though nothing in play earns track points yet.
3. **Tradeskills and crafting.** The big one, and the one with the largest effect on content.
