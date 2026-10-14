A feature isn't done when it compiles, or when the logs look right. It's done when the state it saves matches what the game's own data says it should be, and when a player can see it working.

Most of WildStar's behaviour is driven by its game tables, so the tables tell you what should happen. That gives every table-driven feature the same check: predict the outcome from the tables, drive the feature from the server, and compare what got saved against the prediction, row by row. Then look at it in game.

```mermaid
flowchart LR
    T["Game tables"] -->|independent script| P["Prediction"]
    WC["Web console commands"] --> WS["World server"] --> DB[("Saved rows")]
    P --> CMP{"Compare row by row"}
    DB --> CMP
    CMP -->|match| G["Check it in game"]
    CMP -->|mismatch| FIX["Find out which side is wrong"]
```

## The steps

### 1. Start clean

Delete the character's rows for the feature, along with anything that would short-circuit the run. For the archive that meant its archive rows, its achievements and its titles: an achievement the character already has won't complete again. A local test database holds nothing worth keeping, so clear what you need.

Build in Debug. It's the only build that checks each game table model against its file at start-up.

### 2. Build the prediction from the tables

Write the prediction from the tables, not from the server code. If you derive it from the code you're testing, a mistake in the code shows up in both and the comparison passes anyway.

We export the tables to CSV and compute the prediction with a short script. For the archive, the prediction for each article is:

- **Bit 31,** the moment anything unlocks the article.
- **The slot bit of every entry** whose rule names one of the granted achievements, in every article that holds that entry.
- **The slot bits of the entries flagged to unlock with the article.**

The rule details are on the [Galactic Archive](Galactic-Archive#the-unlock-rules) page.

### 3. Drive the feature from the server

Use the [web console](Web-console) with the character's name in the Character box, so commands run as that character. For a long run, script it over the console's socket instead of typing; the Web console page has a minimal sender.

Most commands answer nothing when they work, so the run itself proves nothing. The proof comes next.

### 4. Read what was saved

Query the character database. The Aspire host starts phpMyAdmin alongside MySQL, and the dashboard links to it. For the archive:

```sql
SELECT articleId, HEX(unlockedFlags), HEX(viewedFlags)
FROM character_archive_article
WHERE id = <character id>
ORDER BY articleId;
```

The character's id is in the `character` table.

### 5. Compare

Compare every row with its prediction. A mismatch means one of the two is wrong, and either answer is worth having: a bug in the feature, or a gap in how we read the tables.

### 6. Look at it in game

Logs and rows don't show what the player sees. Open the client and check the feature from the player's side: the panel lists what it should, counts update, and state holds across a world change and a fresh login.

## When the client has to act

Some things only start from the client. A quest counts as complete only when the player hands it in, and the hand-in comes from the client. To set one up from the console:

1. Pick a quest the character's faction can hand in. A quest for the other faction shows no hand-in at all.
2. `teleport location <id>` to the quest's receiver location, then `quest add <id>` and `quest achieve <id>`.
3. Hand it in from the client.

Check first that the quest's receiver has a spawn in the world database, or there's nobody to hand it in to.

Anything that needs two characters online, such as trading, needs two clients. Both run side by side on one machine.

## Worked example: the Galactic Archive

The run behind [PR #588](https://github.com/NexusForever/NexusForever/pull/588), on a local server:

| Step | Result |
|---|---|
| Start-up, Debug build | 251 articles and 847 unlock rules loaded |
| Prediction | Built from `ArchiveEntryUnlockRule`, `ArchiveArticle` and `ArchiveEntry` |
| Drive | 180 `achievement grant` commands, every achievement that unlocks something |
| Saved | 134 articles, opening 214 of their 464 entry slots; 63 articles complete |
| Compare | Every saved word matched its prediction: 0 mismatches |
| Quests | Two hand-ins in game, each updating the expected articles to the predicted words |
| In game | The panel's count of updated articles matched the saved rows, and read state held across world changes |

The same run was repeated, from a cleared character, after the code was reworked for review, with the same result.
