The Galactic Archive is the game's lore encyclopedia: articles about the creatures, places and people of Nexus, each made of up to 16 entries that fill in as you play. On `stable`, articles and entries unlock when a character completes an achievement or hands in a quest, the state is saved per character, and it survives world changes and restarts.

Upstream: [#587](https://github.com/NexusForever/NexusForever/pull/587) corrects the packet models and [#588](https://github.com/NexusForever/NexusForever/pull/588) adds the feature on top of it. Both are open.

## What a player sees

- **An article appears in the panel** the first time anything unlocks it. Some of its entries open with it.
- **More entries fill in** as the character finishes the achievements and quests tied to them.
- **The panel's Updated Articles count** includes every article holding an unlocked entry the player hasn't read yet, so it drops as they open them.
- **A title,** for the two articles that carry one, once every entry in the article is unlocked.

## How it hooks into the server

```mermaid
flowchart TD
    QC["QuestManager.QuestComplete<br/>(quest handed in)"] -->|quest id| UR
    AC["CharacterAchievementManager.CompleteAchievement"] -->|achievement id| UR
    UR["GalacticArchiveManager.UpdateUnlockRule"] -->|look up| IDX["GlobalGalacticArchiveManager<br/>rule index"]
    IDX -->|article and slot mask| UL["ArchiveArticle.Unlock"]
    UL -->|ServerGalacticArchiveUpdate| CL["Client"]
    UL -->|next character save| DB[("character_archive_article")]
    CU["ClientGalacticArchiveUnlock"] --> UA["GalacticArchiveManager.UnlockArticle"] --> UL
    CV["ClientGalacticArchiveViewed"] --> VA["GalacticArchiveManager.ViewArticle"] -->|next character save| DB
    WE["Player enters a world"] --> SI["GalacticArchiveManager.SendInitialPackets"] -->|one update per stored article| CL
```

In words:

1. **At start-up,** `GlobalGalacticArchiveManager` reads three game tables and builds an index: for each achievement or quest, which entry slots in which articles it opens.
2. **When a character completes an achievement or hands in a quest,** the hook at the end of that code asks the index what opens, and `GalacticArchiveManager` unlocks it and sends the client one update per article that changed.
3. **When the client unlocks or reads an article itself,** it applies the change first and then tells the server, which records it and sends nothing back.
4. **After every world entry,** the server sends every stored article again, because the client empties its archive on each world change.
5. **Changes are saved** with the rest of the character, writing only the words that changed.

## The unlock rules

Each row of `ArchiveEntryUnlockRule` ties one archive entry to up to six objects of one type:

| Rule type | Value | Fires when |
|---|---|---|
| Achievement | 0 | The achievement is completed |
| Path mission | 1 | Never yet; see [What isn't covered](#what-isnt-covered) |
| Quest | 2 | The quest is handed in. Achieving its objectives isn't enough |

Any one of a rule's objects satisfies it, and an entry with several rules opens when any of them fires. No rule in the table asks for all of its objects at once. If one ever does, the server warns at start-up and skips it.

The index maps each entry to its slot in every article that holds it. An entry can sit in more than one article, so one completion can open slots in several articles at once. 847 of the table's 867 rules end up in the index; the other 20 point at entries that aren't in any article, and a Debug line counts them.

Two flags in the tables matter on the server:

- **An entry flagged to unlock with its article** opens the first time the article does, whatever unlocked it.
- **An article flagged against client unlocks** is refused when the client asks for it. No article in the shipped table carries the flag.

## On the wire

Four opcodes belong to the archive:

| Opcode | Message | Direction | Handled |
|---|---|---|---|
| `0x0102` | `ServerGalacticArchiveRefresh` | Server to client | Not sent |
| `0x0103` | `ClientGalacticArchiveUnlock` | Client to server | Yes |
| `0x0104` | `ServerGalacticArchiveUpdate` | Server to client | Yes |
| `0x0105` | `ClientGalacticArchiveViewed` | Client to server | Yes |

**The article id is 14 bits** in all three messages that carry it. Before [#587](https://github.com/NexusForever/NexusForever/pull/587) the models read and wrote it as 32 bits, which pushed both flag words in the update 18 bits out of place.

`ServerGalacticArchiveUpdate` carries the article id and two 32-bit words, and it's absolute: the client replaces its copy of both words with what you send. Never send a delta.

| Bits of the unlocked word | Meaning |
|---|---|
| 0 to 15 | The article's entry slots. Bit N is the entry in slot N of the article's row (`ArchiveEntryId00` to `ArchiveEntryId15`), by position, not by entry id |
| 16 to 29 | Unused; the server writes zero |
| 30 | The article has been viewed |
| 31 | The article is unlocked. Without it, the client doesn't list the article at all |

The viewed word records what the player has read. Each time they open the article, it takes every bit set in the unlocked word, plus bit 30.

When the player opens an article, the client sets `viewed = viewed | unlocked | bit 30` and `unlocked = unlocked | bit 30`, then sends `ClientGalacticArchiveViewed`. The server applies exactly the same two assignments. If the words on both sides didn't end up equal, the client would keep sending it.

### A worked example

Achievement 1385 opens the entries in slots 0 and 1 of article 11. Granting it creates the article with an unlocked word of `0x80000003`: bit 31 for the article, plus bits 0 and 1. Opening the article in the panel turns both words into `0xC0000003`.

## Persistence

One row per character and article, in the character database:

| Column | Type | Holds |
|---|---|---|
| `id` | `bigint(20) unsigned` | The character id; deleting the character deletes its rows |
| `articleId` | `smallint(5) unsigned` | The article id |
| `unlockedFlags` | `int(10) unsigned` | The unlocked word, exactly as sent |
| `viewedFlags` | `int(10) unsigned` | The viewed word, exactly as sent |

The table is `character_archive_article`, keyed on `id` and `articleId`, created by the `GalacticArchive` migration.

## What isn't covered

- **Path missions.** Their rules are in the index, but nothing on `game_rework` completes a path mission yet, so they never fire. Adding them is one more hook beside the quest and achievement ones.
- **Backfill.** A character only picks up articles from completions after the feature landed. Achievements and quests finished earlier don't count.
- **A GM command for the archive.** Commands need a new permission, and that needs a migration of the auth database.
- **The title reward in game.** The code grants it, but only two articles carry one and nothing we could trigger completes either of them.

## How it was verified

On a local server, from a Debug build:

- Start-up logged 251 articles and 847 rules.
- Granting every achievement that unlocks something (180 of them, from the [web console](Web-console)) unlocked 134 articles, and every saved word matched the prediction built from the tables. [How we verify a feature](How-we-verify-a-feature) walks through that run.
- Two quest hand-ins in game updated the expected articles to the predicted words.
- The panel's count of updated articles matched the database, and an article opened in the panel stayed read across world changes.
- After a server restart and a fresh login, the stored articles came back on world entry.

## Where it lives

| Piece | Location |
|---|---|
| Rule index | `NexusForever.Game/GalacticArchive/GlobalGalacticArchiveManager.cs` |
| Per-character state | `NexusForever.Game/Entity/GalacticArchiveManager.cs`, `ArchiveArticle.cs` |
| Interfaces | `NexusForever.Game.Abstract/Entity/IGalacticArchiveManager.cs`, `IArchiveArticle.cs`, `NexusForever.Game.Abstract/GalacticArchive/IGlobalGalacticArchiveManager.cs` |
| Flags and rule types | `NexusForever.Game.Static/GalacticArchive/` |
| Packet handlers | `NexusForever.WorldServer/Network/Message/Handler/GalacticArchive/` |
| Packet models | `NexusForever.Network.World/Message/Model/GalacticArchive/` |
| Database model and migration | `NexusForever.Database.Character/Model/CharacterArchiveArticleModel.cs`, `Migrations/20261014021019_GalacticArchive.cs` |
| Hooks | the end of `QuestManager.QuestComplete` and of `CharacterAchievementManager.CompleteAchievement` |

All paths are under `Source/`.
