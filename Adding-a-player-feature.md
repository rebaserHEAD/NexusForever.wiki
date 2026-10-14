![guide, committed](https://img.shields.io/badge/guide-committed-2ea44f) ![verified 2026-10-14](https://img.shields.io/badge/verified-2026--10--14-6e7781) [![stable 36921cd6](https://img.shields.io/badge/stable-36921cd6-6e7781)](https://github.com/rebaserHEAD/NexusForever/commit/36921cd6)

This guide builds a per-character feature end to end: packets, game tables, saved state, the manager on the player, handlers and an optional GM command. It's the path the [Galactic Archive](Galactic-Archive) took, and upstream's `CurrencyManager` has the same manager shape.

> [!IMPORTANT]
> Five of the steps below compile fine on their own and fail silently when they're missing. They're marked, and [Check it](#check-it) is how you catch them.

## Before you start

### What you'll have

A feature whose state is loaded with the character, saved with it, sent to the client after every world entry, and changed by packets, game events or commands.

### How it fits together

| Layer | Project | You add |
|---|---|---|
| **Wire** | `Network.World` | Message models, if they don't exist |
| **Static data** | `GameTable`, `Game.Static` | `[GameData]` on the tables you read; enums for their values |
| **Storage** | `Database.Character` | A model, a table and a migration |
| **Contracts** | `Game.Abstract` | Interfaces for the feature and a property on `IPlayer` |
| **Logic** | `Game` | The manager and its items, and four edits to `Player` |
| **Hosts** | `WorldServer` | Message handlers, and a GM command if you want one |

Handlers and message models need no registration. Both are found by reflection at start-up.

### Check the wire first

Look the feature up before writing anything: are its opcodes in `Source/NexusForever.Network/Message/GameMessageOpcode.cs`, do models exist under `Source/NexusForever.Network.World/Message/Model/`, and does anything reference them yet?

> [!WARNING]
> A complete, carefully commented model can still be wrong. The archive's models had the article id as 32 bits where the client uses 14, which pushed every field after it out of place. Check each field's width before you build on a model, and remember the client's own UI scripts name the events and functions a feature uses.

## The data

### Switch on the game tables

1. Find the tables the feature reads in `Source/NexusForever.GameTable/GameTableManager.cs`.
2. Add `[GameData]` to each property. Without it the table never loads: the property stays null, and the first use throws, long after start-up.
3. Start a Debug build. It checks each row model against its file and stops on a mismatch; a Release build would misread the rows silently.
4. Add enums for the values the feature switches on to `Source/NexusForever.Game.Static/<Feature>/`, one per file, with explicit values.

### Add the saved model

In `Source/NexusForever.Database.Character/`:

1. A model, `Model/Character<Thing>Model.cs`.
2. An `ICollection<>` of it on `Model/CharacterModel.cs`.
3. A `DbSet` and a fluent block in `CharacterContext.cs`: table `character_<thing>`, `lowerCamel` columns, the key named `PRIMARY`, and the foreign key named `FK__character_<thing>_id__character_id`. The `character_datacube` block is a good template.
4. **An `.Include` for the collection in `CharacterDatabase.GetCharacters`.** *Silent if missing:* the feature loads empty every time.

### Generate the migration

The design-time factory connects to MySQL to read the server version, so the database has to be reachable.

1. Stop the servers but leave the MySQL container running.
2. In the `WorldServer.json` in the world server's `bin\Debug\net10.0` folder, point `Database:Character:ConnectionString` at the container: its loopback port, user `root`, and its root password, all shown on the Aspire dashboard, and database `characterdb`.
3. From `Source\`:

   ```powershell
   dotnet ef migrations add <Name> --project NexusForever.Database.Character --startup-project NexusForever.WorldServer --context CharacterContext
   ```

4. Put the config back. The migration runs at the next start.

## The game

### The interfaces

In `Source/NexusForever.Game.Abstract/Entity/`:

1. `I<Thing>.cs` for one item and `I<Thing>Manager.cs` for the manager. The manager extends `IDatabaseCharacter`, plus `IUpdate` if it needs ticking, and declares `Initialise(IPlayer owner, CharacterModel model)`.
2. A property for the manager on `IPlayer.cs`.

### The manager and its items

In `Source/NexusForever.Game/Entity/`:

1. The item class, with a nested save mask (`None`, `Create`, then a flag per saved field) and two constructors: one for a new item, one from the database model.
2. The manager. It takes the services it needs through its constructor, in a `#region Dependency Injection`, and builds its items from the model's collection in `Initialise`.
3. A registration for the manager, `AddTransient`, in `ServiceCollectionExtentions.cs` beside `CurrencyManager`'s.

That's upstream's newer shape, and the one new work should follow. Most older managers, titles and datacubes among them, are built with `new XManager(this, model)` instead ([Contributing code patterns](Contributing-code-patterns#old-and-new)). The archive's managers moved to the newer shape after its in-game checks, so this shape is read from the code, not yet run.

> [!IMPORTANT]
> In the constructor that loads from the database, reset the save mask to `None` at the end. Setting the fields through their setters marks them changed, and without the reset every loaded item is written back on every save.

### Wire it into the player

Five separate edits to `Source/NexusForever.Game/Entity/Player.cs`. **Each one compiles without the others.**

| Edit | Where | If you miss it |
|---|---|---|
| **The property** | Beside the other managers, `{ get; }` | Compile error |
| **Take it in the constructor** | A parameter on `Player`'s constructor, assigned beside `CurrencyManager` | A null reference at login |
| **Initialise it** | `Initialise`, beside `CurrencyManager.Initialise` | *Silent:* nothing loads, then a null reference when the manager acts |
| **Save it** | `Save(CharacterContext)` | *Silent:* changes are lost on relog |
| **Send it** | `SendPacketsAfterAddToMap` | *Silent:* the client shows nothing |

Add a sixth, a call in `Update`, if the manager ticks.

### A global index, if you need one

If the feature needs an index built from the game tables once, like the archive's unlock rules, give it a global manager:

1. An interface in `Game.Abstract` and a plain class in `Game`.
2. Register it with `AddSingleton` in an `AddGame<Feature>` method, and call that from `AddGame`.
3. Inject it into `HostedService` and call its `Initialise` from `StartAsync`, after anything it reads.

`ChatFormatManager` and the archive's index have this shape. Older global managers derive `Singleton<T>` and register with `AddSingletonLegacy` so `.Instance` keeps working.

## The wire

### Handle what the client sends

Add `Source/NexusForever.WorldServer/Network/Message/Handler/<Feature>/<Message>Handler.cs`, implementing `IMessageHandler<IWorldSession, TMessage>`. Keep it thin: hand the work to the manager on `session.Player`.

Throwing `InvalidPacketValueException` disconnects the client. For a value that's merely stale, such as an id the tables don't have, log it and return instead.

### Send what changed

Send an update from the manager whenever its state changes, and the whole state from `SendInitialPackets` after every world entry. Some client panels discard their state on a world change, so send everything again each time, not only at login.

## Optional: a GM command

1. A new value in `Source/NexusForever.Game.Static/RBAC/Permission.cs`, explicitly numbered.
2. **A row for it in the auth database:** `HasData` in `Source/NexusForever.Database.Auth/AuthContext.cs`, plus an auth migration. `Migrations/20230917125110_EntityThreatPermissions.cs` is the template. *Silent if missing:* the command answers "Unable to invoke command" for everyone.
3. A category in `Source/NexusForever.WorldServer/Command/Handler/<Thing>CommandCategory.cs`, with `[Command]` on the class and each method, and `[CommandTarget(typeof(IPlayer))]` if it acts on a character.

## Check it

Run [Verifying a feature](Verifying-a-feature). It catches the silent steps:

- **Missing include:** the feature is empty after a relog, though the rows are in the database.
- **Missing initialise:** the feature is empty from the start, and the first change throws.
- **Missing save:** the rows never appear.
- **Missing send:** the database is right, but the client shows nothing after a world change.
- **Missing permission row:** the command is refused even from the web console.

Then follow [Taking a change upstream](Taking-a-change-upstream) for the branch and the pull request, and [Contributing code style](Contributing-code-style) for how the code should look.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A null reference on first use of a table | No `[GameData]` on its property | Add the attribute |
| Start-up stops on a table layout error, in Debug | The row model doesn't match the file | Fix the model's field order or types |
| `Received unknown packet` in the world log | No model registered for the opcode | Add the model with `[Message]` |
| `Received unhandled packet` | A model, but no handler | Add the handler |
| `Failed to read entire contents of packet` | The model reads fewer bits than the client sent | Check the field widths |
| Every save rewrites every row | The save mask isn't reset after loading | Reset it at the end of the database constructor |
| `dotnet ef` can't connect | The design-time factory needs a live MySQL | Point the world server's config at the running container |
| Login fails resolving `Player` | The manager isn't registered | Register it with `AddTransient` |

## Quick reference

| Step | File | Silent if missing |
|---|---|---|
| **Opcode** | `Network/Message/GameMessageOpcode.cs` | |
| **Message model** | `Network.World/Message/Model/<Feature>/` | |
| **`[GameData]`** | `GameTable/GameTableManager.cs` | Until first use |
| **Enums** | `Game.Static/<Feature>/` | |
| **Saved model and table** | `Database.Character/Model/`, `CharacterContext.cs` | |
| **Migration** | `Database.Character/Migrations/` | |
| **Include** | `Database.Character/CharacterDatabase.cs` | Yes |
| **Interfaces** | `Game.Abstract/Entity/`, `IPlayer.cs` | |
| **Manager and items** | `Game/Entity/` | |
| **Manager registration** | `Game/Entity/ServiceCollectionExtentions.cs` | |
| **Five player edits** | `Game/Entity/Player.cs` | Initialise, save and send |
| **Global index** | `Game/<Feature>/`, `AddGame`, `HostedService.cs` | |
| **Handlers** | `WorldServer/Network/Message/Handler/<Feature>/` | |
| **Permission and its row** | `Game.Static/RBAC/Permission.cs`, `Database.Auth/AuthContext.cs` | The row |
| **Command** | `WorldServer/Command/Handler/` | |

Project paths are under `Source/NexusForever.`.
