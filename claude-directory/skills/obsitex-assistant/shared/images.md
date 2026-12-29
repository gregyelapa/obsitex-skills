# Images

Embedding images from the vault as figures.

> The general rules — the three levels of a formatting answer, `dds` semantics, reading
> `00 Document Setup.md` before touching the preamble, and how to write an attachment link —
> are in `obsitex-conventions.md`. This file only gives the image-specific cases.

## An image the user pasted into the chat

**When the user pastes an image and asks for it to go into a note, read the Windows clipboard
first. Never say the image cannot be saved before having tried.** The chat attachment really is
not a file path — but the image the user just pasted came *from* the clipboard, and on Windows
it is normally still sitting there. Searching the vault for image files answers a different
question: the file does not exist yet, and that is exactly what this procedure fixes.

This is not hypothetical. A session searched the vault, found nothing, and told the user to
insert the picture through Obsidian by hand. The user had to ask "is there really no way via
the clipboard?" before it worked.

### The command

```
powershell.exe -sta -NoProfile -Command "Add-Type -AssemblyName System.Windows.Forms; $img = [System.Windows.Forms.Clipboard]::GetImage(); if ($img -eq $null) { 'EMPTY' } else { $img.Save('<targetpath>.png', [System.Drawing.Imaging.ImageFormat]::Png); 'OK ' + $img.Width + 'x' + $img.Height }"
```

It answers `EMPTY` or `OK <width>x<height>`, so one call tells you whether there is anything to
work with. Verified 15.08.2026: a 320×140 test image was placed on the clipboard, written to a
file by this command, and read back as the same picture.

- **In the Bash tool the `$` must be escaped** (`\$img`), otherwise the shell eats the variables
  before PowerShell sees them.
- **Keep `-sta`.** Windows PowerShell 5.1 already runs in an STA thread, so the flag changes
  nothing there (measured — both forms returned `OK 320x140`). PowerShell 7 (`pwsh`) defaults to
  MTA, where the clipboard call hands back null although an image is present. The flag costs
  nothing and makes the command independent of which PowerShell answers.
- Nothing has to be installed. `powershell.exe` and the .NET Framework assemblies are part of
  Windows.

### The procedure

1. **Save into the scratchpad first**, never straight into the vault.
2. **Read the saved file and confirm it is the image from the chat.** The clipboard is a shared
   surface and may well hold something else — a screenshot taken since, a copied cell. This step
   is what separates "I read the clipboard" from "I have the right picture". **The clipboard
   holds what was copied last**, so the Blueprints card "Insert an image from the chat" tells the
   user to paste the blueprint first and the image last. If the command answers `EMPTY` or the
   file is not the chat image, the user most likely copied something after it (often the
   blueprint): ask them to copy the image once more, then read again.
3. **Find where attachments belong.** The setting alone does not answer this — ask three
   questions in order:
   1. Read `.obsidian/app.json` and take `attachmentFolderPath`. If it is set, that is the answer.
   2. **If the field is missing, do not jump to the vault root.** The root is Obsidian's factory
      default, but the field is absent in every vault whose owner never opened that setting — and
      that includes vaults which have kept every attachment in one folder for years. Look at the
      vault itself: a folder named `attachments` (or one that already holds the images the notes
      embed) is the established convention and beats the default. **An empty folder of that name
      still counts** — it is a place kept free, not a place nobody uses.
   3. **Setting empty and no such folder anywhere — then ask, do not fall back silently.** The
      root is the defensible answer here, and it is still usually not the one the user wants:
      an author who keeps attachments in a folder in every other vault expects it in the new one
      too, and a vault that has no images yet cannot show you that. Propose the folder rather
      than the root — "shall I create `<manuscript>/attachments` for it?" — and one line settles
      it.

   **Which level: inside the manuscript, never beside it.** Where the folder has to be created or
   chosen, it belongs *within* the manuscript folder (`Manuscript/attachments`), not in the project
   folder next to it. The reason is portability: the manuscript is the unit that gets copied,
   archived and handed on, and it has to carry everything the document needs. An attachment one
   level up survives no such move — the notes keep finding it as long as the original folder sits
   on this machine, and the copy arrives with empty figures. Nothing warns; it looks right until
   it is somewhere else. Obsitex resolves attachments across the whole vault, so this is a
   convention and not a technical constraint. Follow it when you create the folder — and follow
   an **existing** folder that contradicts it rather than reorganising someone's vault.

   **Name the folder you chose and why**, so the user can correct it in one sentence. Where the
   setting was empty, mention that Obsidian can be made to agree — *Settings → Files and links →
   Default location for new attachments*. Then the setting and the habit stop disagreeing.

   Measured 15.08.2026 across the vaults on one machine. Four of them keep every attachment in
   an `attachments` folder while `app.json` is `{}` — the setting is empty in exactly the vaults
   that have the clearest convention, because the owner never had to open it. The first version
   of this rule read that empty setting, obeyed the factory default and put two pasted
   screenshots in a vault root. **Reading the setting is necessary and not sufficient**, and in
   a fresh vault it tells you nothing at all.
