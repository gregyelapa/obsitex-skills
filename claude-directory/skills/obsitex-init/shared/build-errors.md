# Build errors pasted from Obsitex

The Obsitex app can build the PDF on its own server ("Build PDF"). When the build fails, its
window has a button **"Copy for AI"**. The user pastes that text into the chat. It always starts
with the line `# Obsitex build error`.

The block is made for you. It already names the note, the spot and the cause. Your job is to fix
the cause **in the vault** and to say honestly what is left for the user to check.

## Reading the block

| Part | What it holds |
|---|---|
| `## Error` | The first error LaTeX stopped at. The build stops at the first error, so there is exactly one. Lines right below it that start with `(name)` belong to the message (a package speaking). |
| `- Note: …` | The note the failing line was generated from: its path inside the folder Obsitex converted. `(a line Obsitex adds itself, not from a note)` means the document class or `\begin{document}`; look at `00 Document Setup.md`. |
| `- Generated file: main.tex, line N` | The line in the LaTeX file Obsitex generated. The user has no `main.tex` to show you and must not edit one. Do not ask for it. |
| `- Raised in: x.sty, line N (a TeX Live file …)` | Instead of a note: the error came from inside a LaTeX package file. The cause is almost always the preamble in `00 Document Setup.md` (a missing package, an option, a package loaded twice). |
| `- Raised in: main.toc, line N (written by the build itself …)` | Instead of a note: the error came from a file the build writes next to `main.tex` (same name, other ending: `.toc`, `.aux`, `.lof`, `.lot`, `.bbl`). It holds what the notes produced: headings (`.toc`), captions (`.lof`, `.lot`), labels, citations. It is not in the vault and not left over from an earlier build: the build service retries a failed build once in an empty folder. `## TeX context` shows the entry, for `.toc` the text of a heading; search the notes for it. |
| `## LaTeX around line N` | The generated LaTeX, only from that note. The line marked `% <-- error here` is the failing one. Find the Markdown that produced it by searching the note for the words of that line. |
| `## TeX context` | Two lines. The first (`l.N …`) ends **exactly** where LaTeX stopped; the second holds the rest of the line. The character right before the break is usually the culprit. |
| `## Biber errors` | The bibliography failed. A file name and line refer to the `.bib` file in the vault. |
| `## Warnings (n of m)` | Real warnings, not errors. A warning that names a line of `main.tex` carries `→ note: …`. Warnings that only follow from the failed build (undefined citations, "rerun") were left out on purpose, and the block says how many. |

## What to do

1. **Fix it in the vault, never in `main.tex`.** Obsitex writes `main.tex` anew on every
   conversion; a change there is gone with the next click.
2. **Read `00 Document Setup.md` and the note named under `- Note:`** before you change
   anything, as always.
3. **Find the cause in the table below**, then read the topic file it names before the first
   edit. The table says where to look; the topic file says how to write it.
4. **Change as little as possible.** When two fixes are possible and nothing in the vault
   decides between them, ask which one. A note can decide it for you: on 02.12.2026 a note said
   of itself that it "is not converted", so `skip: true` was the fix, not editing its text.
5. **Never say the error is gone.** You cannot build the PDF; only the app can. Say what you
   changed and where, then: "That should fix it. Convert again and press Build PDF. If another
   error comes, paste it the same way." A build stops at the **first** error, so a second one
   can appear behind the first. That happened on 02.12.2026: after `[H]` was fixed, the next
   build stopped at a bare `^`. Saying "the error is gone" twice was wrong twice.
6. **Name the real warnings in one sentence each, with their note, and do not fix them
   unasked.** The one that matters most is `Overfull \hbox (171.18pt too wide) … → note: X`: in
   that note something sticks out of the page on the right (171pt is about 6 cm), usually a
   table (`tables.md`, "A table too wide for the page"). Offer to look at it.

## Common errors (measured 02.12.2026, TeX Live 2025, pdflatex)

Each row was built on the Obsitex build service and its message copied from the result.

