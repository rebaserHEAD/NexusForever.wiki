The world server serves a small command console at `http://localhost:5000/console.html`. It takes the same commands as in-game chat, without the `!` in front, and it's the quickest way to drive a server without a client in the loop.

> **Important:** The console asks for no login, and every command it runs has every permission. Keep port 5000 on localhost. Under the Aspire host it already is; see [Running it locally](Running-it-locally#keep-it-on-your-machine).

## Using the page

The page connects by itself when it loads. Type a command in the command box and press Enter. Replies land in the log above it, marked `info` for normal output and `error` when the command failed.

Start with `help`. It lists the command categories, and `help <category>` shows what's inside one.

> **Note:** Most commands answer nothing when they succeed. Silence after a command is the normal result, and the proof of what it did is in the world server log, the database or the game.

## Running a command as a character

On `stable`, the console takes a character name alongside the command (upstream [PR #589](https://github.com/NexusForever/NexusForever/pull/589)). Put the name of an online character in the **Character** box, and the command runs as if that character had typed it in chat.

Most of the useful commands need this. A whole category acts on a character when it's built around one: achievement, character, door, entitlement, entity, guild, house, item, map, movement, path, pet, quest, RBAC, reputation, story, teleport, title, and the generic unlocks. Leave the box empty, or name a character who isn't online, and those commands answer "Invalid target for this command!".

A few details that save a round trip:

- **The name is matched without regard to case.**
- **The name is resolved when the command runs, not when you send it.** Commands queue up and run on the world thread, so a character who logs out in between gets you the same invalid target error.
- **Names with a space are fine in the Character box.** A command's own parameters are split on single spaces, so a name with a space can't go there.

### Examples

With an online character, here called `Test Subject`, in the Character box:

| Command | What it does |
|---|---|
| `achievement grant 1385` | Grants achievement 1385, as if it had been earned |
| `quest add 3165` | Adds quest 3165 to the character |
| `quest achieve 3165` | Completes every objective, so the quest is ready to hand in |
| `teleport name <zone name>` | Moves the character to a zone, found by name |
| `teleport location <id>` | Moves the character to a `WorldLocation2` entry |

And without a character:

| Command | What it does |
|---|---|
| `account create <email> <password> Administrator` | Creates an account. Give it a role, or it can't use commands in chat |

## Sending commands from a script

The page is a thin client over a WebSocket at `ws://localhost:5000/ws/commands`, and anything that speaks WebSocket can drive it. Each message is one JSON object:

```json
{ "message": "achievement grant 1385", "character": "Test Subject" }
```

`character` is optional; leave it out for commands that don't act on a character. Replies come back one JSON object each:

```json
{ "text": "Invalid target for this command!", "type": "error" }
```

`type` is `info` or `error`.

A minimal sender in PowerShell:

```powershell
$none   = [System.Threading.CancellationToken]::None
$socket = [System.Net.WebSockets.ClientWebSocket]::new()
$socket.ConnectAsync([Uri]'ws://localhost:5000/ws/commands', $none).Wait()

$json  = @{ message = 'achievement grant 1385'; character = 'Test Subject' } | ConvertTo-Json -Compress
$bytes = [System.Text.Encoding]::UTF8.GetBytes($json)
$socket.SendAsync([ArraySegment[byte]]::new($bytes), 'Text', $true, $none).Wait()

# the server's read loop only ends on a close frame
$socket.CloseOutputAsync('NormalClosure', 'done', $none).Wait()
$socket.Dispose()
```

To read replies, keep a `ReceiveAsync` going on the same socket before you close it. A command still runs if you close straight away; its reply just has nowhere to go.

## Where it lives

| Piece | Location |
|---|---|
| The page | `Source/NexusForever.WorldServer/wwwroot/console.html` |
| The socket endpoint | `Source/NexusForever.WorldServer/Web/Middleware/WebSocketController.cs` |
| How a console command finds its character | `Source/NexusForever.WorldServer/Command/Context/WebSocketCommandContext.cs` |

Every console command runs with the permissions of the `WebSocket` role. The role is seeded to hold every permission it isn't explicitly denied, and a fresh database denies it none.
