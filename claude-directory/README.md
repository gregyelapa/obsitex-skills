# Obsitex: write a thesis in Obsidian, get a LaTeX PDF

**[Obsitex](https://www.obsitex.com/?ref=claude-directory)** is a web app that turns your
Obsidian notes into a professionally typeset PDF, with numbered chapters, figures, citations
and a table of contents.

[Open the app](https://www.obsitex.com/?ref=claude-directory) · [See a sample thesis (PDF)](https://www.obsitex.com/sample/sample-thesis.pdf) · [Free template, no AI needed](https://www.obsitex.com/?start=templates&ref=claude-directory)

This plugin holds two skills. They set up your thesis or paper as an Obsidian vault and stay
with you while you write it, so that the Markdown you produce converts cleanly to LaTeX and
PDF.

## What the two skills do

**`obsitex-init` sets up the vault.** Start it with `/obsitex:obsitex-init` in the folder where
the project should be created. A short interview asks about your document (thesis or paper,
language, how deep your outline goes, whether chapters live in folders), then writes a
complete project: folders, a skeleton manuscript with real headings, a bibliography file, and
a `00 Document Setup.md` that carries the LaTeX preamble and the conversion settings. It only
runs when you call it.

**`obsitex-assistant` helps while you write.** It starts on its own whenever you ask how to
format something (a table, an image, a citation, a footnote, a cross-reference) or when text
is about to be written into a manuscript file. It answers with Markdown the converter actually
understands, which is not always the Markdown Obsidian renders.

## What you need

- **A Claude that can work in a folder on your computer:** Claude Code, or Cowork on your
  computer. The skills write files into your project folder.
- **Obsidian** for writing, and the **[Obsitex web app](https://www.obsitex.com/?ref=claude-directory)**
  for turning the vault into a PDF.
- **Two Obsidian plugins, recommended:** Flexplorer (by kh4f) keeps your files in document
  order, Folder notes (by Lost Paul) shows a chapter folder as one entry. The skills do not
  install them. At the end of the setup, `obsitex-init` shows you where to install them in
  Obsidian (Settings, Community plugins, Browse). The vault works without them.

## Privacy, support and security

The skills are instructions for your AI tool. They contain no program code, install nothing,
and use no passwords, keys or accounts. Here is everything they make your AI tool touch.

**On your computer**

- **Your project folder.** `obsitex-init` creates the vault there. Inside its `.obsidian`
  folder it writes two small files: the starting file order for Flexplorer
  (`plugins/flexplorer/data.json`) and the list of add-ons to switch on
  (`community-plugins.json`). It writes no other Obsidian settings and no plugin code.
  `obsitex-assistant` reads and edits the notes, the settings note and the bibliography file
  of that vault. It reads the vault's attachment setting (`.obsidian/app.json`) and keeps
  Flexplorer's file order up to date when a note is added, moved or renamed. Only if you ask
  it to move the project into another vault of yours does it write in that vault too.
- **Whether Obsidian is running.** Before it changes the file order or reads the cursor, the
  assistant checks the list of running programs for Obsidian, because Obsidian then updates
  the order by itself.
- **The cursor in Obsidian**, only when you point at a spot ("here", "at my cursor", "the
  text I selected"). The assistant uses Obsidian's own command line (`obsidian eval`), which runs a short piece of JavaScript inside
  your open Obsidian. That piece checks the vault path, reads where the cursor stands in the
  open note, and inserts the new text there. The new text goes through a temporary file in
  your session's scratch folder or the system temp folder, which is deleted afterwards.
  Obsidian's command line is off until you switch it on. Without it, the assistant asks you
  where the text should go.
- **The cursor in VS Code**, only with the extension Obsitex for VS Code. That extension
  writes the cursor position to `~/.obsitex/cursor.json`, and the assistant reads this one
  file. Nothing else in your home folder.

**Leaving your computer**

- **Your AI tool.** The notes the assistant reads and writes are part of your conversation
  with it, as with any skill, and are handled under your AI provider's terms. The skills send
  nothing anywhere else on their own.
- **doi.org**, only when you ask to cite a DOI. The assistant asks doi.org for the BibTeX
  entry of that DOI, so the reference comes from the publisher's data and not from the AI's
  memory. Only the DOI is sent.

You install the two recommended Obsidian plugins yourself, in Obsidian, from their authors.

Questions and bugs: [open an issue](https://github.com/gregyelapa/obsitex-skills/issues) or
write to support@obsitex.com. Please report security problems by email, not in a public issue.

## Licence

MIT, see [LICENSE](LICENSE).
