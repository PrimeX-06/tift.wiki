# Formatting features

Run `tift --diff main.tex` to preview a document with its project settings. With built-in defaults, tift indents nested environments, aligns tables and equations, and keeps existing prose line breaks. The examples below use settings from `tift.toml`.

## Document structure

A nested environment normally adds four spaces. The `document` body stays at the base level. Inside a list, continuation lines sit one level deeper than the item, so you can see which lines belong to it.

To use two spaces throughout a document, set `indent.width = 2`. To change just one environment, give it a named rule. For example, this setting narrows the indentation inside a quotation while nested lists continue to use the project width.

```toml
[indent.rules.quote]
width = 2
```

Structural breaks put an environment body, its closing command, and eligible captions on their own lines. Within a table, complete row terminators keep their spacing arguments. Consecutive `\cmidrule` commands share a line by default. Use `breaks.split-cmidrules = true` to give each rule a line of its own. [Indentation example](Formatting-Examples#nested-indentation-and-list-rules) · [Structural break rules](Configuration#structural-line-breaks)

## Prose and comments

Choose a `wrap.mode` according to how much of a paragraph you want to reflow. The column budget includes indentation.

| Mode | Effect on existing prose |
|---|---|
| `"preserve"` (default) | Keep the author's line breaks. |
| `"wrap"` | Fold each overlong line at the chosen width. |
| `"stable"` | Carry overflowing words onto the next source line, keeping later breaks where possible. |
| `"rewrap"` | Join eligible lines and wrap the paragraph afresh. |
| `"unwrap"` | Join eligible lines into a paragraph. |

For example, `tift --diff --rewrap --wrap-width 88 main.tex` previews paragraphs reflowed to 88 columns. Inline formulas stay together. A reference such as `Section \ref{sec:intro}` and a quantity such as `250 ms` stay together when they fit. An indivisible expression can exceed the width.

Enable `sentences.enabled` to start sentences on separate source lines. Enable `comments.wrap` to include ordinary comments in prose wrapping. Comment markers and list indentation follow the wrapped text, and arara directives keep their lines. [Prose and comment example](Formatting-Examples#text-wrapping-comments-and-sentences)

## Command arguments

Long class and package options, `enumitem` settings and `tcolorbox` options can expand at the column limit. Long author lists can break at `\and`. Frame titles stay on the opening line, and a trailing `%` can preserve an intentional break before a recognized argument.

Long option lists can break at outer commas. For example, tift can put the width and height options of `\includegraphics` on separate lines while keeping the filename together. Commas in a braced value and the body of a PGF `/.code` handler stay inside their original key.

```toml
[arguments]
mode = "auto"
columns = 72
```

With these settings, fitting lists stay compact and overlong eligible lists expand. Use `"expand"` for explicit multiline layout or `"preserve"` to retain the layout of a selected argument. Already multiline lists can align their `=` signs. For custom commands, select the brace or bracket argument by its zero-based index. [Key/value and image examples](Formatting-Examples#nested-keyvalue-and-image-options) · [Argument settings](Configuration#command-argument-layout)

## Tables and mathematics

Table rows align at outer cell separators. By default, `{lcr}` gives the three source columns left, center and right justification. Wide Unicode characters count by display width, and a `\multicolumn` cell occupies its declared span. [Tables and column specifications](Table-Alignment)

Formula layout spaces operators and attaches scripts, so `$x ^ 2+y$` becomes `$x^2 + y$`. Long single-formula displays can break before suitable operators. In multi-equation environments, alignment also lines up the left- and right-hand sides of successive rows. [Mathematics](Math-Formatting)

## Graphics and trees

| Source | Default behavior | Optional layout |
|---|---|---|
| TikZ paths and `\foreach` | Separate complete paths at their outer semicolons and indent each nested loop. | Set `arguments.foreach-lists = "expand"` for one literal record per line. |
| PGFPlots tables | Align literal whitespace-separated data in an inline `\addplot table`. | Set `breaks.pgfplots-tables = false` to keep the authored rows. |
| Forest and qtree | Preserve authored tree line breaks. | Set `trees.mode = "expand"` to put child subtrees on indented lines. |

[Graphics and tree examples](Formatting-Examples#graphics-and-trees)

## Bibliographies and package sources

In a `.bib` file, tift aligns field assignments and keeps the author's field names, citation keys and record order. Choose sorting or data cleanup explicitly when you want to change the records. Classic `.bst` styles have their own layout for top-level commands and function bodies. [BibTeX and BibLaTeX](BibTeX)

For pseudocode and package sources, tift recognizes algorithm blocks, expl3 regions and docstrip guards. Documentation in a `.dtx` file can follow the project's prose wrapping while retaining its `%` margin. [Algorithms and package code](Code-Formatting)

## Whitespace and protection

The defaults remove trailing whitespace outside protected regions, allow up to two consecutive blank lines, and add a final newline to editable nonempty text. Use `output.line-ending` to choose LF or CRLF. [Whitespace and output settings](Configuration#whitespace-and-output)

Use `% tift: off` and `% tift: on` around a block whose spacing matters. Standard verbatim regions already preserve literal content. Project-specific spelling changes can use ordered `[[replacements]]` rules. Their default scope covers unprotected source. [Formatting controls](Supported-Syntax#formatting-controls) · [Replacement examples](Formatting-Examples#literal-and-regex-replacements)