| `## Error` says | Usual cause in the vault | What to write instead | Read |
|---|---|---|---|
| `LaTeX Error: Unknown float option 'H'.` | `[H]` in a placement (`figureEnvironmentText` or `tableEnvironmentText` in a ` ```dds ` block, or a ` ```latex ` block), and the preamble does not load `float` | add `\usepackage{float}` to the preamble with a `%` comment, or use the placement the vault uses elsewhere | `tables.md`, "Placement: why a table moves" |
| `Missing $ inserted.` | a bare `^` or `_` in **inline backticks**; the TeX context breaks right after it | drop the backticks, the converter then escapes the character | `text-formatting.md`, "The backtick trap" |
| ``You can't use `macro parameter character #' in horizontal mode.`` | a bare `#` in inline backticks | the same | the same |
| `Misplaced alignment tab character &.` | a bare `&` in inline backticks | the same | the same |
| `Undefined control sequence.` | a command in backticks or in a ` ```latex ` block that is misspelt, or needs a package the preamble does not load; the TeX context ends at that command | correct the spelling; for a package, the rule on adding packages | `text-formatting.md`, "The backtick trap" |
| ``LaTeX Error: File `x.sty' not found.`` | `\usepackage{x}` for a package that is not in TeX Live 2025, or a typo in its name | correct the name, or remove the line and say what it was for | `obsitex-conventions.md`, before reaching for level 3 |
| `LaTeX Error: Option clash for package x.` | the same package loaded twice with different options, in the preamble or in a ` ```latex-preamble ` block of a note | load it once, with the options merged | `obsitex-conventions.md`, before reaching for level 3 |
| ``Package pdftex.def Error: File `x.png' not found`` | `\includegraphics` in a ` ```latex ` block names a file the export does not contain | embed the image as `![[x.png]]` instead. An embed whose file is missing does **not** stop the build; it becomes a comment and a warning in the app | `images.md`, "When no image appears" |
| Biber: `syntax error … line N` (under `## Biber errors`) | a broken entry in the `.bib` file at that line, typically a missing comma between two fields | fix that entry | `bibliography.md` |
| `Undefined control sequence.` with `- Raised in: main.toc` (measured 16.12.2026) | a heading uses a command of the vault's own (`\DeclareRobustCommand`, `\NewDocumentCommand`, or `\protect` in front of it) that a ` ```latex ` block in a note defines, so it only exists after the table of contents; the TeX context shows the heading with the command | define the command in the `latex-preamble` block of `00 Document Setup.md` instead, with a `%` comment, and remove it from the note. Measured: defined in the preamble, the PDF builds | `obsitex-conventions.md`, before reaching for level 3 |

Not in the table and measured as **no** build error: a citation key missing from the `.bib`, and
an unclosed `{` in backticks. In both cases the PDF builds.

An error not in the table: read the message and the TeX context, find the spot in the note, and
reason from what that Markdown turns into. Say that it is not a case you know, and keep step 5.

## "The conversion stopped in …" is not a build error (since 29.12.2026)

The app shows this one line when Obsitex itself crashes while it turns the notes into LaTeX:
`The conversion stopped in Chapter/02 Methods.md.` There is no "Copy for AI" button and no block,
and there is no LaTeX file. The user can only tell you the sentence.

**The fault is in Obsitex, not in the vault.** Something in that note is a case the converter does
not expect. Say so, and do not rewrite the note on a guess. Two things help:

1. **To get a document now:** `skip: true` in the properties of that note, then convert again.
   The rest converts. The text of the note is then missing from the PDF, and links to it print as
   plain text. Ask before you add it, and remind the user to take it out again.
2. **To get it repaired:** the user reports it with the name of the note and the log file (link
   "Log file" at the bottom left of that window; "Support & Contact" is in the menu at the top of
   the app). Say that the log file can hold text from the notes.

`The conversion stopped.` without a note means the crash was not inside a single note. Then
`skip: true` has nothing to aim at; only the report helps.
