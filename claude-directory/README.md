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

The skills read and write files only in the folder where you start them. They run no programs
of their own and install no code. They contact the internet in one case only: when you ask
`obsitex-assistant` to cite a DOI, it asks doi.org for the BibTeX entry of that DOI, so the
reference comes from the publisher's data and not from the AI's memory. Only the DOI is sent.
Nothing from your notes leaves your computer.

Questions and bugs: [open an issue](https://github.com/gregyelapa/obsitex-skills/issues) or
write to support@obsitex.com. Please report security problems by email, not in a public issue.

## Licence

MIT, see [LICENSE](LICENSE).