4. **Name the file after the intended caption**, extension `.png`. The caption also drives the
   `\label` (see "Referring to a figure" below).
5. **Only now copy it into the vault and write the embed** where the request says: where the
   marker stands on a line of its own (it replaces the marker line), or at the cursor. Keep an
   empty line above and below it, and use the caption the request names; never invent one. How
   to write the link — bare name or path from the vault root — is in `obsitex-conventions.md`.

### Where this does not work

| Condition | Why |
|---|---|
| Windows only | `System.Windows.Forms` does not exist on macOS or Linux |
| Session on the same machine as the clipboard | not in the web version, not in WSL, not over remote SSH |
| A desktop session must be logged in | there is no clipboard without one |

Outside those conditions the old answer is the right one: ask the user to insert the image in
Obsidian and tell you the file name.

## Syntax

```markdown
![[figure.png]]
![[figure.png|A test image]]
![A test image](attachments/figure.png)
```

- The Obsidian embed `![[figure.png]]` is the usual form; classic Markdown works too.
- The image must stand **on a line of its own**. Text directly above or below it is fine, and
  so are two images on consecutive lines: each one becomes a figure (since 24.10.2026; before,
  it needed a blank line above and below).
- **Not inside** a sentence, a list item, a table cell, a callout, a quote or a footnote. A
  figure cannot stand there, so the PDF shows the link as text (see "When no image appears").
- Supported: PNG and JPG/JPEG, and since 28.12.2026 also GIF, BMP and WEBP: the app turns those
  three into PNG when it exports. Embed them as they are, there is nothing to convert in the
  vault. An animated GIF gives its first frame. **SVG and AVIF are not supported.**

## Caption and size

Obsidian uses the **same** field after the pipe for both caption and display size, splitting
at the **last** pipe. Obsitex follows that rule:

| Written | Caption | Size |
|---|---|---|
| `![[img.png]]` | file name without extension | — |
| `![[img.png\|300]]` | file name without extension | 300 |
| `![[img.png\|A test image]]` | A test image | — |
| `![[img.png\|A test image\|300]]` | A test image | 300 |

Only a bare number (`300`) or width×height (`300x200`) counts as a size. Everything else stays
part of the caption — so a caption may itself contain a pipe.

**The size does not reach the PDF yet.** Obsitex recognises it and keeps it out of the caption,
but does not pass it to LaTeX: the width still comes from `figureEnvironmentText` (full text
width by default). The author therefore sees the image smaller in Obsidian than in the PDF.
**Say so** if they ask for a specific size, and change it where it actually lives: for one
figure a ` ```dds ` block before it and a second one after putting the width back, for every
figure the block in `00 Document Setup.md`.

### Widths, by request (since 24.10.2026)

The Blueprints card "Change how wide an image is" (`figure-size`) names one of four widths.
Match the request to its row and write that width, nothing else:

| The request says | Width in `figureEnvironmentText` |
|---|---|
| as wide as the text | `width=\textwidth` (the templates' value) |
| three quarters as wide as the text | `width=0.75\textwidth` |
| half as wide as the text | `width=0.5\textwidth` |
| a third as wide as the text | `width=0.33\textwidth` |

Change only the width in this vault's own `figureEnvironmentText` (`00 Document Setup.md`, or
the last `dds` block above the image), character for character otherwise; inside the block the
backslash is doubled (`width=0.5\\textwidth`). By reach:

- **One image:** a ` ```dds ` pair around it, the second block putting the value back.
- **Every image in the part I marked:** the same pair, the first block where the part begins,
  the second where it ends; with no second marker, the first block alone
  (`obsitex-conventions.md`, "A part is not the document setup").
- **Every image in the manuscript:** the value in `00 Document Setup.md`; pairs that set
  another width for single images go too (say how many), and put-back blocks follow the new
  value.

If the request names the width the images already have, change nothing and say so. Measured
24.10.2026 through the converter and pdflatex: all four widths, 0 errors.

## What it produces

A `figure` environment with `\includegraphics` and `\caption{…}`, shaped by the DDS field
`figureEnvironmentText`. Full field catalogue: `dds.md`.

On export the real image lands in an `images/` subfolder. **The exported file name comes from
the source file, the `\label` from the caption** — two separate sources, both kept unique per
run. Two images may therefore share a caption; they get distinguishable labels
(`fig:…`, `fig:…_2`).

