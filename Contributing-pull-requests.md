![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-14](https://img.shields.io/badge/verified-2026--10--14-6e7781) [![game_rework f9bb26ef](https://img.shields.io/badge/game__rework-f9bb26ef-6e7781)](https://github.com/rebaserHEAD/NexusForever/commit/f9bb26ef)

How a pull request to upstream is shaped, reviewed and merged, measured from the pull requests merged into `game_rework` since 2024. Taking one of ours from a branch to an open pull request is [Taking a change upstream](Taking-a-change-upstream); why upstream works this way is on [Contributing](Contributing).

## Before the pull request

### Where it goes

| Change | Target |
|---|---|
| **Most changes** | `NexusForever/NexusForever`, branch `game_rework` |
| **Combat, AI and instances** | `expedition-evil-from-the-ether` ([#567](https://github.com/NexusForever/NexusForever/pull/567)) |
| **A standalone tool** | `NexusForever/NexusForever.Tools` ([#564](https://github.com/NexusForever/NexusForever/pull/564)) |
| **Something upstream is already reworking** | Ask on Discord first. Outside fixes there tend to be closed and redone ([#574](https://github.com/NexusForever/NexusForever/pull/574)) |

Which upstream branch holds what is on [Upstream branches](Upstream-branches).

### Scope

- **One concern per pull request.** Reviewers ask for unrelated renames and namespace moves to go in their own ([#501](https://github.com/NexusForever/NexusForever/pull/501)).
- **Messages and behaviour apart.** A message family lands as "<Area> messages": models, opcodes and enums, and no handlers. The behaviour that uses them comes in a later pull request.
- **Small.** Outside the message families, most pull requests change fewer than 100 lines.

### Decide first

A design question goes to the project [Discord](https://discord.gg/8wT3GEQ) before it goes in a pull request. Threads then report the decision ("as discussed on Discord").

## The branch

### Build and run it

Nothing runs on a pull request: there's no CI. Build it in Debug, which checks the game table layouts at start-up, and run it in game. The maintainer tests by playing too, and says so when they couldn't.

### Commits

The maintainer's own commits are past-tense sentences with a full stop, with any further points as `- ` lines straight underneath:

```text
Moved Who search functionality to Character server.
- Added a new query database to reduce the need to query the character database during who and player info queries.
```

Contributors' commit messages vary, and nobody asks them to change. But a squash copies every commit headline into the landed commit's body, so keep the headlines clean or keep to one commit.

### Migrations

If the change alters a schema, include its migration. Pull requests have landed without one, with the maintainer generating it on the branch, but a correct one saves the round trip. How to generate one is in [Adding a player feature](Adding-a-player-feature#generate-the-migration).

### Packages

Leave `Source/Directory.Packages.props` and package references to the maintainer. Before reaching for a library, check whether the server already has what you need: a pull request adding pet renaming was pointed at the built-in `TextFilterManager` for checking names ([#454](https://github.com/NexusForever/NexusForever/pull/454)).

## The pull request

### Title

Most pull requests land as a squash under GitHub's default subject, `<title> (#N)`, so the title becomes the line in `game_rework`'s history. Write it the way it should read there.

| Form | Example | Use |
|---|---|---|
| **A plain phrase** | "Housing messages" | Most since 2025 |
| **`Area: summary`** | "Network: close the socket even when shutdown fails" | Also common |
| **`[Area/Sub] summary`** | | An older form; avoid |

### Body

A few short paragraphs or a bulleted list: what it does, what it builds on ("Builds on #587"), and what was tested and what wasn't. There's no template and headings aren't expected. A message family's body is often just a list of what was added, renamed or moved.

### Evidence

A claim about how the client behaves needs something a reviewer can check: the client's own UI script by name, a game table and what it holds, or a capture. Reviewers challenge logic that doesn't look like the client's ("I would be surprised if this is the logic the client used", [#583](https://github.com/NexusForever/NexusForever/pull/583)), and the answer that settled it named the script. State what the client does and where to see it, rather than pasting its code.

### Settings

- **Leave "Allow edits by maintainers" ticked.** The maintainer pushes fixes to contributors' branches.
- **Not ready yet:** a `[WIP]` prefix on the title is the usual signal. The maintainer drops it when it's ready to merge.
- **No labels,** and closing links to issues are rare.

## Review

### Who reviews

The maintainer is the only one who merges and the only formal reviewer. Regular contributors comment, and their comments carry weight.

### What gets asked

| Area | What reviewers ask for | Example |
|---|---|---|
| **Client message properties** | `private set` | "To keep things consistent, client message properties should be private set." [#491](https://github.com/NexusForever/NexusForever/pull/491) |
| **Bit widths** | `ReadEnum` and `WriteEnum`, with the width | [#493](https://github.com/NexusForever/NexusForever/pull/493) |
| **Collections** | `= []` | [#493](https://github.com/NexusForever/NexusForever/pull/493) |
| **Spelling** | British | "British English for consistency." [#525](https://github.com/NexusForever/NexusForever/pull/525) |
| **Namespaces** | The folder path | "Seems namespace doesn't match the file location." [#495](https://github.com/NexusForever/NexusForever/pull/495) |
| **Names** | Area first, consistent across a family | "To keep things consistent, would calling this ServerPetClearFlair be better?" [#516](https://github.com/NexusForever/NexusForever/pull/516) |
| **Names from the client** | The client's own, where it has one | "where possible it should match the client if we have it" [#496](https://github.com/NexusForever/NexusForever/pull/496) |
| **Layering and reuse** | Existing extensions and managers over new ones | `ToNetwork()` [#504](https://github.com/NexusForever/NexusForever/pull/504), `TextFilterManager` [#454](https://github.com/NexusForever/NexusForever/pull/454) |
| **Behaviour** | Nothing existing broken, failures handled | "This breaks Player::SendSystemMessage" [#523](https://github.com/NexusForever/NexusForever/pull/523), "What would happen if the teleport failed?" [#581](https://github.com/NexusForever/NexusForever/pull/581) |
| **Client fidelity** | Logic the client would use, with evidence | [#583](https://github.com/NexusForever/NexusForever/pull/583) |
| **Scope** | Unrelated changes in their own pull request | [#501](https://github.com/NexusForever/NexusForever/pull/501) |

### Who fixes what

Style misses often get fixed by the maintainer on your branch, and so do missing migrations. Expect renames too, so the expedition branch can merge back cleanly. Questions about behaviour, fidelity and layering wait for you.

Upstream doesn't mind whether a branch catches up by merging `game_rework` in or by rebasing, and the maintainer does both on contributors' branches. Our own rule is stricter ([Contributing](Contributing#branch-rules)).

### What gets refused

| Kind | What happens | Example |
|---|---|---|
| **Tests** | Removed before the merge. Whether upstream wants tests is an open question, not a settled one | [#571](https://github.com/NexusForever/NexusForever/pull/571) |
| **Docker or compose files** | Closed. Aspire is the supported way to run the stack | [#560](https://github.com/NexusForever/NexusForever/pull/560) |
| **A pull request with no changes** | Closed, with a request to resubmit | [#555](https://github.com/NexusForever/NexusForever/pull/555) |
| **Work already done on another branch** | Closed and pointed there | [#567](https://github.com/NexusForever/NexusForever/pull/567) |
| **A fix to something being reworked** | Closed and redone the maintainer's way | [#574](https://github.com/NexusForever/NexusForever/pull/574) |

## Landing

### How it merges

| Pull request | Lands as |
|---|---|
| **Several commits** | A squash: `<title> (#N)`, with each commit's headline as a `* ` line in the body |
| **One commit** | Usually a merge commit, "Merge pull request #N from `<user>/<branch>`" |

Authorship stays with the contributor. When the maintainer has pushed to the branch, GitHub adds them as a co-author.

### When

Merges come in bursts. Half of the pull requests merged since 2024 waited under two weeks; some waited more than a year.

### When work is redone

When the maintainer reimplements a contributor's pull request in the current architecture, the original is closed, and the new commit names the pull request it's based on.

## Bug reports

Upstream takes bugs as GitHub issues with **`[Bug]`** in the title, and only for features that exist: something not built yet isn't a bug. The template, from the [bug submission page](https://www.emulator.ws/getting-started/contributing/bug-submission):

| Field | What goes in it |
|---|---|
| **Title** | A short summary with a category: UI, Faction, World, Housing |
| **Date** | When you saw it |
| **Description** | Everything relevant |
| **Occurrence** | Once, sometimes or always |
| **OS** | Your operating system |
| **Branch/Commit** | What you ran. The template still says `master` or `develop`; give `game_rework` and the commit |
| **STR** | Steps to reproduce |
| **Observed** | What happened |
| **Expected** | What should have happened |

Screenshots are welcome.

## Where the code lives

| Piece | Path |
|---|---|
| **Package versions** | `Source/Directory.Packages.props` |
| **Migrations** | `Source/NexusForever.Database.<Name>/Migrations/` |
| **Line-ending rule** | `.gitattributes` |
| **Upstream's written rules** | [Contributing](https://www.emulator.ws/getting-started/contributing), [bug submission](https://www.emulator.ws/getting-started/contributing/bug-submission) |
