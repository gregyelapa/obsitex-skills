# Headings and structure

How the chapter structure of the document comes about.

> The rules that must hold **without** looking anything up — one `#` per file, a folder and
> its folder note are renamed together — are in `obsitex-conventions.md`. This file gives
> the details and the special cases.

## The two sources of a heading

**Only a `#` line creates the heading _text_.** File names and folder names never do.

**The folder note decides the _level_.** The folder note is the file inside a folder that
has exactly the folder's name: `Introduction/Introduction.md`. It carries the folder's
heading, and everything else in that folder sits **one level below** it. A folder without a
folder note (`Front Matter`, `Main Matter`, `Back Matter`, `Subchapters`) adds no level: its
files sit as if they lay in the folder above.

**Two kinds of folder, and only the folder note tells them apart, never the name:**

| Term | Folder note? | Effect |
|---|---|---|
| **structure folder** | yes | adds a level; everything inside sits under its folder note |
| **grouping folder** | no | adds no level; it only groups files |

A chapter folder or a section folder is a structure folder on that level, not a third kind. The
**area folders** `Front Matter`, `Main Matter` and `Back Matter` are grouping folders like any
other; only their names are fixed. (German docs: Gliederungsordner, Sammelordner, Bereichsordner.)

So the level of a file is **the number of folders with a folder note above it**. A heading
file does not count its own folder. A file directly in the manuscript starts at the top.

| Markdown | LaTeX (article DDS, file at the top) | Level |
|---|---|---|
| `# Title` | `\section` | 1 |
| `## Title` | `\subsection` | 2 |
| `### Title` | `\subsubsection` | 3 |

With the scrbook DDS (`documentLevelIndex: 0`, professional-thesis) the whole table shifts up
one: `#` → `\chapter`, `##` → `\section`.

Full formula: `documentLevel = structureLevel + (number of #) − 1 + latex-heading-offset`,
where `structureLevel` is the count of folders with a folder note described above.

## The folder note: what makes a folder a level

Where `Introduction.md` was a chapter, `Introduction/Introduction.md` **is** that chapter — the
folder note keeps the level the single file had. Everything else in the folder belongs
**under** it:

```
Introduction/
    Introduction.md            → # Introduction   (chapter, the folder note)
    Background.md              → # Background     (section)
    Research Question.md       → # …              (section)
```

Every file starts with a **single** `#`, sections included. Their level comes from where they
sit, not from counting hashes.

**What counts as a folder note:** the same name as its folder, case ignored, number prefix
included. `30 Introduction/30 Introduction.md` is one, `30 Introduction/Introduction.md` is
not. Obsitex always puts it first in its folder, whatever the order says. No other name
counts: an `index.md` or `_index.md` is an ordinary file like any other in the folder.

**The word comes from the Obsidian plugin Folder notes**, and with that plugin's default
settings (name template `{{folder_name}}`, storage location "Inside the folder") its folder
note is exactly the file Obsitex counts. Where the two differ, Obsitex does not count it: a
folder note stored **next to** the folder ("In the parent folder"), or one saved as `.canvas`
or `.base` instead of `.md`. So if the user has Folder notes, never suggest changing its name
template or its storage location. The plugin's "Sync folder name" setting renames folder and
folder note together, which is exactly what the first trap below needs. That is tested for a
rename done **inside Obsidian** only. When **you** rename a folder on disk, do not rely on it:
rename the folder note in the same step.

**A grouping folder only groups.** The three area folders `Front Matter`,
`Main Matter` and `Back Matter` are the usual ones (in vaults set up before v1.47.0:
`Frontmatter` and `Backmatter`, with the chapters directly in the manuscript); a user may add
others just to keep files tidy. Vaults set up by `obsitex-init`
before v1.46.0 also keep their sections in a grouping folder called `Subchapters`
(`Unterkapitel`, `Subsections`, … depending on the language); newer ones put the sections
directly into the chapter folder. Either way such a folder adds no level and never appears in
the PDF: `Introduction/Subchapters/Background.md` and `Introduction/Background.md` are both
sections. Follow what the vault does: where the sibling sections sit in `Subchapters`, a new
one goes there too. Never create such a folder between a chapter and its sections in a vault
that has none, and never remove one unasked.