**The caption runs through inline rendering** (since 29.08.2026), the same as a table cell:

- Special characters are safe. `Costs_A and B & 50 %` prints as written. Before that date a
  single underscore broke the build with the default template.
- `**bold**`, `*italic*`, `[[links]]` and `[@cite]` work inside a caption.
- Backticks are still the way to raw LaTeX: `` ![[img.png|Formula `$a^2$` shown]] ``. A LaTeX
  command written **without** backticks now prints as text instead of running.
- The `\label` is built from the **raw** caption, not the rendered one, so markup never lands
  inside it.

## Which figure the user means

A note can hold several figures, so a file name does not name one. A request that changes an
existing figure therefore carries a marker: short characters **on the line right below the
image** (what the Blueprints cards ask for since 25.10.2026) or **at the end of the image's
line** (what they asked for before), suggested as `<<<` but the user's own setting, and always
spelled out in the request itself. The prompt says "the image marked with `<<<`" without naming
the spot, so search for the characters and take the image on that line, or on the line right
above it. Delete them in the same edit, even when the task fails, or they reach the PDF as
text. Deleting a marker line below the image removes the whole line, so no empty line is left
inside the paragraph.

**Why below:** at the end of an image's line Obsidian shows no cursor, so the user cannot see
where they type (found by the developer, 25.10.2026). The line below is free, because the
caption of an image sits inside its link (`![[img.png|Caption]]`), never on a line of its own.

The full rule, including what to do when the marker is missing or appears twice, is in
`obsitex-conventions.md`, "Which element the user means: the marker". The same request also
says how far the change reaches: this one figure, every figure in a part, or the default
width for the whole document, which is a `dds` setting rather than a change at the image.

## Placement: why a figure moves

A figure is a **float**, exactly like a table, and the mechanism is the same one: `[!htbp]`,
never backwards, `[H]` from the `float` package to pin it. The full explanation lives once, in
`tables.md`, "Placement: why a table moves" — read it there before answering.

**With images the placement letter is rarely the real problem.** The template sets
`width=\textwidth`. A square picture then becomes nearly page-high and fits in no gap on any
page, so LaTeX carries it along whatever you write in the brackets. Measured, not guessed.

So when a user says an image jumped to another page, **check the size first**. Making it
narrower (see "Caption and size" above) puts it back into the running text and costs nothing.
Reach for `[H]` only when the picture is already small and still moves — pinning a page-high
figure just leaves a bigger hole.

### Three ways, by request (since 24.10.2026)

The Blueprints card "Choose where images go in the PDF" (`figure-placement`) uses the same three
sentences as the table card. Match the request to its row and write those letters in this
vault's own `figureEnvironmentText`, nothing else. Reach, put-back blocks and "already set" work
as for tables (`tables.md`, "Three ways, by request").

| The request says | Letters |
|---|---|
| exactly where I wrote it, even if that leaves a gap at the foot of a page | `[H]` (needs `float`, see `tables.md`) |
| as close as possible to where I wrote it: right after its text if it fits there, otherwise at the next good spot, usually the top of the next page | `[!htbp]`, the templates' value |
| for the optimal page layout, as typographers set it: at the top or bottom of a page or on a page of its own, never inside the text, even if that puts it further from its text or above its heading | `[tbp]` |

**Look at the size before you write any of them.** An image at full width that is nearly as
high as it is wide lands on the next page with every way: measured 24.10.2026 with a square
image, `[H]` left half a page empty, `[!htbp]` and `[tbp]` gave it a page of its own. Say so in
one sentence and offer a smaller width ("Widths, by request"). A normal landscape image behaved
like a table: right after its text with `[H]` and `[!htbp]`, on the next page with `[tbp]`.

## Referring to a figure

**Since 01.09.2026 a wikilink reaches a figure by its caption**, exactly the way it reaches a
captioned table:

| Written | Result |
|---|---|
| `[[#A test image]]` (same note) | `\vref{fig:a_test_image}` |
| `[[Note#A test image]]` | the same, across notes |
| `[[#A test image\|the test image]]` | `\hyperref[fig:a_test_image]{the test image}` |

**A bare `[[A test image]]` is NOT a figure reference, on purpose.** That namespace belongs to
note names, and a caption that happens to match a note name would silently steal the link.
Write the `#`.

**What the reader sees is "table 3 on the preceding page"**, not a bare number: the type
word comes from `cleveref`, the position from `varioref`, and the position is dropped when
the target is on the same page. Anatomy and the language trap: `links.md`.

