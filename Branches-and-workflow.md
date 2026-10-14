The fork keeps two lines running side by side: a clean one for upstream, and one you can play on. Every change starts from upstream's `game_rework` on its own branch. Once it has been seen working in game, it goes two places: into `stable`, and upstream as a pull request.

## Remotes

| Remote | Repository |
|---|---|
| `origin` | [`rebaserHEAD/NexusForever`](https://github.com/rebaserHEAD/NexusForever), this fork |
| `upstream` | [`NexusForever/NexusForever`](https://github.com/NexusForever/NexusForever) |

Work in progress stays on the machine it's being written on. A branch gets pushed to `origin` when it becomes a pull request or has to reach another machine. `stable` is pushed as work lands on it.

## Branches

| Branch | What it holds | Goes upstream |
|---|---|---|
| `game_rework` | Upstream's development branch, unchanged | It is upstream |
| One per change, for example `archive-packet-ids` | A single change: the unit of a pull request | Yes |
| `local-*`, for example `local-loopback` | Local hardening and tooling | Never |
| `stable` | `game_rework` plus every change that has been checked in game | Never |

Three rules keep it working:

- **Nothing is committed to `game_rework`.** It only moves when upstream does.
- **A change that needs another one is cut from it,** and its pull request says so. `galactic-archive` sits on `archive-packet-ids`, for example.
- **`stable` only takes merges.** Each one is made with `--no-ff`, so a change stays visible as one unit, and `stable` is never rebased, reset or force-pushed.

```mermaid
flowchart LR
    UP["upstream/game_rework"] -->|fetch, fast-forward| GR["game_rework"]
    GR -->|cut| CH["change branch"]
    CH -->|seen working in game, merge --no-ff| ST["stable"]
    CH -->|pull request| UP
    GR -->|merge| ST
```

## How a change becomes a pull request

1. Cut a branch from `game_rework`, or from the branch it depends on.
2. Build it, run it, and see it work in game. [How we verify a feature](How-we-verify-a-feature) covers what that means here.
3. Merge it into `stable` with `--no-ff` and push `stable`.
4. Push the branch to `origin` and open a pull request against upstream's `game_rework`.

The branch stays as it is while the pull request is open. Review fixes go on as new commits on top.

## Keeping up with upstream

```powershell
git fetch upstream
git switch game_rework
git merge --ff-only upstream/game_rework
git push origin game_rework

git switch stable
git merge game_rework
git push origin stable
```

Turn on `rerere` (`git config rerere.enabled true`) so a conflict you resolve once stays resolved on the next merge. When upstream merges one of our pull requests, it reaches `stable` through that same merge. An identical change merges cleanly, and if the maintainer reworked it, theirs wins.

> **Note:** If an upstream merge brings in a database migration that clashes with one of ours, reset the local database rather than repairing its migration history. A local test database holds nothing worth keeping. [Running it locally](Running-it-locally#stopping) has the reset.

## Two working trees

Run the server from a second worktree that holds `stable`:

```powershell
git worktree add ..\NexusForever.stable stable
```

The running servers lock their own binaries, so a build in the tree the stack runs from fails until you stop it. With `stable` in its own worktree, you can build a feature branch while you play. Only one stack runs at a time, though: the ports are fixed and there's one database volume.

## Writing for upstream

Anything that might go upstream follows upstream's [contributing rules](https://www.emulator.ws/getting-started/contributing). The ones that come up most:

- **British English,** in identifiers, comments and commit messages: `Initialise`, `customisation`, `neighbourhood`.
- **CRLF line endings,** Allman braces, and no braces around a single-line body. See the [code style page](https://www.emulator.ws/getting-started/contributing/code-style) for the rest.
- **A `/// <summary>` on every public method,** interface members included.
- **Tables in `snake_case`, columns in `lowerCamel`,** and schema changes as EF Core code-first migrations.
- **One concern per pull request,** against `game_rework`. Combat, AI and instance work goes to `expedition-evil-from-the-ether` instead.
- **Commit messages** are past-tense sentences with a full stop: "Corrected the Galactic Archive article id to 14 bits."
- **No tests and no Docker files.** Upstream has no test project and hasn't settled whether it wants one. Aspire is the supported way to run the stack.

Code we add follows upstream's formatting on the surface, and uses current C# where it makes the code clearer: collection expressions, pattern matching, frozen collections for tables built once at start-up. Code a change only touches keeps its existing style.
