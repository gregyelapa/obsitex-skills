# DDS — the document settings, field by field

The Dynamic Document Settings live in a ` ```dds ` block, normally in `00 Document Setup.md`.
They decide what LaTeX the converter emits.

> **The values in the tables below are shown readable, with ONE backslash.** In the actual
> JSON block every one of them is doubled (`"\\begin"`). With a single backslash the block is
> either no valid JSON, or the command turns into a control character. The app reports both
> (warnings 92810 and 92830, see "When the app reports a ```dds block" below). Why:
> `obsitex-conventions.md`.

> **How a `dds` block behaves** — patch not replacement, effective from its position on,
> never retroactive — is in `obsitex-conventions.md`. This file is the catalogue: what each
> field does and what the templates set it to.

There are **22 fields**, and the block in `00 Document Setup.md` names every one of them (why:
`obsitex-conventions.md`, "Above the first block stands the app's own setting"). All three
templates agree on every one of them except `documentClass` and `documentLevelIndex`. Since
22.12.2026 the app warns when the first block of the document leaves one out, or when the vault
has no block at all (warning 92840, see "When the app reports a ```dds block" below).

## Document class

| Field | Default | Effect |
|---|---|---|
| `documentClass` | `\documentclass[12pt,oneside]{scrbook}` (professional-thesis) · `\documentclass[12pt]{article}` (simple-thesis, academic-paper) | The complete `\documentclass` line, written out |

**This is the one field a later `dds` block cannot change.** The first block that sets it
wins; a later attempt is dropped and logged as warning 92870. There is exactly one class per
document — and it silently decides things that look unrelated, such as whether footnotes
restart per chapter (`footnotes.md`).

## Heading levels

| Field | Default | Effect |
|---|---|---|
| `createDocumentLevel` | `true` | Off: `#` lines produce **no** heading command at all |
| `documentLevelIndex` | `0` (scrbook) · `1` (article) | Where level 1 starts. `0` → `#` becomes `\chapter`, `1` → `\section` |
| `documentLevelPreFix` | seven empty strings | Text inserted **before** the heading, one entry per level |
| `documentLevelPostFix` | seven empty strings | Text inserted **after** the heading and its `\label` |

The two arrays are indexed by level, so `documentLevelPreFix[0]` applies to the top level. A
`\newpage` before every chapter would go in there — but check first whether the class already
does it.

## Figures

| Field | Default | Effect |
|---|---|---|
| `createFigureEnvironment` | `true` | Off: images emit nothing |
| `figureEnvironmentText` | `\begin{figure}[!htbp] … \includegraphics[width=\textwidth]{%path%} … \caption{%caption%} \label{fig:%label%} \end{figure}` | The whole environment |

Placeholders: `%path%` (folder and file name on export, relative to `main.tex`) ·
`%filename%` (the bare file name with its extension, no folder — for a preamble that already
sets `\graphicspath`) · `%caption%` (the caption after inline rendering: special characters
escaped, `**bold**` and `[[links]]` resolved, backticks still raw) · `%label%` (the same
caption, but from the RAW text, reduced to `[A-Za-z0-9_]` and lowercased).

The same four work in `pdfCmdText`, `bibliographyCmdText` and `bibliographyBodyCmd`.

**`\label` must come AFTER `\caption`, always.** They do two different jobs: `\label` supplies
the name you point at, `\caption` supplies the number, because a caption is what steps the
counter. Put `\label` first and it grabs whatever was stepped last (the enclosing section),
so `\vref` prints "section 1" for a table. It compiles, there is no warning, and the reference
is simply wrong. Measured 01.09.2026. **Never reorder those two when editing a template for a
user**, and if their template already has them the wrong way round, that is the bug.

A caption is therefore not decoration. And be precise about what its absence costs: the
reference does not lose its number, **it inherits the wrong one.** `\vref` on a label with no
caption prints `section 1`, a complete, clickable, plausible-looking reference to the
enclosing section. Nothing prints `??`, so proofreading does not catch it.