**An image without a caption is reachable too.** The converter turns the file name into the
caption, so `![[photo.jpg]]` carries `\label{fig:photo}` and `[[#photo]]` finds it. There is no
image that cannot be referred to.

**An Obsidian block identifier reaches a figure as well** since 02.09.2026: write `^id` at the
end of the embed and reference it with `[[#^id]]`. Same output, but the link is live inside
Obsidian and survives a rewritten caption. Details and the trade-off: `links.md`.

**In Obsidian this link looks dead — that is expected, not a bug.** Obsidian resolves a `#`
only to **headings** (and `#^` to block ids); it knows nothing about captions. So the link is
painted as unresolved and hovering it says "… not found". **Obsitex still converts it
correctly** and the reference appears in the PDF. Measured 01.09.2026.

Two consequences, both silent, and worth saying out loud when a user writes one of these:

- **No click while writing.** The reference cannot be checked before converting.
- **Obsidian does not follow a renamed caption.** Change the caption and the link breaks
  without a warning; it shows up in the PDF as plain text where a number should be.

So when you edit a caption, **search the vault for links pointing at it** and update them in
the same breath. Nothing else will.

The name after `fig:` is built from the **raw** caption: lowercased, every character other than
a letter or digit becomes `_`. "A test image" → `fig:a_test_image`. Two images sharing a
caption get `fig:…` and `fig:…_2`, and a link hits the **first** of them. **Changing the caption
changes the label**, so warn the user when you edit a caption something might point at. The
wikilink form survives that edit far better than a hand-written label, which is the reason to
prefer it.

The raw command in backticks still works and remains the way out for anything the wikilink form
does not cover:

```markdown
… is shown in `\vref{fig:a_test_image}`.
```

**A figure only has a label if the template emits one.** `figureEnvironmentText` carries
`%label%` in the standard setup. A custom template without it produces no label; a wikilink to
that image then stays plain text instead of pointing at a label that does not exist. The same
holds for `pdfCmdText` (PDF embeds) and the two bibliography fields.

## When no image appears

Obsidian shows the image, the PDF does not. Since 24.10.2026 Obsitex reports every case below
after conversion, in the result banner of the app ("things worth a look"), with the note and
the line, for example `Chapter 2.md (line 14)`. The PDF itself shows nothing to search for.

| Warning | What the note has | What the PDF shows | Fix |
|---|---|---|---|
| 92881 | one `]` too many: `![[figure.png]]]` or `![Caption](figure.png)]`. Obsidian forgives it | the link as text | delete the extra `]` |
| 92883 | the image inside a sentence, a list item, a table cell, a callout, a quote or a footnote | the link as text | move it to a line of its own |
| 92884 | an SVG file | nothing, only a comment in the `.tex` | save it as PNG, embed the PNG |
| 92885 | an image from a web address, `![](https://…)` | nothing, only a comment in the `.tex` | save the image into the vault, embed the file |
| 92886 | a file that does not exist in the vault | nothing, only a comment in the `.tex` | check the name and the extension. A part after `#`, as in `![[photo.png#center]]`, is ignored (since 29.12.2026) |

For the Markdown form `![Caption](…)`, "the link as text" means only the caption. An embedded
**note** (`![[Other note]]`) is not an image: it prints as text and is not reported.

**One case gives no warning yet: an AVIF image** (`![[photo.avif]]`). Obsidian shows it, the
PDF prints the link as text. Save it as PNG or JPG and embed that instead.

### "Obsitex cannot read the image …" (since 28.12.2026)

The full message: `Obsitex cannot read the image "attachments/photo.png". Please save it again as
a PNG or JPG file, then convert again.` It comes when the user downloads the files or builds the
PDF, not after the conversion, and that export stops. It has no number. The file in quotation
marks has the ending of a picture, but its content is damaged or is no picture. A wrong ending
alone is no problem: a WEBP named `.png` or `.jpg` works.

Fix: replace the file in the vault with a sound PNG or JPG. With the same name the note stays as
it is; with a new name or ending, change the embed as well.

## Traps

- **Never drop the extension.** `![[figure]]` finds nothing in Obsidian, and Obsitex may match
  a different file type entirely.
- **A duplicate file name resolves differently in the two programs.** Obsidian prefers the file
  next to the note, Obsitex takes the first one it meets while scanning — which is the
  Flexplorer order. The author sees the right image in the preview and a different one in the
  PDF. Warning 92875 reports it after conversion, but the fix is to write the path from the
  vault root (`![[figures/logo.png]]`) or, better, to use distinct file names.
- **No image inside running text, a list, a table or a callout.** Only an image on a line of
  its own becomes a figure. Elsewhere it prints as text (warning 92883).
- A pure attachments folder creates **no** heading of its own in the document.