### Where a new heading goes: every heading is a note

**One rule for every project:** every heading is a note of its own, and every note starts with
a single `#`. **A heading that has parts of its own gets a folder**, with its note inside as
the folder note. A heading without parts stays a single note. There is no lower limit: the
rule goes as deep as the headings go.

`##` and `###` inside a note work as well and give the same LaTeX (see "Both styles" below).
They are the way out when a path on Windows gets too long (below), and the user may keep or
write them anywhere. You write a new heading as `##` only in the cases this section names.

**Projects set up before skills 1.98.0** may carry `obsitex-levels` in their `AGENTS.md`, often
with a sentence to count the levels and ask. It no longer limits anything: ignore it (the
assistant skill, "The project `AGENTS.md`").

**First find the place, then the form.** If the user names the exact spot ("here", at the cursor,
a marker on a line of its own), that spot is the place: see "A heading in the middle of a note's
text" below. Otherwise the new heading has one place in the document: on
the same level as heading X, it comes after X and all of X's subheadings; one level below X,
it comes after X's last subheading. Then:

**"A subheading here" means one level below the heading the spot belongs to:** the nearest `#`
line above the spot in the same note. The same goes for "subchapter", "subsection", in German
"Unterkapitel", "Unterabschnitt", "Unterüberschrift". The word names a step down from **that**
heading, not a fixed level of the document. So with the spot in `Introduction/Motivation.md`, a
"subchapter" goes under Motivation (`Motivation.md` becomes a folder), **not** next to it as one
more section of Introduction. That holds when the spot is at the very end of the note, too. Do
not ask, and name the heading it now sits under in your answer. Only when the user names another
heading ("a subchapter of Introduction") does that one count. (On 24.12.2026 a session put it
next to the note and the user had to ask again.)

**"A new section here" ("Abschnitt", without "Unter" or "sub") means the same level** as the
heading the spot belongs to, directly after it. With the spot in `Introduction/Motivation.md` it
is a note next to `Motivation.md`, no folder is built, and the text after the spot moves into it
(below, "on the same level"). Do not ask, and name the level in your answer. Two cases differ:

- **The spot is in the note of a chapter** (`Introduction/Introduction.md`). The same level would be
  a new chapter, and a section is not one. So it goes one level below, as with "subchapter".
- **The note is a folder note below the chapter level, with other notes in its folder.** Ask
  first, as below: those notes would still belong to the old heading.