The converter shields users from this by accident of design: an empty `%caption%` takes
`\label` with it (the whole command is dropped rather than left as `\caption{}`), so an
uncaptioned table carries no label at all and a wikilink to it stays plain text. No reference
beats a reference to the wrong place. **A user who hand-writes `\label` inside a ` ```latex `
block has no such protection**. If they do, check that a `\caption` precedes it.

Images never hit this: without a caption the converter uses the file name as the caption.

**Placement is `[!htbp]` in every template.** The `!` switches off LaTeX's fill rules, so
"here" succeeds far more often than with a plain `[htbp]`; the four letters keep every escape
open, so floats can never pile up into `Too many unprocessed floats`. **A bare `[h]` is the one
to avoid** — LaTeX cannot honour it and silently rewrites it to `[ht]`, with a warning per
float. If a user wants a figure or table nailed to the exact spot, `[H]` does that, but it
needs the `float` package (all three templates load it; check the user's own preamble before
you assume it is there) and leaves a gap when the object no longer fits
the page. A large image is the usual reason a float travels: at `width=\textwidth` a square
image is nearly page-high and fits nowhere in running text. Reducing the width helps more than
any placement letter.

**Changing the placement for ONE object needs two blocks.** Like every `dds` key, the
environment holds from its position to the end of the document, so a block that switches to
`[H]` needs a second block after the object putting the value back. Otherwise every later
figure or table is pinned too, and nothing warns. Worked example: `tables.md`, "Placement:
why a table moves".

**The image width is set here, for every figure at once.** A per-image size written as
`![[img.png\|300]]` is recognised but not yet passed to LaTeX — see `images.md`.

## Tables

| Field | Default | Effect |
|---|---|---|
| `createTableEnvironment` | `true` | Off: a bare `tabular` without the surrounding environment |
| `tableGridHorizontal` | `true` | Draws the `\hline` rules, one under every row. Three lines instead: `tables.md`, "Lines: four looks" |
| `tableGridVertical` | `true` | Draws the `\|` rules |
| `tableAlignment` | `"l"` | Alignment for columns with no `:` marker |
| `tableEnvironmentText` | `\begin{table}[!htbp] \centering \begin{tabular}{%columnspec%} %tablebody% \end{tabular} \caption{%caption%} \label{tab:%label%} \end{table}` | The whole environment |

Placeholders: `%columnspec%` (the column spec, built from the alignment row) · `%tablebody%`
(the rendered rows) · `%caption%` and `%label%` (from a caption line after the table, since
29.08.2026 — see `tables.md`).

**An empty value removes the whole command**, not just the placeholder. A table without a
caption therefore emits no `\caption{}` and no `\label{}`, and the line each sat on goes
with it. That is why the two lines can stand in the template unconditionally.

Brace counting does the removal, so `\caption{\textbf{%caption%}}` works: with a caption it
prints bold, without one the whole `\caption` goes, `\textbf` included. A pattern-based
removal would leave `\caption{}` behind.

## PDF embeds

| Field | Default | Effect |
|---|---|---|
| `createPdfCmd` | `true` | Off: PDF embeds emit nothing |
| `pdfCmdText` | `\includepdf[pages=-]{%path%}` | The command |

Placeholders: `%path%` · `%caption%`. **The default does not use `%caption%`**, so a caption written
as `![[file.pdf\|Text]]` is parsed and then discarded. Add `%caption%` to the template if it
should be used.

`pages=-` means all pages. Anything else in the brackets — a page range, `landscape=true` for a
landscape source — is a changed template: one block before the embed, one after it restoring the
default. Written out in `pdf-embeds.md`.

## Bibliography

| Field | Default | Effect |
|---|---|---|
| `createBibliographyCmd` | `true` | Off: a `.bib` embed emits nothing |
| `bibliographyCmdText` | `\addbibresource{%path%}` | Goes into the **preamble** |
| `bibliographyBodyCmd` | `\printbibliography[heading=none]` | Emitted at the **embed's position** |

One `.bib` embed therefore produces two different outputs in two different places.
`heading=none` is deliberate: the heading comes from the author's own `#` line, otherwise it
would appear twice.

