# Maths

Formulas: what reaches LaTeX, typed symbols inside a formula, `$` in prices, what is not
supported yet, and turning text into a formula.

> The general rules are in `obsitex-conventions.md`. This file gives the details. The backtick
> trap, which also bites formulas written in backticks, is in `text-formatting.md`.

## What reaches LaTeX

`$…$` inline and `$$…$$` display (on one line, see "Not supported in formulas yet") go to LaTeX
as written: Obsidian maths *is* LaTeX. One
exception: **a typed symbol inside a formula becomes its LaTeX command** (since 22.12.2026,
about a thousand symbols). `$μ ≤ 5$` reaches LaTeX as `$\mu \leq 5$`, `$x²$` as `$x^{2}$`,
`$x ∈ ℝ$` as `$x \in \mathbb{R}$`. Before, pdflatex stopped at the first such symbol and Build
PDF gave no PDF. Nothing is replaced inside `\text{…}`, and nothing in running text.

A symbol the converter cannot translate stays as typed, and the conversion result warns with the
symbols in the message ("A formula holds a symbol Obsitex cannot translate: ° -> …", code
92310). Measured 22.12.2026:

| Typed in a formula | What happens | Write instead |
|---|---|---|
| `°` (`$20°$`) | no error, but the PDF shows "20ř" | `$20^{\circ}$` |
| a word with an umlaut or ß (`$Größe = 5$`) | warning 92310, and the PDF shows "Grö„e" | `$\text{Größe} = 5$` |
| `µ` as a unit (`$5 µm$`) | no warning, but "μm" comes out slanted like two variables | `$5\,\text{µm}$`, or the unit in running text: 5 µm (both upright) |

When you write a formula yourself, still write the command (`\alpha`, `\le`): it reads the same
in Obsidian and needs no translation.

**Typed symbols in running text are a different matter.** Outside `$…$` nothing is translated:
a Greek letter, `≤` or a subscript digit there is a LaTeX error. Build PDF stops at it, and
where a PDF is still made the character is missing (`not-supported.md`, "Typed characters that
go missing"). Put it in a formula.

## Prices do not break formulas

A `$` pair only opens a formula when all three hold:

1. no space after the opening `$`
2. no space before the closing `$`
3. no digit after the closing `$`

A formula also ends at the end of the line at the latest. "costs $5, plus $10" survives as
text because of rule 3. **Obsitex behaves exactly like Obsidian here:** what the author sees
as a formula in the preview becomes one in the PDF. To be certain, write `\$`.

## Not supported in formulas yet

Obsidian shows all of these right. The PDF does not. Measured 22.12.2026 with the preamble of
the templates:

| Written | What happens | Write instead |
|---|---|---|
| `$$` on a line of its own, the formula on the lines below, `$$` again (the usual way in Obsidian) | **no error, no warning**: the PDF prints `$$`, the formula and `$$` as plain text | the whole formula on **one** line: `$$a = b + c$$` |
| `\begin{align}…\end{align}` inside `$$` | the build stops: `Erroneous nesting of equation structures` | `aligned` instead of `align`, all on one line: `$$\begin{aligned} a &= b + c \\ d &= e \end{aligned}$$` |
| a number with `\tag{1}` | the build stops: `\tag not allowed here` | a ` ```latex ` block holding `\begin{equation}`, the formula with `\label{eq:name}`, and `\end{equation}`. It gets a number, and `` `\cref{eq:name}` `` in the text prints "Equation (1)". Obsidian shows the block as code: say so |
| `\cancel{x}` | the build stops: `Undefined control sequence` | add `\usepackage{cancel}` to the preamble |
| `\ce{H2O}` (chemistry) | the build stops: `Undefined control sequence` | `$\mathrm{H_2O}$`, which needs no package; or add `\usepackage[version=4]{mhchem}` to the preamble |

- **The first row is the dangerous one**, because nothing reports it. Before converting, look
  for lines that hold nothing but `$$`: each one is this case. Join the formula into one line.
- A package goes into the `latex-preamble` block of `00 Document Setup.md`, with a `%` comment
  saying what it is for, and you tell the user (`obsitex-conventions.md`, "Never add a package
  silently"). Build PDF and Overleaf both have `cancel` and `mhchem`.

## Turning text into a formula, by request

The card "Turn text into a formula" marks a passage that holds a formula, a unit or a symbol:
typed as plain text (`H2O`, `m2`, `10^6`), pasted from Word (`𝑦 = 𝑎 + 𝑏𝑥`, `α ≤ 0.05`) or
described in words ("the fourth root of x plus one"). Write it so it shows right in Obsidian
**and** in the PDF. Measured 25.10.2026, all of these in one PDF without an error:

| What it is | Write | Why |
|---|---|---|
| Chemical formula | `$\mathrm{H_2O}$`, `$\mathrm{CO_2}$` | `\mathrm` keeps the letters upright; plain `$H_2O$` sets them slanted like variables |
| Unit | `m$^2$`, `m$^3$` | only the exponent is a formula, the unit stays text |
| Power of ten | `10$^6$`, `10$^{-3}$`, `2.5 $\times$ 10$^{6}$` | more than one character after `^` or `_` needs braces |
| Variable with an index | `$x_1$`, `$x_n$` | slanted is right for variables |
| Greek letter, sign | `$\alpha$`, `$\le$`, `$\sqrt{2}$`, `$\sqrt[4]{x+1}$` | typed in running text, they go missing in the PDF (`not-supported.md`); inside `$…$` Obsitex translates most of them, but the command is clearer |
| Formula pasted from Word | rewrite it with plain letters, `$y = a + bx$` | Word's slanted letters (`𝑦`, U+1D466) go missing in running text; inside `$…$` Obsitex turns them into plain letters |
| A whole equation standing alone | `$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$`, a blank line before and after | centred on a line of its own |

- **Only the formula goes between the `$`.** The words around it stay text. In a sentence it
  stays in the sentence (`$…$`); standing alone as its own paragraph it gets `$$…$$`.
- **Described in words: the formula replaces the words.** "the growth follows the fourth root of
  the sum of x and one" becomes "the growth follows `$\sqrt[4]{x+1}$`"; the words "the fourth
  root of the sum of" go. Found on the VM 25.10.2026 (TZ04): the words stayed and only `x + 1`
  became a formula, while the report claimed a root. Then say in words what the formula now
  says, so the user can check it, and make sure it matches what is in the note. If the
  description allows two readings ("the fourth root of x plus one": of x + 1, or of x and then
  plus 1), ask before you write.
- `±`, `×`, `°`, `²`, `³` typed as text come out right. Inside a formula Obsitex translates
  `±`, `×`, `²`, `³` itself, but not `°`: write `^{\circ}`.
- The `$` rules above apply: no space after the opening `$` or before the closing one.
- A formula on its own line gets **no number** like "(1)", and a link cannot point at it. Only a
  ` ```latex ` block gives a number ("Not supported in formulas yet").

Obsidian shows the formula set when the cursor is outside it, and the LaTeX while the cursor is
in it. The backtick form `` H`\textsubscript{2}`O `` also comes out right in the PDF, but Obsidian
shows it as code; use it only where a formula is not wanted.
