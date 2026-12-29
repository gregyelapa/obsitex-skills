# Maths

Formulas: what reaches LaTeX, typed symbols inside a formula, `$` in prices, display formulas
(`$$`, also over several lines), numbers and references, struck-out terms and chemistry
(`\cancel`, `\ce`), and turning text or a picture into a formula.

> The general rules are in `obsitex-conventions.md`. This file gives the details. The backtick
> trap, which also bites formulas written in backticks, is in `text-formatting.md`.

## What reaches LaTeX

`$…$` inline and `$$…$$` display go to LaTeX as written: Obsidian maths *is* LaTeX. Only the
frame of a display formula changes (`\[ … \]`, see "Display formulas"). One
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

## Display formulas

A display formula stands centred on a line of its own. Since the Obsitex app of 22.12.2026 (N127)
the PDF shows it the way Obsidian does, in every way Obsidian accepts it:

```
$$
a = b + c
$$
```

- `$$` on a line of its own, the formula below, `$$` again: the usual way, and the one Obsidian's
  own command for a math block writes. Text may also stand on the `$$` lines (`$$a = b` on the
  first line, `c = d$$` on the last), and the whole formula may stand on one line.
- A blank line inside the formula does not end it. No blank line is needed before or after it.
  Without one, the text after the formula goes on in the same paragraph, as in Obsidian.
- It works in a list item: the formula lines indented like the item's text, **directly under the
  item's line, with no blank line between**. With a blank line, the PDF ends the item there and
  sets the formula outside the list (the same as an indented paragraph, `lists.md`, N100; measured
  22.12.2026). It also works in a quote and in a callout (every line starts with `>`).
- **A number, and a reference to it:** see "Numbering a formula" below. `$$` alone gives no number.
- **An environment inside `$$` works:** `align`, `gather`, `equation`, `multline`, `flalign`,
  `alignat`, each also with `*`. The formula must be nothing but that one environment. **The PDF
  numbers the lines of `align`, `gather`, `equation` and the others without `*`; Obsidian shows no
  numbers.** With `*` there are none in the PDF either. Say so when you write one, and ask
  whether the user wants numbers. `aligned` and `split` give one block without a number in both.
- In a table cell a `$$` formula comes out in display size inside the line. `\tag` and the
  environments above do not work there.

**Warning 92320: "A line opens a formula with $$ and no line below closes it -> the PDF prints
these lines as text".** A line that starts with `$$` and holds no second `$$` opens a formula.
It ends at the first line below that ends with `$$`. Here none follows: Obsidian shows the rest
of the note as one formula, and the PDF prints the lines as plain text. The message names the
line of the opening `$$`. The fix is in the note: close the formula with `$$` at the end of its
last line, or on a line of its own. Words after the closing `$$` on the same line keep it from
closing (`$$ where x is …` does not close): put them on the next line.

## Numbering a formula

**When the user asks for a number, write one that counts by itself:** `equation` inside `$$`.
Nobody has to say "that counts by itself". A number typed by hand is wrong as soon as a formula is
added above it, and a thesis keeps growing.

```
$$
\begin{equation}
a = b + c \label{eq:name}
\end{equation}
$$
```

- **What the PDF shows** (measured 29.12.2026, all three templates): with chapters the number
  begins with the chapter, (3.1), (3.2), then (4.1); without chapters (1), (2), (3).
- **Refer to it** with `` `\cref{eq:name}` `` in the text, in single backticks. It prints "Equation
  (3.1)", in a German document "Gleichung (3.1)", from another note as well. A `[[link]]` cannot
  point at a formula. Write `\label` only for a formula the text refers to, each name once.
- **Tell the user:** Obsidian shows the formula without its number, and the reference as code. Both
  are right in the PDF.
- **Several lines, one number:** `aligned` inside `equation`, the `\label` after `\end{aligned}`.
  `align` numbers every line.

**`\tag{1}` prints exactly what stands in it, in Obsidian and in the PDF, and never counts.** Use
it only when

- the document already numbers its formulas with `\tag{…}`. Look before you write the first number:
  search the manuscript for `\tag{`. Then go on in the same way with the next free number, and say
  in one sentence that you can change all of them to numbers that count by themselves. Do not
  change them unasked.
- the user wants one fixed sign or number, for example `\tag{*}`, or wants to see it in Obsidian.

Never mix the two in one document: `\tag` does not move the counter, so the PDF can show (1) twice.

## Struck-out terms and chemistry (`\cancel`, `\ce`)

Since the Obsitex skills 1.99.6 (22.12.2026) the preamble of every template loads two more
packages. Both commands then work in Obsidian and in the PDF:

| Write | Shows | Line in the preamble |
|---|---|---|
| `$\frac{\cancel{2}x}{\cancel{2}y}$`, also `\bcancel`, `\xcancel`, `\cancelto{0}{x}` | the term struck out | `\usepackage{cancel} % strike out a term in a formula: \cancel{x}` |
| `$\ce{H2SO4}$`, `$\ce{SO4^2-}$`, `$\ce{2H2 + O2 -> 2H2O}$`, `$\ce{N2 + 3H2 <=> 2NH3}$` | chemical formula, ion, reaction arrow | `\usepackage[version=4]{mhchem} % chemical formulas and reactions: \ce{H2O}` |

- **A vault made before 1.99.6 lacks these lines.** There `\cancel` or `\ce` stops the build
  (`Undefined control sequence`). Before you write one, look in the `latex-preamble` block of
  `00 Document Setup.md`. If the line is missing, add it right after the `esint` line, exactly as
  in the table, and tell the user (`obsitex-conventions.md`, "Never add a package silently").
- Write the arrows the way mhchem expects them, for example `->` and `<=>`.
- Measured 22.12.2026: a document that does not use the two commands comes out the same with the
  packages, page for page. Build PDF and Overleaf have both packages.

## Turning text into a formula, by request

The card "Turn text into a formula" marks a passage that holds a formula, a unit or a symbol:
typed as plain text (`H2O`, `m2`, `10^6`), pasted from Word (`𝑦 = 𝑎 + 𝑏𝑥`, `α ≤ 0.05`) or
described in words ("the fourth root of x plus one"). Write it so it shows right in Obsidian
**and** in the PDF. Measured 25.10.2026, all of these in one PDF without an error:

| What it is | Write | Why |
|---|---|---|
| Chemical formula | `$\mathrm{H_2O}$`, `$\mathrm{CO_2}$` | `\mathrm` keeps the letters upright; plain `$H_2O$` sets them slanted like variables. It works in every vault; where the preamble loads mhchem, `$\ce{H2O}$` is shorter ("Struck-out terms and chemistry") |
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
- A formula on its own line gets **no number** unless the user asks for one ("Numbering a
  formula").
- **A formula from a picture** (a screenshot, a photo of handwriting) pasted into the chat: write
  the formula, never embed the picture. Then say it in words, so the user can compare it with the
  picture. If a sign could be read in two ways, name it (measured 29.12.2026, printed and
  handwritten).

Obsidian shows the formula set when the cursor is outside it, and the LaTeX while the cursor is
in it. The backtick form `` H`\textsubscript{2}`O `` also comes out right in the PDF, but Obsidian
shows it as code; use it only where a formula is not wanted.