**The citation style is not a DDS field.** It is the `style=` option of `\usepackage{biblatex}`
in the preamble.

## Cross-references

| Field | Default | Effect |
|---|---|---|
| `createCrossReferenceCmd` | `true` | Off: falls back to plain `\ref` |
| `crossReferenceCmdText` | `\vref{%labelref%}` | The command a resolved wikilink becomes |

Placeholder: `%labelref%`. Both `varioref` and `cleveref` are loaded, and because cleveref
comes **after** varioref it rewrites `\vref`. The result therefore already carries the type
name **and** the page reference: "table 3 on the preceding page". Measured 01.09.2026 — do
not tell a user to switch to `\cref` to get the word "table"; it is already there. Full
anatomy of a printed reference: `links.md`.

## Quotation marks

| Field | Default | Effect |
|---|---|---|
| `convertQuotationMarks` | `true` | Off: a straight `"` stays straight |
| `openingQuotationMark` | `“` | Inserted for every **odd** `"` |
| `closingQuotationMark` | `”` | Inserted for every **even** `"` |

These are the English defaults of all three templates. A German document gets `„` and `“`;
`obsitex-init` sets them when the document language is German.

The counting mechanism and its traps: `quotation-marks.md`. Note that these keys do **not**
affect `\enquote{}` — that takes its characters from the babel language.

## When the app reports a ```dds block

Since 21.12.2026 the app checks every ` ```dds ` block while it converts, and reports each
problem in its result banner ("things worth a look") with the note and the line, for example
`00 Document Setup.md (line 14)`. The message names the cause and the fix. If the user pastes
one, open the note at that line and fix the block there. Since 22.12.2026 it also checks whether
the first block names all 22 fields (92840, its own section below the table).

| Warning | What the block has | What happens | Fix |
|---|---|---|---|
| 92810 | no valid JSON: a LaTeX command with one backslash (`\documentclass`), a line break or a tab inside a value, typographic `“ ”` or single `'` quotation marks, a comma after the last setting, no closing `}`, a `//` comment, an invisible special space copied from a web page, or nothing at all | the **whole block** is ignored | what the message says, at the line it names |
| 92815 | no `{ }` around the settings: a list, a single value, or pairs without the brackets | the whole block is ignored | put the pairs in `{ }` |
| 92820 | a name that is not one of the 22 fields (`tableAlign`, `TableAlignment`) | that entry has no effect | the exact name from this file. Names are case sensitive |
| 92825 | a value of the wrong kind: `"false"` in quotation marks, `null`, a number in quotation marks, a list that is not 7 texts, `documentLevelIndex` outside 0 to 5 | that entry is left out, the value from before still applies | `true` and `false` without quotation marks, texts in quotation marks, the kinds in the tables above |
| 92830 | a LaTeX command with one backslash whose first letter is b, f, n, r or t (`\newpage`, `\bigskip`, `\textit`, `\footnote`, `\renewcommand`). That is valid JSON, but backslash and letter turn into a control character | that entry is left out, the value from before still applies | write the backslash twice |
| 92840 | the **first** block of the document leaves out some of the 22 fields, or the vault has no block at all | those fields take the value saved in the user's browser | see "92840" below |

Two things to say out loud when you fix one:

- **A fixed 92810 or 92815 block applies as a whole from now on.** None of its values took
  effect so far, so the PDF can change in several places at once, not only where the message
  pointed.
- **Every block is checked on its own.** Fix every block the banner names, not only the first.

Before 21.12.2026 none of this was reported. An invalid block vanished without a trace,
`"true"` in quotation marks switched all headings off, and a few values stopped the conversion.
A vault from before that date can show these warnings the first time it is converted again.

### 92840: settings the vault leaves to the browser