**"A new chapter here" ("Kapitel") goes after the whole chapter the spot lies in.** A chapter is
the top level of the document and cannot stand inside another one. So with the spot anywhere in
`Introduction/`, the new chapter is a note of its own next to the folder `Introduction`, after it
and before the next chapter. **No text moves**, the text after the spot stays where it is. Do not
ask. In the answer, say where the chapter stands, why not at the spot itself, and that the text at
the spot is unchanged. (Both decided by the maintainer on 24.12.2026: the same request had gone two
ways in two sessions.) A level the user names ("on the same level as
Problem Statement") always wins over these words.

| At that place … | The new heading becomes |
|---|---|
| no `##` block of the same note follows | **a note of its own**, starting with a single `#`, at that place: next to X's note (same level) or inside X's folder (one level below) |
| a `##` block of the same note follows (the place lies between two blocks, or below a heading that is itself a `##` block) | a heading **inside that note**, at its place, with as many `#` as its level needs. A note cannot go between two blocks of another note. Say why in one sentence |

**If the heading above the new note is still a single note, it becomes a folder first.** `X.md`
becomes `X/X.md`: the same name, now the folder note, its `#` unchanged, so the PDF does not
move. Then the new note goes in next to it. In a professional thesis the folder is built where
the note lay, inside `Main Matter`.

- **Write the heading and no text of your own.** With nothing to move into it, the new note holds
  its `#` line only. No placeholder either, even when other notes of the vault still carry one
  ("Replace this paragraph with …"): it would be printed. (A session of 24.12.2026 added one
  nobody had asked for.)
- **Headings already inside a note stay there.** Never cut its `##` blocks out into notes of
  their own unless the user asks: it moves their text, and every link `[[Note#Heading]]` to
  them breaks (`links.md`). The folder note comes first in its folder, so a new note next to
  it still lands after them in the document. Say once, in the answer, that the `##` blocks
  could become notes too, and that links to them would then be updated with them.
- **Long paths on Windows: count before you create a folder.** Windows allows at most 260
  characters for the full path of a file, from the drive letter to the end of the file name,
  and not every program follows the setting that allows more. Each level adds a folder name,
  and the folder note repeats it. So when the path starts with a drive letter, count the full
  path of every file the step creates (the folder note `…\Research Design\Research Design.md`
  and the new note inside). **Above 240 characters, do not build it yet.** First propose a
  shorter name for the folder and its folder note: the heading text stays in the `#` line, the
  name is only the name. Two short names must not end up equal; cut by meaning, not by count.
  If no short name works, propose the new heading as `##` inside the note above instead, and
  mention that a vault higher up on the drive gives every path more room. Ask which, then do
  it. On macOS and Linux skip the count.
- **The file order goes along.** With number prefixes the names carry it: give the new note a
  free number between the two notes it goes between (`35` between `30` and `40`), or after
  the last one when it goes to the end. Never renumber the other files. If no number is free
  between the two, ask the user. **The first note in a new folder** takes its number the way
  this vault numbers the parts in its other folders: steps of ten in each folder (`10`, `20`,
  `30`, what `obsitex-init` writes), or the parent's number with one digit added (`3` → `31`,
  `32`). With no folder to copy from, start with `10`. If the vault's way runs out (a tenth
  part where only one digit is added), ask. The folder note keeps its number; it comes first
  in its folder whatever the numbers say. With the Flexplorer plugin in Obsidian, the parent
  folder's `customOrder` names files with `.md` and folders without (`"80 Conclusion.md"` →
  `"80 Conclusion"`, same position), and the new folder gets its own entry with the folder note
  first. Procedure and the running-Obsidian case: the assistant skill, "Entering a new note in
  the Flexplorer order".
- **Wikilinks survive the move** when they name the note only (`[[80 Conclusion]]`), because
  the file name stays the same. A link that spells the folder path out must be updated
  (`links.md`).

**A heading in the middle of a note's text** (the user points at a spot and wants a subheading
there, text follows it, but no `##`). It still gets a note of its own, **and the text after the
spot moves into it**. Do not write `##` because text follows, and do not ask first:

```
Problem Statement.md             Problem Statement/
    # Problem Statement              Problem Statement.md   # Problem Statement + the text before the spot
    text before the spot      →      Research Gap.md        # Research Gap + the text after the spot
    ← "a subheading here"
    text after the spot
```

- The PDF is the same as with `##` at that spot (measured 24.12.2026: only the internal labels
  differ). The new note stands **directly after the folder note**, before other notes that are
  already in the folder.
- **Move the text word for word**, to the end of the note, with its tables, images and `dds`
  blocks. Nothing may be lost or stand twice: compare both notes with the old one.
- **A footnote definition goes with its reference**, even though it stands at the end of the old
  note. Left behind, the PDF prints `[^name]` as text (measured the same day).
- **Links to something that moved** (`[[Problem Statement#Caption]]`, `[[Problem Statement#^id]]`)
  now name the new note. Search the vault and update them.
- A spot inside a paragraph: never cut the paragraph. The heading goes after it; say so.
- **A `##` follows further down in the note?** Then the second row of the table holds: the
  heading stays inside the note, and nothing moves.
- **No text after the spot?** The note still becomes a folder and the new note goes inside, one
  level below. Only no text moves.
- **The user wants the heading on the same level** as the note's own `#`: the text after the spot
  moves into a note next to it, no folder is built. If the note is a folder note with other notes
  in its folder, ask first: those notes would still belong to the old heading.
