**Status:** committed\
**Verified:** 2026-10-14 against every page on this wiki\
**Scope:** every page on this wiki.

This page is the contract for writing here, so nobody has to second-guess how a page should be written, formatted or placed. Every page answers two questions before its first sentence: what **kind** of page it is, and how much you should **trust** it.

## The two frameworks

This wiki holds two different things: documentation of what exists on `stable`, and thinking about what we intend to build. They need different rules, so we borrow one framework for each.

**[Diátaxis](https://diataxis.fr/) decides what kind of page you're writing.** It splits documentation on two axes, action versus cognition and acquisition versus application, and argues that the four quarters cover everything documentation can be. Its core claim is that mixing modes on one page degrades all of them, because each mode serves a reader in a different state. We use it for everything that describes something that exists.

**[The RFD process](https://rfd.shared.oxide.computer/rfd/0001) decides how much a page can be trusted.** Oxide's take on Rust RFCs and [architecture decision records](https://adr.github.io/madr/) attaches an explicit state to each document, from a rough idea through to built. It exists because a written design reads as authoritative whether or not anyone agreed to it or built it. We use its state ladder for everything that describes intent.

Diátaxis has no slot for a design, because a design isn't documentation of a product; it's a record of a decision. That gap is where the RFD half lives. Kind governs a page's shape, and status governs its authority.

## Page kinds

Five kinds. Every page is exactly one of them.

| Kind | Answers | Reader is | Voice | Example |
|---|---|---|---|---|
| **Guide** | "How do I...?" | at work, doing | "you", imperative | [Running it locally](Running-it-locally) |
| **Reference** | "What is...?" | at work, checking a fact | neutral, declarative | [Web console](Web-console) |
| **Explanation** | "Why...?" | away from the keyboard | discursive, may hold opinion | [Galactic Archive](Galactic-Archive) |
| **Design** | "What should we build?" | deciding | "we", argued | [Roadmap](Roadmap) |
| **Index** | "Where is...?" | navigating | terse | [Home](Home), this page |

### Guide

A guide takes a reader who already knows what they want and walks them to it. It's a sequence of actions, not a tour of the machinery.

- Title it after the goal, as a gerund: "Running it locally", "Verifying a feature".
- Steps go in the order the reader performs them, including the waiting.
- Handle real conditions with conditional imperatives: "If the client opens the launcher, check the file times in `Patch\`."
- Don't teach and don't enumerate. If a step needs a fact, state it and link the reference page that owns it.
- A guide may hold opinions about practice ("keep the Debug build while you work"), because operating advice is the product.

### Reference

Reference describes the machinery. It's led by the thing it documents, not by what a reader wants to do.

- **Its structure mirrors the system's structure.** One H2 per component or phase, in the order the code runs them. If the code is reorganized, the page is reorganized.
- It's austere. State the fact, not the reason and not the recipe, and link out for both.
- Tables are the default shape for anything enumerable: fields, opcodes, flags, ports.
- **Every reference page ends with a "Where the code lives" table:** piece and path, paths in backticks and repo-relative.
- No instructions. If you find yourself writing "you should", you're writing a guide.

### Explanation

Explanation is the only kind that may argue. It carries the why: constraints, alternatives, and how the pieces hook together.

- Title it as a topic, not a task. The implicit framing is "about X".
- Connections between parts of the server belong here, and so does vocabulary.
- It may hold opinion and name what was rejected, as long as it describes something that exists.
- Keep its boundary honest. The moment it starts listing fields, that content belongs on a reference page.

### Design

A design page is a proposal, a decision, or a record of one. It's the only kind allowed to describe something that doesn't exist.

- **If it isn't built, it's a Design page.** That rule settles most placement doubt.
- Title it after the system plus "Design". [Roadmap](Roadmap) is the one exception: it's the design for what comes next as a whole.
- It states decisions as locked or open, and records what was rejected **with the reason or measurement that killed it**. Negative results stop the next person spending a week re-deriving them.
- It carries a status from the ladder below, and it's expected to move.

### Index

[Home](Home) and this page. An index holds pointers and the rules for reading them, and no content that could go stale on its own.

A **tombstone** is a special index page: a renamed page reduced to one sentence pointing at its replacement. Tombstones are never deleted, because outside links still point at them, and never listed on Home.

### Tutorials, deliberately absent

Diátaxis's fourth mode, the learning-by-doing lesson, isn't used here. Readers arrive with a goal: run a server, add a feature, check a change. The closest thing, [Running it locally](Running-it-locally), is a guide. If the wiki ever sets out to teach the codebase from nothing, that's a tutorial, and this page gets a section for it first.

## Choosing a kind

Diátaxis's compass, applied to a paragraph or to a whole page:

| | **Practical**: steps, doing | **Theoretical**: facts, thinking |
|---|---|---|
| **At work**: applying a skill | Guide | Reference |
| **At study**: acquiring a skill | (tutorial, not used) | Explanation |

Then one more question, which sits outside the compass: **is it on `stable`?** If not, it's a Design page wherever the compass points.

If a draft resists the compass, it's almost always two pages. Split it. A shipped feature usually ends up as an Explanation hub carrying the why, the vocabulary and how the pieces hook together, plus one Reference page per moving part, plus the Design page it grew out of if it had one. None of them restates another. [Galactic Archive](Galactic-Archive) and [Galactic Archive messages and storage](Galactic-Archive-messages-and-storage) are the pattern.

## Status

Seven values, borrowed from the RFD process.

| Status | Meaning | What a reader should do |
|---|---|---|
| `ideation` | A topic and a paragraph. No design yet | Read it as a prompt, not a plan |
| `discussion` | Actively being shaped | Expect it to change under you, and argue with it |
| `published` | Agreed direction, not built | Build to it, but nothing on `stable` matches it yet |
| `committed` | Describes what's on `stable` | Trust it, subject to its verification stamp |
| `parked` | Designed or partly built, then stopped | Check why before restarting it |
| `abandoned` | Deliberately not doing this | Read the reasoning before proposing it again |
| `superseded` | Replaced by another page | Follow the banner |

Which kinds may carry which:

| Kind | Allowed statuses |
|---|---|
| Guide, Reference, Explanation, Index | `committed`, `superseded` |
| Design | all seven |

Guides, reference and explanation describe reality, so they're either current or replaced. There's no third option: a stale one is a bug to fix, not a state to record.

## The header block

The first lines of every page, before the opening paragraph, in this order:

```
**Status:** committed\
**Verified:** 2026-10-14 against `stable` @ `a4e75b18`\
**Scope:** the archive from the unlock rules to the saved rows. Path missions are out of scope.\
**Supersedes:** [Page title](Page-file-name)
```

End every line but the last with a backslash, so the wiki renders them as separate lines.

| Field | Required on | Content |
|---|---|---|
| `Status` | every page | One value from the ladder, lowercase, no decoration |
| `Verified` | every page stating a number, path or behaviour | An ISO date and what it was checked against |
| `Scope` | Design pages, and any page whose boundary isn't obvious from its title | One sentence, including what's explicitly out |
| `Supersedes` / `Superseded by` | any page in a supersession pair | A wiki link, in both directions |

Then a blank line, then the opening paragraph, then any banner. A **banner** is a blockquote directly under the opening paragraph, used only for direction and supersession, and it opens with a bold sentence:

```
> **Read this page for direction.** [Page title](Page-file-name) describes what's on `stable` today.
```

## Verification

Every factual claim on this wiki is checkable, and the stamp says how to check it.

- A page stating numbers carries `**Verified:** <ISO date> against <ref>`, where the ref is a branch and commit, an upstream pull request, or a named run. "`stable` @ `a4e75b18`" and "the archive run of 2026-10-13" are valid refs. "The code" isn't.
- **Numbers come from the source:** the code on `stable`, the game tables, or a run on a local server. Never from a note, and never from memory of a note.
- When you can't verify a claim, keep it and label it: "read from the code, not run", "unverified". A labelled guess is useful. An unlabelled one is a trap.
- Re-stamp a page whenever you touch what it describes. Treat a stamp older than six months as unverified until someone checks again.
- Design pages carry a **Verification status** section on top of the stamp: which claims were measured, which were reasoned, and which are still open.

## Placement

Where a thing goes, in the order the questions should be asked.

| The thing you have | Where it goes |
|---|---|
| How to operate something that exists | Guide |
| Fields, opcodes, flags, paths of something that exists | Reference |
| Why something that exists is shaped the way it is | Explanation |
| Anything not built yet, including a rejected proposal | Design |
| A work item with an owner and a state | A pull request or an issue, not this wiki |
| A pull request's description | The pull request |

**Pull requests track work. The wiki tracks understanding.** A page links to the pull request that changed it and doesn't restate its state, beyond whether it's open, because that copy goes stale.

### What doesn't belong here

- Changelogs, session notes, scratch files and tool output. If a page would be read once and never again, it isn't a wiki page.
- Credentials, server addresses, and personal details: real names, email addresses, machine names, local paths. Examples use placeholders (`<client folder>`) and obviously made-up characters.
- The client's own material: dumps of its game tables, long excerpts of its scripts, and anything showing how its code was read, such as addresses or decompiled code. A fact learned from the client is stated as a fact ("the article id is 14 bits"). Naming a client script or table is fine.

## Page skeletons

Required sections per kind. Add more freely; don't drop these.

**Guide**

1. Header block, opening paragraph.
2. What you'll have at the end.
3. How it works, briefly, only as far as the reader needs to operate it.
4. The procedure, in performance order, one H2 per phase.
5. Troubleshooting.
6. A quick reference table, where one helps.

**Reference**

1. Header block, opening paragraph.
2. One H2 per component or phase, in code order.
3. Tables for every enumerable set.
4. Known edges, if the machinery has them.
5. Where the code lives.

**Explanation**

1. Header block, opening paragraph.
2. The shape of the machine, and how the pieces hook together.
3. Vocabulary, if the system introduces terms.
4. The knobs, at a level that survives a refactor.
5. Where the code lives, or the page family it indexes.

**Design**

1. Header block, opening paragraph, and a banner if superseding or superseded.
2. The whole idea, compressed. If it doesn't fit in three sentences, the design isn't ready.
3. Why, including what's wrong with what we have.
4. The decisions, marked locked or open.
5. Rejected, with the reason or measurement that killed each one.
6. Verification status.
7. Open questions.
8. Upstream surface: what it touches that we don't own, and what the next upstream merge will fight.

## House style

### File names

The file name is the page title, with hyphens for spaces. Use sentence case: capitalize the first word and proper nouns only, and keep identifiers as they're spelled in the code: `Running-it-locally`, `Galactic-Archive`.

- **ASCII only, and never a colon.** A colon can't exist in a Windows file name, so one page named with it makes the whole wiki impossible to clone on Windows.
- A subpage carries its parent as a prefix: `Galactic-Archive-messages-and-storage`.
- No dates, no numbers, and no underscores outside `_Sidebar`.

### Headings

- **No H1.** The wiki already renders the file name as the title.
- H2 for sections, H3 for subsections. **Never H4.** If you need one, split the page.
- Sentence case: "Where the code lives", not "Where The Code Lives".
- One concept per heading. No numbered headings; ordered procedures use a numbered list under a heading.
- A heading that needs a separator uses a colon, never a dash.

### The opening paragraph

One to three sentences between the header block and the first H2. It says what the page covers and, if it isn't obvious, who it's for. Never a heading called "Introduction" or "Overview".

### Callouts

Exactly two kinds:

```
> **Note:** most commands answer nothing when they succeed.
> **Important:** keep port 5000 on localhost.
```

`Note` is for something true and surprising. `Important` is for something that breaks if you get it wrong. Roughly one per H2 at most. If a section needs three, it's under-written, and the content belongs in prose or a table.

### Tables

The default shape for three or more parallel items.

- Always a header row, `|---|` separators, no alignment colons.
- Cells are fragments, not paragraphs.
- Bold the key column only when the table is a lookup and the key is what the reader scans for.

### Code, paths and identifiers

- Backtick every path, type, member, opcode, config key, command and table name.
- Paths are repo-relative from the repository root: `Source/NexusForever.Game/Entity/GalacticArchiveManager.cs`.
- Fenced blocks get a language tag. Keep them short: a fenced block is an illustration, not an appendix.
- Never paste a whole file. Cite the path and quote the lines that matter.

### Links

- Internal links use the page file name, with no extension and no URL: `[Running it locally](Running-it-locally)`.
- Link text is the page's real title or a natural noun phrase. Never "here", never "this page", never a bare URL.
- Link on the first mention in a section, not every mention.
- External links use the full `https` URL, and only for sources, upstream repositories, pull requests and specifications.

### Numbers and units

- A space between value and unit: `2.3 GB`, `15 seconds`.
- Thousands separators from four digits up: `22,182`.
- Bit patterns in hex with a `0x` prefix, in backticks: `0x80000003`.
- Dates in ISO form, `YYYY-MM-DD`, everywhere. Never "last Tuesday".

### Spelling and voice

- **Canadian spelling in prose:** behaviour, colour, centre, licence as a noun. Identifiers stay exactly as the code spells them, which is British: `Initialise`, `CustomisationManager`.
- **No em dashes.** Use a comma, a colon, parentheses or two sentences, in headings too.
- Short paragraphs, two to four sentences. A paragraph that runs past six lines is hiding a list.
- Guides use "you". Reference is impersonal. Explanation and Design use "we" for choices we made.
- Direct verbs, and the mechanism rather than the adjective: "the client wipes its archive on every world change" beats "the client is unreliable".
- No marketing, no filler openers, no decorative emoji.

### Diagrams

Mermaid renders on the wiki. Use a diagram when the topology is genuinely a graph and prose would need three paragraphs to say it.

- One per page, unless the page is about a pipeline.
- `flowchart LR` or `TD` for signal paths, `sequenceDiagram` for a protocol exchange.
- Keep node labels to about five words. A diagram that needs sentences in its boxes is a table.

### Images

Commit them under `images/` and reference them relatively, named `<page-file-name>-<subject>.png`. A screenshot needs a one-line caption saying what to look at.

## Lifecycle

### Creating a page

1. Pick the kind with the compass, then ask whether it's on `stable`.
2. Pick the status.
3. Write the header block first, including the ref you're about to verify against.
4. Follow the skeleton for that kind.
5. Add it to [Home](Home) under its kind with a one-line hook, and to the sidebar.

### Shipping a design

When the code lands on `stable`, the truth moves off the design page and onto Reference and Explanation pages. Then either the design still describes what shipped, so mark it `committed` and point it at the reference set, or it drifted, so mark it `superseded` by the pages that now describe reality.

**A shipped design is never left at `published`.** That's how a wiki starts lying about what the server does.

### Superseding and renaming

1. Add a banner to the old page and set its status to `superseded`.
2. Add `Supersedes` to the new page and `Superseded by` to the old one.
3. On a rename, reduce the old page to a one-sentence tombstone pointing at the new name, and take it off Home. Don't delete it.

### Re-verification

When a change touches something a page describes, re-stamp that page in the same piece of work. Wiki edits aren't a separate task from the work; they're part of it.

## Home is the index

[Home](Home) lists every live page exactly once, grouped by kind, each with a one-line hook. Tombstones aren't listed. A page that isn't on Home doesn't exist as far as a reader is concerned, so adding the link is part of creating the page. The sidebar carries the same list.

## Commits

Past-tense sentences with a full stop, the same as upstream's own history:

```
Added a page on account entitlements.
Split the web console page into a guide and a reference.
Re-verified the archive pages against stable.
```

One logical change per commit. Pull before you write, because more than one of us edits this wiki.

## Before you publish

1. Header block present, status correct, and a verification stamp dated and pointed at a real ref.
2. Exactly one kind: no reference tables inside a guide, no instructions inside reference.
3. No H1, no H4, sentence-case headings, no numbered headings.
4. Every number came from the source the stamp names.
5. Every path, identifier and command is backticked, and paths are repo-relative.
6. No em dashes, and Canadian spelling in prose.
7. Internal links use page names, external links are real URLs, and nothing is a bare URL.
8. A "Where the code lives" table, if it's a reference or explanation page.
9. Nothing from the "doesn't belong here" list.
10. Linked from Home and the sidebar under its kind.
11. If it replaces or is replaced by another page, both directions are stated.

## Sources

- [Diátaxis](https://diataxis.fr/), Daniele Procida. The four modes, the compass, and the incremental way of working.
- [Oxide RFD 1: Requests for Discussion](https://rfd.shared.oxide.computer/rfd/0001). The state ladder, and the argument for stamping authority on a document.
- [MADR](https://adr.github.io/madr/) and Michael Nygard's architecture decision records. Context, decision and consequences, and the rule that a decision is superseded rather than edited away.