A field that no block sets takes the value the user saved in the browser (All Tools, Dynamic
Document Settings), so the same vault gives a different PDF in another browser. Since 22.12.2026
the app warns about it. It checks the **first** ` ```dds ` block of the document, wherever it
stands, not the file name. A later block may set only a few fields; that is normal. It is a
warning, the conversion goes on. The user sees one of two sentences.

**The vault has no block at all.** No place in the banner; the sentence names the first note:

> Your vault has no ```dds block -> all 22 document settings come from this browser, so another
> browser can give a different PDF. To keep them in your vault: in Tools, open Dynamic Document
> Settings, click Copy all, and paste the block at the top of 01 Introduction.md.

**The first block leaves fields out.** The place is the line of its opening ` ```dds `, for
example `00 Document Setup.md (line 12)`. With one missing field the sentence says "leaves out 1
… -> it comes … Add it to the block":

> The first ```dds block leaves out 2 of the 22 document settings -> they come from this
> browser, so another browser can give a different PDF. Add them to the block:
> tableAlignment, crossReferenceCmdText. Tools, Dynamic Document Settings shows the value this
> browser uses for each.

How to fix it with the user:

- **Fields left out: add exactly the names the message lists**, into that block, and touch
  nothing else in it. The value that applied so far is the one in the user's browser; only the
  user can read it (Tools, Dynamic Document Settings). Ask whether they ever changed a setting
  there. If not, the app's own default applied. It equals the tables above except in three
  fields: `documentClass` is `\documentclass[10pt]{article}`, `documentLevelIndex` is `1`,
  `bibliographyBodyCmd` is `\printbibliography` without `[heading=none]` (compared 22.12.2026).
  Write those values to keep the PDF as it is. Where you do not know the value, take the one from
  the tables and say that this place in the PDF can change.
- **The page shows the saved values, unless the user loaded or typed new ones.** Since
  23.12.2026, a block pasted into "Load into settings" only fills the fields. The message says
  "They are not saved yet. Click Save all to keep them, or Undo all to go back." Until the user
  clicks **Save all**, a conversion takes the saved values. Either way the vault's own block
  decides over the page.
- **No block at all: the user's own Copy all keeps the PDF exactly as it is**, because only the
  browser knows its values. If they would rather you write it, write all 22 fields, as the first
  thing in the first note the message names (below its properties). With the app's defaults (the
  point above) the PDF stays the same for a user who never changed a setting there; with the
  template values it can change. Then the warning is gone.
- **A field with a misspelled name counts as missing.** The app then also shows 92820 for it,
  with the right name. Fix the name, do not add the field a second time.
- **A field with a wrong value counts as present.** 92825 or 92830 reports it; 92840 does not
  list it.
- **A first block that cannot be read (92810, 92815) gets no 92840.** Once it is fixed, the next
  conversion may show 92840 for it.
- Vaults from the templates and from `obsitex-init` set all 22 and never see it. A vault the
  user built by hand, or one from before 08.12.2026, can.

## The placeholder names changed on 29.08.2026

There are **seven**, and each says where its value goes: `%caption%` · `%label%` ·
`%labelref%` · `%path%` · `%filename%` · `%tablebody%` · `%columnspec%`.

The old names are **gone**, not deprecated: `%name%`, `%nameWithoutSC%`,
`%filenameWithoutSC%`, `%tablestring%`, `%getcolumns%`, `%labelname%`. A vault written before
that date still carries them, and the failure is silent — the old name stays in the LaTeX as
text, and its percent sign turns the rest of that line into a comment, so the line vanishes
from the PDF with no error.

**The one visible trace is warning 92895**, which names the field and the token and appears in
the result banner after an export. If a user reports a missing `\caption`, a missing image
line or a table that lost its columns, and their vault predates that date: look at
`00 Document Setup.md` first. Every ` ```dds ` block in the vault has to be checked, not just
that one file.

## Changing a field for one spot only

A ` ```dds ` block before it and a second one after it, restoring the value. Anything else
inherits the change. For a genuine one-off, a raw ` ```latex ` block is usually the cleaner
answer — see "Answering a formatting wish" in `obsitex-conventions.md`.