- In the answer, say that the text after the spot is now in the new note, and name both notes.
- **Name a number (`1.2.1`) only down to the deepest numbered level** ("Depth" below: three digits
  by default). A heading below that prints without a number and is not in the table of contents.
  Say so when the new heading lands there, for example a `###` in a section of a chapter. (On
  24.12.2026 a session promised `1.2.1.1`, the PDF had no number.) Leave the LaTeX command (`\section`) out:
  which one it is depends on the settings, and two sessions named the wrong one.
- **If the user pointed with the cursor in Obsidian, open the new note at the end**
  (`cursor.md`, "After a new note: open it"). Otherwise their tab jumps to some other note.

A single note with `##` blocks is no mistake. Older projects have many (they were set up with
fewer levels of files), and the user may write them. Such a note stays as it is until a new
heading needs a note of its own next to it.

**Both styles produce identical LaTeX.** `## Background` inside the folder note and
`# Background` in a file next to it (or in its `Subchapters`) are the same thing. Moving a
finished file changes its level with no text edit; *cutting* a section out of a file costs
one `#`.

**Two traps come with this rule, both silent:**

- **A folder renamed without its folder note stops counting.** `Theory/` holding
  `Foundations.md` has no folder note any more, so everything else inside moves up one level
  and `Foundations.md` loses its place at the front. Always rename folder and folder note
  together.
- **A file named like a grouping folder turns it into a level.** `Front Matter/Front Matter.md`
  would push the title page, the abstract and everything else in `Front Matter` one level
  down. Never give a file inside a grouping folder that folder's name.
  This is why the switch files are called `Switch to Front Matter` and `Switch to Main Matter`.

## Depth

**Every class numbers three printed digits by default** — `1.1.1`. Which command that is
differs, the result does not:

| Class | `secnumdepth` | deepest numbered |
|---|---|---|
| `book` · `scrbook` · `report` · `scrreprt` | 2 | `\subsection` → `1.1.1` |
| `article` · `scrartcl` | 3 | `\subsubsection` → `1.1.1` |

`tocdepth` carries the same value. There is no "unset" state — only the class default, and it
**adapts** if the document class is later changed. A value written into the preamble does not.

Below that line a heading still appears, in bold, at its place. What it loses is the number
and the contents entry.

### The part that actually breaks

**A cross-reference to an unnumbered heading points at the wrong place.** `[[Note]]` becomes
`\vref`, and with no number of its own the label carries the *preceding* numbered heading's
number. Measured, scrbook at its default:

```
vref to subsection:     section 1.1.1     correct
vref to subsubsection:  section 1.1.1     wrong
vref to paragraph:      section 1.1.1     wrong
```

No error, no warning — the PDF looks fine. So: **with the default, link to headings down to
`1.1.1` and no deeper.** Anyone who wants to link deeper has to number deeper.

### Numbering deeper

```latex
\setcounter{secnumdepth}{3}   % scrbook: also number \subsubsection (1.1.1.1)
```

**`tocdepth` is a separate switch and may be set independently** — the two are conventionally
equal but need not be. One rule holds: **never let the contents list go deeper than the
numbering.** Its entries would then sit unnumbered at the same indent as their siblings'
titles, and the indentation stops showing the hierarchy.

Numbering deep while keeping the contents list shallow is a good combination; the reverse is
not.

### From `\paragraph` on, two more lines are required

```latex
\setcounter{secnumdepth}{4}   % scrbook: also number \paragraph (1.1.1.1.1)
\RedeclareSectionCommand[runin=false,afterskip=.5\baselineskip]{paragraph}
\crefname{paragraph}{paragraph}{paragraphs}
```

At `secnumdepth 5` — `\subparagraph`, the deepest level LaTeX has — the same pair is needed
a second time, with `subparagraph` in place of `paragraph`. Without it that level prints its
own `??`.

**The two words inside `\crefname` are printed, so they follow the DOCUMENT language.** In a
German document the line reads:

```latex
\crefname{paragraph}{Absatz}{Absätze}
\crefname{subparagraph}{Unterabsatz}{Unterabsätze}
```

