![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-14](https://img.shields.io/badge/verified-2026--10--14-6e7781)

How words and markup look on this wiki. Which kind of page to write, and how to mark how far it can be trusted, is on [Documentation standards](Documentation-standards).

## Structure

### File names

The file name is the page title, with hyphens for spaces. Use sentence case: capitalize the first word and proper nouns only, and keep identifiers as the code spells them: `Running-it-locally`, `Galactic-Archive`.

- **ASCII only, and never a colon.** A colon can't exist in a Windows file name, so one page named with it makes the whole wiki impossible to clone on Windows.
- A subpage carries its parent as a prefix: `Galactic-Archive-messages-and-storage`, `Documentation-standards-house-style`.
- No dates, no numbers, and no underscores outside `_Sidebar`.

### Headings

The wiki draws a rule under every H2 and none under an H3, so the two levels read as chapters and steps. Use both.

- **Group a page into a few H2 chapters with H3 sections inside them.** A page with more than about six H2s in a row reads flat: nothing tells the eye which sections belong together. Chapter names like "Before you start", "Set up", "Run" and "Troubleshooting" work for guides; "How it works" and "Coverage" for explanation.
- **No H1.** The wiki already renders the file name as the title.
- **Never H4.** If you need one, split the page.
- Sentence case: "Where the code lives", not "Where The Code Lives".
- No numbered headings; ordered procedures use a numbered list under a heading.
- A heading that needs a separator uses a colon, never a dash.

### The opening paragraph

One to three sentences between the badges and the first H2. It says what the page covers, what's out if that isn't obvious, and who it's for. Never a heading called "Introduction" or "Overview".

## Emphasis

### Callouts

Use GitHub's alerts, which render as coloured boxes with an icon. Four kinds:

| Alert | Colour | Use it for | Example |
|---|---|---|---|
| **`[!NOTE]`** | blue | Something true and surprising | Most commands answer nothing when they succeed |
| **`[!TIP]`** | green | Advice about practice | Keep the Debug build while you work |
| **`[!IMPORTANT]`** | purple | Something that breaks if you get it wrong | A shortcut can't launch the client |
| **`[!WARNING]`** | yellow | Risk to security or data | The web console has no login |

```markdown
> [!WARNING]
> Keep port 5000 on localhost.
```

Roughly one per chapter at most. If a section needs three, it's under-written, and the content belongs in prose or a table. Don't use `[!CAUTION]`; `WARNING` covers it.

### Tables

The default shape for three or more parallel items.

- Always a header row, `|---|` separators, no alignment colons.
- Cells are fragments, not paragraphs.
- **Bold the key column** when the table is a lookup and the key is what the reader scans for.

### Keys and lead-ins

- Keys go in `<kbd>`: <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Enter</kbd>.
- A list item or paragraph that makes a rule leads with it in bold, then explains: "**Nothing is committed to `game_rework`.** It only moves when upstream does."

## Code and links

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

### Pull requests

Link an upstream pull request with a live state badge, so its state stays true without an edit:

```markdown
[![#587](https://img.shields.io/github/pulls/detail/state/NexusForever/NexusForever/587?label=%23587)](https://github.com/NexusForever/NexusForever/pull/587)
```

In running prose, a plain link (`[#587](...)`) is fine.

## Language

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

## Pictures

### Diagrams

Mermaid renders on the wiki. Use a diagram when the topology is genuinely a graph and prose would need three paragraphs to say it.

- **Top-down by default** (`flowchart TD`). The wiki overlays its zoom and pan controls on the right edge of every diagram, so a wide left-to-right chart ends up underneath them.
- **At most about three nodes wide,** so the diagram sits in the middle of the page, clear of the controls.
- Keep node and edge labels to about four words. A diagram that needs sentences in its boxes is a table.
- One diagram per page, unless the page is about a pipeline. `sequenceDiagram` for a protocol exchange.
- Use a dotted edge (`-.->`) for a path that leaves the system, such as a pull request going upstream.

### Images

Commit them under `images/` and reference them relatively, named `<page-file-name>-<subject>.png`. A screenshot needs a one-line caption saying what to look at. Leave out the client's own art and interface for now: they're NCSOFT's material, and whether to use them here is still open.
