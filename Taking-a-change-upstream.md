![guide, committed](https://img.shields.io/badge/guide-committed-2ea44f) ![verified 2026-10-14](https://img.shields.io/badge/verified-2026--10--14-6e7781) [![stable a4e75b18](https://img.shields.io/badge/stable-a4e75b18-6e7781)](https://github.com/rebaserHEAD/NexusForever/commit/a4e75b18)

This guide takes one change from a fresh branch to an open pull request against upstream, by way of `stable`. Why the branches are laid out this way is on [Branches and workflow](Branches-and-workflow).

## Before you start

### What you'll have

The change on its own branch, merged into `stable` so you can play on it, and a pull request open against upstream's `game_rework`.

### Set up two working trees

Do this once. From your clone:

```powershell
git worktree add ..\NexusForever.stable stable
```

Run the server from the `stable` worktree and develop in the main one, so a build never fights the running server's locked files.

## Build the change

### Cut a branch

Cut it from `game_rework`, or from the branch your change depends on:

```powershell
git switch game_rework
git switch -c <change-name>
```

Name it after the change, in lowercase words with hyphens: `archive-packet-ids`, `base-entitlements`. Keep it to one concern. If you find a second one while you work, give it its own branch.

### Write it upstream's way

Upstream's [contributing rules](https://www.emulator.ws/getting-started/contributing) apply to anything that might go upstream. The ones that come up most:

- **British English** in identifiers, comments and commit messages: `Initialise`, `customisation`, `neighbourhood`.
- **CRLF line endings,** Allman braces, and no braces around a single-line body. The [code style page](https://www.emulator.ws/getting-started/contributing/code-style) has the rest.
- **A `/// <summary>` on every public method,** interface members included.
- **Tables in `snake_case`, columns in `lowerCamel`,** and schema changes as EF Core code-first migrations.
- **No tests and no Docker files.** Upstream has no test project and hasn't settled whether it wants one, and Aspire is its supported way to run the stack.

Code we add follows that formatting, and uses current C# where it makes the code clearer: collection expressions, pattern matching, frozen collections for tables built once at start-up. Leave the style of code you only touch as it is.

Commit messages are past-tense sentences with a full stop: "Corrected the Galactic Archive article id to 14 bits."

### Check it in game

Build it, run it, and see it work, following [Verifying a feature](Verifying-a-feature).

> [!IMPORTANT]
> A change that only compiles isn't ready for `stable`.

## Ship it

### Merge it into stable

```powershell
git switch stable
git merge --no-ff <change-name>
git push origin stable
```

If you use the second worktree, run this there.

### Open the pull request

1. Push the branch: `git push -u origin <change-name>`.
2. Open a pull request from `rebaserHEAD:<change-name>` against `NexusForever:game_rework`. Combat, AI and instance work targets `expedition-evil-from-the-ether` instead.
3. Write the body as a few plain paragraphs: what it does, anything it builds on ("Builds on #587"), and what was tested and what wasn't.

### After review

Put review fixes on the branch as new commits, push them, and merge the branch into `stable` again.

> [!WARNING]
> Don't rebase or force-push a branch with an open pull request.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The build fails with locked files | The stack is running from the tree you're building | Build in the other worktree, or stop the stack |
| Your pull request shows another change's commits | It's cut from a branch whose pull request hasn't merged yet | Expected; say "Builds on #N" in the body |
| A merge into `stable` conflicts on a migration | Upstream added one beside ours | See [Syncing with upstream](Syncing-with-upstream#when-a-migration-clashes) |