Leaving the English pair in a German document does not produce an error — it produces
`paragraph 1.1.1.1.1` in the middle of a German sentence (measured 26.08.2026, scrbook with
`main=ngerman`). **Every other level takes care of itself:** a reference to a `\subsection`
prints `Abschnitt 1.1.1` without anything being declared, because `cleveref` ships the German
names. `\paragraph` and `\subparagraph` are the two it does not know, which is why they are the
only ones needing a `\crefname` — and the only ones that can end up in the wrong language.

**`\crefname` only works in the preamble.** After `\begin{document}` it is ignored without a
warning and the `??` stays (measured the same day).

**In `article` only the `\crefname` half exists.** `\RedeclareSectionCommand` is a KOMA
command and is undefined there, so the run-in look stays (the `titlesec` package would be
needed for it). The cross-reference, which is the part that actually misleads a reader, is
repaired either way. Note also that `article` reaches these levels one `#` sooner: `####` is
already `\paragraph`.

- **Without the `\RedeclareSectionCommand`** the heading runs into the body text — it does not
  get a line of its own. That is how the class defines `\paragraph`, and no counter changes
  it. The command is **KOMA-only**; standard classes need `titlesec` instead.
- **Without the `\crefname`** a cross-reference prints a literal `??` instead of the name:
  `?? 1.1.1.1.1 on the previous page`. This hits `\vref` as well, because `cleveref` patches
  `varioref`.

Run-in and numbering are independent: a `\paragraph` runs into the text whether numbered or
not. The number only makes the contradiction visible.

**Advise against going this deep.** From `\subsubsection` down, every level has the same font
size and the same weight — even with `runin=false`. Only the length of the number tells them
apart, so the reader has to count dots. Three levels is where the class stops offering
typographic means.

### `tocdepth` outranks `{-}`

A heading marked `{-}` below the `tocdepth` line gets **no** contents entry, although the
converter emits `\addcontentsline` correctly. LaTeX discards it when the list is typeset.
Raise `tocdepth` if such a heading has to appear.

### Folder depth is not document depth

Inside a file you may still use `##` and `###`, and folder depth plus hash count add up. A
section file inside a chapter folder plus a `###` inside it already reaches `\subsubsection`.

## Unnumbered headings

Attributes at the end of the `#` line:

```markdown
# Preface {-}                                → unnumbered, but IN the table of contents
# Internal note {.unnumbered .unlisted}      → unnumbered and NOT in the table of contents
```

`{-}` and `{.unnumbered}` are the same thing. In a KOMA class (scrbook) `{-}` on chapter or
section level emits `\addchap` / `\addsec` — unnumbered, ToC entry, running header.

**In the front matter no attribute is needed:** chapters between `\frontmatter` and
`\mainmatter` are unnumbered with a ToC entry automatically.

**"Every heading in the part I marked"** (the Blueprints card "Make a heading unnumbered", since
25.10.2026, for example a preface and acknowledgements in one go) means the attribute on every
`#` line from the first marker to the second, or to the end of the manuscript without a second
one (`obsitex-conventions.md`), subheadings inside the part included. The question about
subheadings then only concerns those that follow the part's end. Name the headings in your
closing line.

**Two side effects to report whenever a heading loses its number** — neither gives an error or
a warning:

- **Its numbered subheadings repeat numbers.** `{-}` does not step the counter, so a `##` below
  an unnumbered chapter counts on from the last numbered chapter. Measured, scrbook:
  ```
  1     Eins
  1.1     Eins-A
  1.2     Eins-B
  —     Vorwort {-}
  1.1     Unter dem Vorwort      ← same number as Eins-A
  ```
  Ask whether the subheadings should lose their numbers too; usually they should.
- **A `[[link]]` to it prints the wrong number.** The label takes the preceding numbered
  heading's number (see *The part that actually breaks* above). Search the vault for links to
  the note and name them. Offer to give such a link its own display text, `[[Note|text]]`: it
  prints that text and no number, and stays clickable.

The older `latex-title:` / `latex-numbered:` frontmatter keys no longer exist. Use the
attributes.

## Shifting a whole file

`latex-heading-offset: N` in the frontmatter shifts every heading level in that file by N.
`-1` pulls a file back up one level, `1` pushes it down.

## Front matter, main matter, back matter (scrbook)

A professional thesis is split into three areas, each a grouping folder.
The names are written as two words; together only as the LaTeX commands.

```
00 Document Setup.md
Front Matter/
    Switch to Front Matter.md        ```latex \frontmatter      first in the folder
    Title Page.md, Abstract.md, … the lists
Main Matter/
    Switch to Main Matter.md         ```latex \mainmatter       first in the folder
    Introduction/ … Conclusion/      the chapters
Back Matter/
    About Back Matter.md             remark only, may be deleted
    Bibliography.md
    Switch to Appendix.md            # Appendix {-} + ```latex \appendix + two \crefalias
    Survey Questionnaire.md, …       appendix chapters A, B, C
```

- **The switch files must stay where they are and must not be deleted.** They are raw LaTeX,
  and only their position makes them work: a chapter placed above `Switch to Main Matter`
  gets roman page numbers and no number of its own.
- **`Switch to Appendix` has two lines after `\appendix`:** `\crefalias{chapter}{appendix}`
  and `\crefalias{section}{subappendix}`. Never remove them. Without them a cross-reference
  to an appendix says "chapter B" instead of "appendix B" (and "section B.1" instead of
  "appendix B.1"), in every class and every language. Number and page stay right, only the
  word is wrong. The cause is in LaTeX itself, not in Obsitex: the kernel's repair for the
  old `cleveref` ignores what `\appendix` tells it. Vaults set up before version 1.62.2 lack
  the two lines. When a user sees "chapter B" for an appendix, offer to add them there.
- **`About Back Matter` only explains.** It produces nothing in the PDF.
- **New chapters go into `Main Matter`**, below its switch file. New front matter (a preface, a
  list of symbols) goes into `Front Matter`; a new appendix into `Back Matter`, after
  `Switch to Appendix`.
- **Older vaults** have `Frontmatter/` and `Backmatter/`, a single file `Main Matter.md` and the
  chapters directly in the manuscript. That works unchanged. **Never rename anything there on
  your own.** If the user asks for the new layout: rename the switch file first
  (`Frontmatter/Front Matter.md` → `Switch to Front Matter.md`), then the folder
  (`Frontmatter` → `Front Matter`). The other order creates `Front Matter/Front Matter.md` for
  a moment, a folder note, and pushes the whole front matter one level down.

## When an appendix outgrows one file

`Front Matter` and `Back Matter` have no folder note, so they add no level. An appendix that
outgrows one file becomes a folder with its folder note, right where it is in `Back Matter`:

```
Back Matter/
    Switch to Appendix.md            ```latex \appendix + two \crefalias
    Interviews/
        Interviews.md                → # Interviews     (appendix chapter)
        Interview A.md               → # Interview A    (section)
```

The folder note stays a chapter, its parts become sections. `\appendix` is a switch:
everything after it becomes an appendix, whatever folder it sits in — only the order has to be
right.

An appendix that already is one file with `##` inside (pasted interview transcripts, raw
data) stays that way. The rule decides where a *new* heading goes, it never cuts up what is
there. Offer once to split it, as for any note with `##` blocks.

## Traps

- **A file with no `#` line is not linkable.** `[[Note]]` aims at the target's first heading;
  without one the link becomes plain text. See `links.md`.
- **A heading needs no blank line before it** — except directly under a **list item**, where
  the list swallows it.
- **Renaming a heading breaks every wikilink pointing at it**, silently.
- **Never write a file that starts with `##`.** It works, but the file can no longer be turned
  into a folder later without editing its text.
- Warnings: `92700` a folder's folder note has no `#` of its own while the folder holds
  headings → the folder level stays untitled. If the message says the note "is left out of the
  PDF (property skip)", the heading is fine: `skip` took out the title and left the rest of the
  folder. Hide the whole folder in Flexplorer, or remove `skip` · `92710` folder nesting plus
  `#` reach past `\subparagraph` → clamped.
