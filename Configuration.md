# Configuration reference

## Document roots and source encodings

**Experimental.** Use `[project]` in a project configuration. When tift loads personal (global) settings, it skips the entire section, including encodings, and warns on stderr once per contributing file. Other global settings still apply. A local config can extend personal settings and declare its own `[project]` section.

```toml
[project]
mains = ["main.tex", "slides/talk.tex"]
encoding = "UTF-8"

[project.encodings]
"archive/" = "GBK"
"archive/japanese/" = "Shift_JIS"
"archive/japanese/revised.tex" = "UTF-8"
```

`tift init` can generate `mains`. Each path is relative to the config that declares it, including in an `extend` chain. A `% !TeX root` comment wins even for an undeclared root. Otherwise a main owns itself; the first main that includes a chapter owns it. Unreachable files are independent. Omit `mains` to inherit it; `[]` clears it and restores automatic resolution. `project` is unavailable inside overrides.

Encodings are optional and handwritten. A trailing `/` denotes a recursive directory rule; other paths select individual files. An explicit `--encoding` takes precedence. Otherwise priority is file header, exact file rule, explicit loader encoding, longest matching directory, project encoding, then normal detection. Files retain their encoding and BOM when rewritten. A named UTF-8 editor buffer with a project encoding rule stays UTF-8 on stdin/stdout. Use `--trace` to inspect the effective input encoding.

Find the setting for the part of the source you want to change. Field names use kebab case. Run `tift --dump-config` to print the built-in settings as TOML, or `tift --show-config main.tex` to see the values used for a particular file. [Configuration setup](Configuration-Guide)

| Task | Settings |
|---|---|
| Format document text | [Indentation](#indentation) · [Prose and sentences](#prose-and-sentences) · [Comments](#comments) |
| Format commands and environments | [Command arguments](#command-argument-layout) · [Structural line breaks](#structural-line-breaks) |
| Format technical material | [Table alignment](#alignment) · [Formulas](#formula-layout) · [TikZ paths and loops](#tikz-paths-and-loops) · [Trees](#tree-source-layout) |
| Format bibliographies or package sources | [BibTeX and BibLaTeX](#bibtex-and-biblatex) · [Code and docstrip](#code-and-docstrip-layout) |
| Describe custom syntax and literal content | [Syntax and protection](#syntax-and-protection) · [Project declarations](#project-declaration-context) |
| Change file output | [Whitespace and line endings](#whitespace-and-output) · [Replacements](#replacements) |
| Choose project files and settings | [File selection and inheritance](#file-selection-and-inheritance) · [Cache settings](#cache-settings) |

## Indentation

| Field | Default | Behavior |
|---|---|---|
| `indent.style` | `"spaces"` | `"spaces"` or `"tabs"` |
| `indent.width` | `2` | Spaces per level; valid range is 1–256 |
| `indent.preamble` | `false` | Format structural indentation inside the preamble |
| `indent.maximum` | unset | Limit total indentation columns; tabs count as `indent.width` |
| `indent.categories.<category>` | category defaults | Indentation rule for a structural category |
| `indent.fitchproof` | `true` | Indent balanced subproofs in the Fitch package's `fitchproof` environment |
| `indent.algpseudocode` | `true` | Indent matched control flow inside an `algorithmic` environment |
| `indent.beamer-onslide` | `true` | Indent text following standalone `\onslide` declarations in ordinary Beamer frames |
| `indent.beamer-columns`, `indent.beamer-overprint` | `true` | Indent standalone columns and overlay declarations |
| `indent.pgfplots-panels`, `indent.bibliography-items` | `true` | Indent panel bodies and existing lines in bibliography items |
| `indent.rules.<name>` | name defaults | Rule for a named environment, command, item, or special block |

Each rule accepts `additional`, `width`, and `indent`. `additional = false` suppresses the block's extra indentation. `indent` supplies a literal whitespace unit and accepts spaces and tabs. A name rule takes precedence over its category rule. `document` defaults to `additional = false`; command and ordinary group category wrappers also have no additional level, while their argument bodies receive their own level.

Categories are `environment`, `verbatim`, `command`, `mandatory-argument`, `optional-argument`, `group`, `named-group`, `key-value`, `condition`, `loop`, `tikz-path`, `item`, `heading`, and `special`. Math delimiters use special blocks named `displayMath`, `inlineMath`, `$`, or `$$`. BibTeX entry indentation uses the `bibtex` category and the entry type as its name.

## TikZ paths and loops

`whitespace.tikz = true` normalizes spacing in recognized paths, options and PGF expressions and aligns path elements. It also allows long option lists and child branches to wrap. Set it to `false` to disable this pass. The separate `breaks.tikz-paths` switch enables width-based path splitting and defaults to `false`.

TikZ paths use `tikz-path` for continuation indentation and structural break settings. Path command names such as `draw` and `node` accept individual overrides. The default separates complete statements at their outer semicolons; options, coordinates and node text keep their internal syntax. `[indent.categories.tikz-path] additional = false` disables the extra continuation level. An explicit `[breaks.categories.tikz-path]` rule replaces automatic path boundaries; setting `begin` and `after` to `"preserve"` retains their original line boundaries.

Recognized `\foreach` loops use category `loop` and name `foreach`. Each loop adds one level, including consecutive nested loop headers. Its paired brace body shares the loop's indentation unit. `indent.rules.foreach` takes precedence over `indent.categories.loop`; `additional = false` suppresses the loop's extra level.

TikZ `\foreach` data lists use `arguments.foreach-lists`. The default `"preserve"` retains their authored layout. `"auto"` expands lists exceeding `wrap.columns`. `"expand"` puts literal records on separate lines. Slash-separated records, tuples, grouped values, and compact ranges retain their boundaries. See [TikZ loop examples](Formatting-Examples#foreach-data-lists).

## Alignment

Alignment defaults to enabled for common table, matrix, and aligned math environments. Package defaults include starred tables, xtab/supertabular variants, tabularray, NiceTabular/NiceArray/NiceMatrix, subarrays, multlined/gathered fragments, extended alignat environments, fenced small matrices, and `tikzcd`. TikZ `\matrix` command bodies also use default matrix alignment. The exact command parser keeps options, node names, and positions in the header and aligns the final brace body. A named `alignment.rules.<name>` entry enables a custom environment or another supported named block and can override individual options.

| Field | Default | Behavior |
|---|---|---|
| `enabled` | `true` | Enable the alignment pass |
| `width` | `"display"` | Measure Unicode display columns. Select `"graphemes"` to count grapheme clusters. |
| `environments` | built-in list | Array of environment names |
| `delimiter` | `'&'` | Regex for a cell separator |
| `row-break` | `'\\\\\*?|\\tabularnewline\*?'` | Regex for a row terminator |
| `delimiter-group`, `row-break-group` | unset | Capture group containing the separator; consumed context is preserved |
| `regex-engine` | `"enhanced"` | `"rust"` linear regex or `"enhanced"` with lookaround/backreferences |
| `backtrack-limit` | `1000000` | Enhanced regex backtracking budget |
| `spaces-before`, `spaces-after` | `1` | Spacing around delimiters |
| `spaces-before-row-break` | `1` | Spacing before row terminators |
| `align-equation-labels` | `true` | Align trailing labels in supported equation environments within `wrap.columns` |
| `align-decimals` | `true` | Align decimal mantissas in supported numeric columns |
| `align-by-section` | `false` | Measure table sections independently |
| `wrap-rows` | `false` | Fold wide table rows at outer cell boundaries using `wrap.columns` |
| `tikzcd-arrows` | `true` | Put multiple outgoing arrows of a diagram node on separate lines |
| `align-row-terminators` | `true` | Align eligible row terminators |
| `align-last-row-terminator` | `true` | Include the final row terminator |
| `align-content-after-row-break` | `false` | Align content after row terminators |
| `spaces-after-row-break` | `1` | Spacing before trailing content |
| `format-children` | `true` | Format nested eligible alignment blocks |
| `column-spec` | `"preserve"` | `"auto"` expands wide column preambles; `"expand"` puts each logical column on its own source line |
| `nested-environment-indent` | `"structural"` | Use structural indentation for nested alignments. `"hanging"` measures from the inline `\begin` column. |
| `allow-full-span-overflow` | `true` | Allow a full-width `\multicolumn` row to extend beyond the data columns. Set `false` to widen the columns to fit it. |
| `multicolumn` | `true` | Count logical spans in `\multicolumn` cells, including with uniform justification |
| `short-rows` | `"align"` | `"align"` or `"preserve"` |
| `justification` | `"columns"` | Literal column-spec alignment by default; uniform cell `"left"`, `"right"`, or `"center"` alignment |
| `delimiter-justification` | `"left"` | `"left"`, `"right"`, or `"center"` alignment of variable-width separator matches |
| `dont-measure` | `[]` | Cell patterns omitted from width measurement |
| `dont-measure-rows` | `[]` | Row patterns omitted from measurement |
| `dont-measure-literals` | `[]` | Exact cell strings omitted from measurement |
| `dont-measure-largest` | `false` | Exclude the largest measured cells |

All fields above belong under `[alignment]`. A named rule accepts the corresponding partial options. Field names are exact; unknown spellings produce a configuration error. See [table column specification layout](Table-Alignment#column-specification-layout) for a complete example of `column-spec`.

`alignment.enabled = false` disables the alignment pass. An explicit `environments` array replaces the default selection; named rules can enable or disable individual supported blocks. The name `matrix` controls both matrix environments and TikZ matrix command bodies. Quote starred names in TOML:

```toml
[alignment.rules.matrix]
enabled = false

[alignment.rules.'tabular*']
enabled = false
```

Source declarations redefining `\matrix`, or an explicit `syntax.commands.matrix` entry, preserve custom matrix command bodies unless a named alignment rule explicitly selects them. `format-children = false` preserves nested eligible blocks while allowing outer alignment. Literal regions and protected macro bodies keep their protection. See [default table and matrix alignment](Formatting) for examples.

Known package environments redefined in the current source retain their custom alignment layout by default. An explicit named alignment rule can select the environment. Wrapper environments such as `NiceMatrixBlock`, `subequations`, and `spreadlines` provide scope for their contents; their child matrices and equations use their own alignment rules. For `tikzcd` with an alternative cell separator, such as `ampersand replacement=\&`, configure that separator with a named `delimiter` rule.

Comments, escaped separators, nested groups, literal spans, and child environments are opaque while locating top-level delimiters. Marked blocks such as `%* \begin{tabular}` / `%* \end{tabular}` retain their markers.

The default `justification = "columns"` aligns source cells according to each table's literal column preamble. `l/L`, `c/C`, and `r/R` choose left, center, and right alignment; `p{...}`, `m{...}`, and `b{...}` use left alignment. `X/Q` default to left and `S/s` numeric columns to center across supported table families. Complete literal local column declarations override these defaults. The parser accepts `*{n}{...}` repetition, vertical rules, and `>`, `<`, `@`, and `!` modifiers while preserving their TeX bodies. Horizontal `l/c/r/j` and `halign` options inside `X[...]` and `Q[...]` select their source justification. Tabularray reads `colspec={...}` from the inner options and applies row, column, and cell settings in source order. Top-level `SetCell/SetRow/SetColumn/SetRows/SetColumns/SetCells` overrides use logical coordinates and span-aware measurement. Known table/array header signatures locate the exact preamble after placement, width, and delimiter arguments.

In this mode, `\multicolumn{n}{spec}{content}` occupies its logical span and uses a supported one-column override. Unknown overrides retain the span and use the starting column's alignment. Unknown column arity, malformed or excessive repetition, unsupported column definitions, and custom environment signatures use left alignment for that preamble. Complete literal local column aliases retain their inferred horizontal alignment. Arbitrary TeX macros in column specifications are preserved without expansion. A named rule can select uniform alignment for one table family:

```toml
[alignment.rules.tabular]
justification = "left"
```

## Prose and sentences

| Field | Default | Behavior |
|---|---|---|
| `wrap.description-mode` | `"inline"` | Keep the body beside its label. `"hanging"` starts the body on an indented line. `"auto"` aligns short labels and moves longer ones above the body. |
| `wrap.paragraph-mode` | `"inline"` | `"hanging"` aligns wrapped title lines in `\paragraph` and `\subparagraph` with the start of the title. `"auto"` applies that layout to multiline or over-width titles. |
| `wrap.mode` | `"preserve"` | `"preserve"`, existing-line wrapping `"wrap"`, overflow carry `"stable"`, joining `"unwrap"`, or merge-then-wrap `"rewrap"` |
| `wrap.columns` | `88` | Shared layout width, including indentation |
| `wrap.prefer-sentence-ends` | `true` | On overflow, prefer a nearby sentence ending, then a Chinese comma, semicolon, or colon |
| `wrap.strategy` | `"greedy"` | Use `"balanced"` to choose breaks across a whole paragraph when wrapping is active. Both strategies respect multilingual word boundaries and punctuation. |
| `wrap.keep-reference-names` | `true` | Keep a reference name such as `Figure` with the following literal `\ref` |
| `wrap.keep-number-units` | `true` | Keep plain quantities such as `250 ms` and `37 °C` together |
| `wrap.avoid-lone-last-word` | `false` | Keep the last two English words together when they fit on a continuation line |
| `wrap.stage` | `"before"` | `"before"` or `"after"` text-layout stage |
| `wrap.prose-commands` | `[]` | Additional command names eligible at the start of prose lines |
| `wrap.text-commands` | unset | Use safe built-in ordinary-text parameter selection during wrapping; an explicit list limits selection and `[]` disables it |
| `wrap.break-chars` | `[]` | Additional single characters after which width-triggered prose breaks are allowed |
| `wrap.collapse-spaces` | `true` | Collapse ordinary horizontal whitespace during reflow |
| `wrap.begin-pattern` | unset | Regex defining eligible prose block starts |
| `wrap.end-before-pattern` | unset | Regex before which a prose block ends |
| `wrap.follow-pattern` | unset | Regex matching the preceding line's end |
| `wrap.separator` | `""` | Use source line endings, or explicit LF/CRLF/comment separators |
| `wrap.long-words` | `"overflow"` | Keep long words intact, or `"break"` at grapheme boundaries |
| `sentences.enabled` | `false` | Split prose at sentence boundaries |
| `sentences.preserve-line-breaks` | `true` | Retain existing line breaks within a sentence; `false` permits joining outside an active wrap stage |
| `sentences.stage` | `"before"` | Sentence-layout stage |
| `sentences.abbreviations` | common English abbreviations | Array replacing the built-in abbreviation list |
| `sentences.begin-pattern` | unset | Regex selecting a following sentence start |
| `sentences.end-pattern` | built-in punctuation | Regex selecting sentence endings |
| `sentences.indent` | `""` | Whitespace added to separated sentence lines |
| `sentences.exclude-pattern` | unset | Exclude matching prose blocks from sentence changes |

Custom text regexes use the linear engine when supported and the enhanced engine otherwise, with a backtracking limit of 1,000,000. Invalid patterns are rejected when compiling configuration. Inline math, literal content and unsupported command arguments remain atomic. Known ordinary-text parameters may wrap at existing ASCII whitespace; this text pass preserves short captions, color metadata and filename contents. The separate argument pass can expand selected option lists. Comment-suppressed source connections retain their spacing semantics.

Register custom prose commands with `prose-commands = ["mytext"]`; a leading backslash and a trailing star are accepted. Names match complete commands and supplement the built-in prose command list. `begin-pattern` can also explicitly qualify a custom command. Input paragraphs and generated continuation lines share this eligibility check.

For `break-chars = ['-']`, a long `alpha-beta-gamma-...` string can break after a hyphen when it exceeds the width. A tight source boundary receives `%` before the newline, preserving the original TeX text without an added space. Existing generated boundaries remain in place during wrapping. Nested arguments, math, and literal spans remain atomic at these tight punctuation breaks. Each entry must be one non-whitespace character; TeX syntax characters such as `%` and `\` are rejected. The generated `%` is outside the prose display-column budget, so a source line can exceed that budget by one character. `unwrap` removes empty line-end `%` comments and joins the following prose without introducing whitespace. Existing whitespace before `%` is retained. Comments containing text, escaped percent signs, control-word boundaries, and paragraph boundaries retain their meaning.

`wrap.mode = "rewrap"` or `--rewrap` joins eligible old prose lines in each paragraph, then wraps the result at `wrap.columns`. Blank paragraphs, list items, structural blocks, comments containing text, protected regions, and multiline math/argument atoms keep their boundaries. Safe empty line-end `%` seams retain TeX word adjacency when joined. The mode also joins eligible old lines in selected ordinary-text arguments such as captions, preserving their blank paragraph boundaries. With sentence splitting enabled, old physical line boundaries are removed and each generated sentence boundary is retained during wrapping. `comments.wrap = true` applies the same merge-then-wrap behavior to matching comment-only paragraphs.

With `comments.wrap = true`, long trailing comments keep the code and first `%` in place and continue on comment-only lines using the same indentation and marker. Existing comment line boundaries remain in place during wrapping. Empty comments, changed markers, and changed indentation end the paragraph. A standalone short trailing comment retains its source bytes. `abc% explanation` continues to connect `abc` tightly to the next source line.

Prose line breaks are preserved by default, including Chinese prose mixed with inline math. `wrap.columns` and `--wrap-width` only set the target width; enable reflow with `wrap.mode = "wrap"` / `--wrap`, or `wrap.mode = "rewrap"` / `--rewrap`. For example, `tift --rewrap --wrap-width 88 paper.tex` joins old prose lines and wraps them at 88 columns. Structural environment line breaks have their own configuration below. See [the prose behavior comparison](Formatting) for the width calculation and a mixed Chinese example.

`wrap.mode = "wrap"` or `--wrap` keeps existing prose line boundaries and wraps only lines that exceed the width. Sentence splitting preserves sentence-internal old line boundaries by default, including when wrapping is also enabled. With sentence splitting alone, set `sentences.preserve-line-breaks = false` to permit joining them; an active wrap stage independently retains the boundaries it receives. The stages run in order, and an active final text stage carries forward wrapping or sentence layout enabled before it. Command parameter wrapping inherits the same column budget; known ordinary-text parameters and `includegraphics` option lists have conservative automatic selection, while unsupported syntax retains its source layout. See [wrapping refinements](Formatting) and [nested argument layout](Formatting).

## Command argument layout

Argument layout operates on selected brace arguments of commands such as `\pgfkeys`, `\tikzset`, and `\pgfplotsset`, or explicitly selected optional bracket arguments. Defaults preserve their layout unless an active width constraint requires expansion.

| Field | Default | Behavior |
|---|---|---|
| `arguments.mode` | `"auto"` | `"auto"`, `"preserve"`, or explicit `"expand"` |
| `arguments.commands` | `pgfkeys`, `tikzset`, `pgfplotsset`, common package key-setting commands, and expl3 key lists | Selected command names without a backslash |
| `arguments.split-commas` | `true` | Expand at commas owned by the selected argument |
| `arguments.split-equals` | `false` | Allow a break after the first top-level equals in an item |
| `arguments.align-consecutive` | `false` | Align argument columns in adjacent standalone calls of the same command |
| `arguments.graphics-paths` | `"auto"` | Expand multiline path lists and lists exceeding `wrap.columns`. Also accepts `"preserve"` and `"expand"`. |
| `arguments.listings-literate` | `true` | Put each listings literal substitution on a separate line |
| `arguments.align-equals` | `true` | Align assignment operators in multiline literal key/value lists. Each command can override this setting. |
| `arguments.rules.<name>.mandatory-argument` | Inherits built-in selection | Zero-based mandatory brace argument index, below 256; omit it to inherit selection |
| `arguments.rules.<name>.optional-argument` | unset | Select a zero-based optional bracket argument instead, below 256; requires a known signature or explicit optional syntax |

Omit both selectors to inherit the command’s built-in selection. An explicit rule accepts at most one selector. Named rules also accept `mode`, `split-commas`, `split-equals`, and `align-equals` as overrides. A named rule selects its command even when absent from `commands`. Built-in key lists such as `\pgfkeys` and package options use `wrap.columns`. For other selected arguments, `wrap`, `stable`, and `rewrap` enable width-based expansion. `align-equals` can align existing multiline assignments. `preserve` retains layout. `expand` explicitly selects multiline layout.

See [aligning key/value assignments](Formatting-Examples#aligning-keyvalue-assignments) for input and output using `align-equals`.

With `wrap`, `stable`, or `rewrap`, `includegraphics` and its starred form use their first optional argument as an automatic key/value layout target. The budget includes the command prefix and text after the selected group. Filenames retain their content. To select the option group in an explicit rule, set `optional-argument = 0`. A `preserve` rule disables automatic expansion. Nested selected command arguments are laid out from the inside out. Explicit `expand` requires an available comma or enabled equals break. Indivisible items retain their layout.

```toml
[wrap]
mode = "wrap"
columns = 60

[arguments]
split-equals = true

[arguments.rules.customkeys]
mandatory-argument = 1
```

With built-in settings and `--wrap-width 25`, `\pgfkeys{alpha={one}, beta={two}, gamma={three}}` becomes:

```tex
\pgfkeys{%
  alpha = {one},
  beta  = {two},
  gamma = {three}%
}
```

Expansion considers the command prefix, indentation, Unicode display width, tab stops, and suffix on the closing line. Equals breaks apply only when the individual item exceeds the selected width, or when `expand` explicitly forces them. Nested groups, optional groups, math, escaped punctuation, and literal spans own their contents and keep their internal separators. The value continuation uses the selected argument's structural indentation. Long atomic values can still exceed the budget.

Tight generated boundaries use `%` to preserve TeX token spacing. Empty comments can be reprocessed at a narrower width when doing so preserves token boundaries. Comments containing text, blank paragraphs, and empty-comment boundaries that separate a control word from following letters retain their argument layout. Explicit `syntax.commands` arity and optional-argument settings limit argument selection. Eligible nested command arguments are rendered from the inside out, with each command's own layout rule. Custom rules select declared brace or optional bracket groups; arbitrary command execution and unbraced parameter grammars require explicit syntax and retain conservative handling.

## Structural line breaks

| Field | Default | Behavior |
|---|---|---|
| `breaks.pgfplots-tables` | `true` | Align literal whitespace-separated inline data in `\addplot table` and `\addplot3 table` |
| `breaks.pgfplots-named-tables` | `true` | Align existing rows of literal named `\pgfplotstableread` tables |
| `breaks.pgfplots-coordinates` | `false` | Put literal plot coordinates on separate lines |
| `breaks.split-cmidrules` | `false` | Keep consecutive same-row `\cmidrule` commands together. Enable for one rule per line. |
| `breaks.tikz-paths` | `false` | Split long drawing paths using `wrap.columns` |


`breaks.enabled` defaults to `true`. Ordinary environments use `body = "line"`, `end = "line"`, and `row = "line"`. Their default begin placement follows structure: known block environments start a source line, and box environments such as `tabular` and `minipage` start a line inside block containers such as `table` and `figure`. Math fragments, command arguments, alignment cells, unknown environments, and locally redefined environments keep their external adjacency. Eligible following captions start a source line; other `after` boundaries are preserved. `row` applies after complete top-level `\\` and `\tabularnewline` terminators, including their star and `[spacing]` modifiers. Brace groups retain their internal row layout, while nested explicit environments use their own row rule. The `document` environment preserves rows by default, as does text outside environments. Loops and table rules use the defaults described below; other structural categories have no built-in boundary changes. Rules live in `breaks.categories.<category>` and `breaks.rules.<name>`. A name rule takes precedence over its category; an explicit category rule takes precedence over built-in defaults. Each selected rule supplies its own boundary values, with unspecified values set to `"preserve"`.

### Floats and captions

The complete `\caption{Title}` before a `tabular` inside a float gets a plain source line break. Bare control words also permit a plain break because TeX discards their following whitespace. Tight text or an unknown argument-bearing command gets `%` before the new line to preserve spacing. Caption signatures identify the exact argument endpoint, and literal redefinitions in declarations or wrapper bodies disable that paragraph assumption. Explicit `begin = "preserve"`, `begin = "line"`, and `begin = "comment-line"` override automatic placement. See [environment placement examples](Formatting).

Eligible environment endings followed by an exact `\caption`, `\captionof`, or `\subcaption` command, including starred forms, put the caption at the ending environment's indentation level. The rule uses the same structural eligibility as automatic begin placement. Locally redefined or explicitly configured caption commands use an empty comment at tight boundaries to retain spacing. Explicit environment name or category rules control `after` placement and take precedence over this default. See [environment endings and captions](Formatting).

### Loop boundaries

Recognized loops default to `begin = "line"`, `body = "line"`, `end = "line"`, and `after = "line"`, with `row = "preserve"`. Tight inserted boundaries use empty comments to preserve TeX whitespace. A loop body's first top-level semicolon closes an unbraced loop; braces and consecutive nested loops use their parsed scope. To retain loop boundaries and choose a smaller indentation unit:

```toml
[breaks.categories.loop]
begin = "preserve"
body = "preserve"
end = "preserve"
after = "preserve"

[indent.categories.loop]
width = 2
```

`breaks.rules.foreach` and `indent.rules.foreach` override their category settings. `syntax.foreach = false` disables dedicated loop recognition while general formatting remains active.

### Table rows and rules

Row boundaries run before indentation and independently of column alignment. To retain compact matrix rows while still splitting the header and closing token:

```toml
[breaks.rules.matrix]
body = "line"
end = "line"
row = "preserve"
```

Trailing comments stay with their row. Modifier lookahead accepts whitespace and comments across physical lines, and stops at a blank paragraph. Unknown or locally redefined environments use an empty comment for a new boundary tightly adjacent to text. See [row boundary examples](Formatting) for the source comparisons and checks.

Complete table rules at the top level of an eligible table receive boundaries before the command and after its arguments. Recognition covers standard rules, booktabs rules and trims, hhline/makecell rules, longtable header/footer markers, and tabularray-specific rule arguments. For example, `\cmidrule[.3pt](lr){1-2}` stays together, and a following `{a}` remains the first cell. Nested groups and command arguments retain their own layout.

Table-rule `begin` and `after` boundaries inherit the containing environment's `row` mode. Use the `table-rule` boundary category to choose their placement independently, or the exact command name for one rule:

```toml
[breaks.categories.table-rule]
begin = "preserve"
after = "preserve"

[breaks.rules.cmidrule]
begin = "line"
after = "line"
```

Named command settings take precedence over the category. An environment's `row = "preserve"` preserves automatic table-rule boundaries when no explicit table-rule boundary setting applies; a named or `table-rule` category rule can override that default. Global `breaks.enabled = false` disables the pass; alignment remains separately configurable. Literal source, same-source redefinitions, explicit command syntax, and `filecontents` constrain automatic rule recognition. Table rules keep the containing environment's indentation level.

### Boundary rules and values

Set `breaks.enabled = false` to disable all structural boundary changes. `--modify-line-breaks` enables the pass when configuration has disabled it. To retain the source boundary layout for one environment:

```toml
[breaks.rules.matrix]
body = "preserve"
end = "preserve"
```

| Boundary | Position |
|---|---|
| `begin` | Before the opening token |
| `body` | After the complete environment header; after the opening token for other block kinds |
| `end` | Before the closing token |
| `after` | After the closing token |
| `row` | After a complete top-level row terminator and its modifiers |
| `else-begin`, `else-after` | Before/after a conditional `\else` |
| `or-begin`, `or-after` | Before/after a conditional `\or` |

Boundary values are `"preserve"`, `"join"`, `"line"`, `"comment-line"`, `"blank-line"`, and `"reset-blank-line"`. Comment-owned newlines and protected contents constrain edits that could change source meaning.

### Environment headers

Recognized environment headers include optional positioning, widths, and column specifications. For example, the default body boundary follows all of `\begin{tabularx}{\linewidth}[t]{lc}`. Ordinary `matrix` has no header arguments, so its first `{a}` or `[a,b]` remains in the body; `matrix*[r]` keeps `[r]` in the header. Existing newlines and comments inside a header are retained.

Built-in package signatures describe the complete ordered header. Examples include two optional arguments for `multlined`, a mandatory alignment specification for `subarray`, a token-adjacent final option for NiceArray/NiceMatrix, and a parenthesized configuration for `forest`. The first bracketed forest tree belongs to the body. Known column specifications stay protected during structural scanning, including nested definitions and conditionals, so column-template syntax keeps its original bytes.

Subcaption's `subfigure`, `subtable`, and `subcaptionblock` use the complete `ooom` header: optional placement, height and inner placement, followed by the mandatory width. For example, `\begin{subfigure}[t][3cm][c]{0.46\linewidth}` stays together before the body boundary. `subcaptiongroup` and `subcaptiongroup*` have no header arguments. Explicit `syntax.environment-arguments` entries and recognized local environment definitions take precedence.

OCG, animation, graphics and science environments have built-in ordered headers. `ocg` uses `ommm`, `ocmd` and `animateinline` use `om`, and chemmacros reaction environments use token-adjacent `O`. A spaced `[Na]` starts reaction content. `pgfpicture` selects four mandatory legacy dimensions when its first token is a brace, and zero parameters otherwise. Delayed animation begin/end hooks remain argument data. Plural `reactions` and `psmatrix` receive default alignment; drawing and chemistry bodies stay outside prose wrapping. Raw Asymptote, Gnuplot and OCG-table readers preserve package-specific end boundaries and honor scoped redefinitions. The full registry and examples are in [graphics and science environments](Formatting).

The commands `\subfigure`, `\subtable`, and `\subfloat` keep up to two optional list-entry/caption arguments opaque to outer table and row scans. `\subcaptionbox` keeps its optional list entry, required caption and optional width/inner-position arguments opaque; its starred form omits the list entry. Their final content argument remains available for ordinary group and nested-environment formatting. Recognized local redefinitions and explicit `syntax.commands` entries control these defaults. Explicit literal command protection can preserve the whole invocation.

An explicit literal `\documentclass{elegantbook}`, `elegantpaper`, or `elegantnote` selects the common environments defined by that class. Modern ElegantBook fancy theorems keep optional braced and bracketed titles, an exact `\label` token, and the optional braced label in the header. Starred variants omit the label slots. `mode=simple` and the `simple` alias select amsthm optional titles, as used by Paper and Note. Book's `custom` consumes one mandatory title; its introduction, problemset, and change wrappers supply list context while `syntax.infer-list-environments` is enabled. Existing item lines and their continuations use ordinary item indentation; explicit item boundary rules control added line breaks.

Class grammar inference skips protected or nested fake declarations and respects local environment redefinitions and explicit `syntax.environment-arguments` settings. External `\PassOptionsToClass` and top-level `\ekv` Book settings use conservative handling. The library does not inspect external class files or infer their versions. Older ElegantBook releases with mandatory title and label arguments require explicit settings.

Under normal catcodes, the built-in boundary policy for unknown environments uses `"comment-line"` at tightly adjacent body/end boundaries to preserve TeX whitespace semantics. Existing whitespace uses a normal line break. Explicit name or category rules use their requested modes. The outer TeX passes preserve environments listed in `protect.file-contents`. For `filecontents` and `filecontents*`, [embedded file settings](#embedded-files) select which payloads receive formatting. Dynamic tokenization requires source protection. See [environment boundary behavior](Formatting) for examples and semantic checks.

## Syntax and protection

`syntax.items` and `syntax.list-environments` define list commands and their eligible environments. `syntax.conditions` adds conditional command names. `syntax.headings.<name>` defines `level` and whether the heading body adds indentation. `syntax.commands.<name>` accepts `arguments`, `optional-arguments`, `signature`, `verbatim`, and `preserve-body`. `signature` supplies a complete xparse argument specification and replaces the legacy argument fields. Defaults and processor bodies retain their source tokens.

```toml
[syntax.commands.annotate]
signature = 's t! e{^_} O{default} >{\TrimSpaces} D(){none} m'
```

### Primitives and conditionals

TeX primitives receive handling specific to their operands. `\string`, `\meaning`, `\ifx`, `\ifdefined`, `\ifprimitive`, and `\let` read their token data. `\noexpand` suppresses structural recognition for a consumed control sequence; ordinary braces retain their grouping role. `\if` and `\ifcat` precisely consume two direct character operands; control-sequence operands requiring expansion receive conservative handling. `\futurelet` reads its assignment target as data, while its two lookahead tokens remain in the input for execution. Braced `\detokenize` and `\showtokens` data, and the target and parameter tokens in definition headers, retain their data role. Adjacent inline formulas such as `$a$$b$` are recognized with the current math state.

Literal `\loop...\repeat` closes its final unfinished conditional. Groups and conditionals can finish in either order. Known `\iftrue`, `\iffalse`, literal `\ifnum`, `\ifdim`, `\ifodd`, and literal-integer `\ifcase` preserve every skipped branch as opaque source. Skipped branches can contain unbalanced math, groups, and environments; their nested conditional tokens are still matched. Active branches receive normal structural validation. `\unless` inverts known outcomes, including numeric comparisons. Signed decimal, octal, hexadecimal and literal character integers are recognized. Literal dimensions use TeX scaled-point conversion. Unknown numeric operands retain dynamic structural analysis. Recognized `\let` aliases use their active bindings, including local scope; assignments under unknown conditions retain unknown meanings.

For a condition whose result is unknown, branches choosing different environments preserve the smallest interval until the possible structural stacks agree again. Independently balanced branch environments remain visible for layout. Unclosed math, mismatched environments, invalid groups and extra conditional terminators remain errors in active or unresolved content and after preserved intervals. An unknown `\ifcase` expression, such as `\ifcase\count0`, retains this conservative behavior. A literal number immediately followed by a macro or comment is also unknown, since TeX may continue reading the number. Whitespace, a direct nonnumeric character, or primitive `\relax` confirms the literal endpoint.

`\csname...\endcsname` can construct known conditionals from literal names and known zero-argument macros whose replacement values contain literal characters. This handling follows definition order, grouping and global definitions. Parameterized macros, unknown commands, and replacements requiring execution remain outside that inference; their unresolved structural boundaries retain conservative error behavior. See [document classes and bibliography support](Formatting) for additional built-in signatures.

`syntax.foreach = true` enables recognition of literal `\foreach` headers with variables, optional keys, and an `in` list. It supports nested braced loops, consecutive loop headers, and unbraced bodies through the first top-level semicolon. Braced `\tikz` execution bodies and the text bodies after complete explicit `\node` and `\matrix` headers admit recursive loop recognition. Options, coordinates, and path-local loops retain their layout. Node operations within a path, macro-generated headers, and ambiguous grammar receive conservative handling. A same-source declaration redefining `\foreach` or an explicit `syntax.commands.foreach` entry disables built-in loop recognition. Set `foreach = false` under `[syntax]` to disable it globally. See [loop behavior](Formatting) for examples.

### Environment signatures

`syntax.environment-arguments.<name>` declares the header arguments for a custom environment or overrides its built-in signature:

| Field | Default for an explicit entry | Behavior |
|---|---|---|
| `optional-arguments` | `false` | Recognize at most one leading `[...]` argument |
| `arguments` | `0` | Number of following mandatory TeX arguments, from 0 to 256 |
| `signature` | unset | Ordered header slots or a complete xparse specification; overrides the legacy field pair |

```toml
[syntax.environment-arguments.custom]
optional-arguments = true
arguments = 2
```

This places the body boundary after `[r]{one}{two}` in `\begin{custom}[r]{one}{two}{body}text`. The `{body}` group remains body content. Mandatory arguments may be brace groups or single TeX tokens. Without an explicit entry, known environments use their built-in ordered signatures; unknown environments recognize at most one leading optional argument and consume no mandatory arguments. To keep an unknown environment's leading `[data]` in its body, use `signature = ""` or set both legacy fields to their defaults in an explicit entry.

Compact environment `signature` values support up to 256 ordered slots: `d` is an optional angle-bracket group such as a Beamer overlay; `m` is a mandatory group or token; `o` is an optional bracket group; `O` is a token-adjacent optional bracket group; `p` is an optional parenthesized group; `g` is an optional brace group; `l` is the exact `\label` token, usually followed by `m` for its argument. `O` can cross comment-suppressed newlines and ignored indentation, while ordinary whitespace separates the option. In compact signatures, `O` carries token-adjacent bracket behavior. Full xparse signatures use `O{default}` for an optional bracket argument with a default value. Missing optional slots leave the cursor in place; a missing `m` stops consumption. A full xparse specification also recognizes `s`, `t<token>`, `e{tokens}`, `E{tokens}{defaults}`, `d<open><close>`, `D<open><close>{default}`, `r/R`, `g/G`, `u{delimiter}`, `v`, `b`, and the `+`, `!`, and `>{processor}` modifiers. Xparse specifications accept whitespace and comments, with at most nine argument values. The formatter identifies argument boundaries and retains defaults and processors; it does not execute processor code. Nonzero legacy `arguments` or `optional-arguments = true` alongside a signature produce a configuration error.

```toml
[syntax.environment-arguments.panel]
signature = 's O{t} D(){auto} m'
```

```toml
[syntax.environment-arguments.mytable]
signature = 'mom'
```

This recognizes all of `{\linewidth}[t]{lX}` as the header of `\begin{mytable}{\linewidth}[t]{lX}`, leaving the following first body group intact. `signature = 'omm'` is equivalent to the legacy example above.

Literal ordinary tcolorbox factories infer a fixed header signature from the current source. The CLI also supplies declarations from supported project inputs, as described below. `\newtcolorbox` and `\renewtcolorbox` support a literal name, an optional numeric parameter count from 0 to 9, and an optional default for the first parameter. `\NewTColorBox`, `\RenewTColorBox`, `\DeclareTColorBox`, and `\ProvideTColorBox` support fixed `m` parameters with at most one leading `o` or `O{default}`. Comments, protected source, macro bodies, and recognized redefinitions constrain inference. An explicit `syntax.environment-arguments` entry takes precedence.

For `\newtcolorbox{custombox}[2][]{title={#1},label={#2}}`, the inferred invocation has one optional parameter followed by one mandatory parameter. Its explicit equivalent is:

```toml
[syntax.environment-arguments.custombox]
optional-arguments = true
arguments = 1
```

Macro-generated names, computed parameter counts, and signatures requiring TeX execution need explicit syntax or protection settings. Literal xparse defaults and processors retain their complete tokens and argument boundaries.

`syntax.infer-list-environments = true` recognizes literal list wrappers declared with `\newenvironment`, xparse environment commands, and enumitem's `\newlist`. Wrappers can refer to other recognized wrappers. A wrapper must open a list at the outer level of its begin body and close it in its end body. Lists inside footnotes and completed nested lists do not classify the surrounding environment as a list. Comments and configured literal regions are excluded. The library analyzes the current source. The CLI uses explicit root and input context when available. For a file with neither a root marker nor a supported literal input, it also reads sibling `.tex`, `.sty`, and `.cls` list declarations, respecting directory ignore rules. This sibling fallback applies to file and named-stdin formatting. Dynamically generated definitions require explicit `syntax.list-environments` entries. Set `infer-list-environments = false` to use only configured list names.

### Patterns and branch blocks

`syntax.command-pattern`, `environment-pattern`, `condition-pattern`, and `item-pattern` constrain or extend structural name matching. `syntax.argument-between` defines accepted separators between command arguments. `[[syntax.special]]` declares `name`, `begin`, `end`, `middle`, `regex`, `nested`, and `verbatim` for custom delimited blocks.

`middle` accepts one delimiter string or an array, using the rule's literal or regex matching. Branch markers return to the matching special block's indentation level, and their following bodies keep that block's extra indentation. Nested blocks, argument contents, math, comments, and protected regions constrain branch ownership. Empty delimiters, begin/end duplicates, and zero-width matches produce errors. Overlapping middle matches at the same position choose the longest match.

```toml
[[syntax.special]]
name = 'algorithmIf'
begin = '\If'
end = '\EndIf'
middle = ['\ElsIf', '\Else']
nested = true
```

Named `breaks.rules.algorithmIf` settings reuse `else-begin` and `else-after` for these branches. `else-after` follows the complete configured middle match; a pattern covering only `\ElsIf` ends before its argument. Use a complete branch-header pattern when applying this boundary, for example `'\\ElsIf\{[^{}]*\}'` for a simple condition without nested braces.

### Protected regions

`protect.environments`, `protect.commands`, `protect.no-indent-blocks`, and `protect.file-contents` replace the corresponding built-in name arrays. Boolean `protect.expl3`, `dynamic-catcodes`, `macro-bodies`, and `inactive-branches` control conservative source protection. They default to enabled.

Format controls use `% tift: off`, `% tift: on`, and `% tift: skip`, with ASCII spaces after the percent sign and colon. `off` preserves through its matching `on`, including both marker lines; nested controls are supported. A trailing `skip` preserves its current line. A standalone `skip` preserves itself and the next physical line. Immediately before an environment opener, it protects the whole environment through its matching end. See the [quotation example](Supported-Syntax#formatting-controls). Verbatim content, macro bodies, and Bib values retain their data role. A Bib field selected by `skip` preserves its complete entry. Compact spellings are ordinary comments. Explicit replacement rules using `scope = "all"` retain their configured whole-source behavior. See [package support](Supported-Syntax) for additional command and environment signatures.

Built-in raw environments include moreverb's `verbatimwrite`, `verbatimtab`, `boxedverbatim` and continuation listings, plus tcolorbox's listing, temporary-write, external-source, and documentation code environments. Literal `\newminted`, `\lstnewenvironment`, `\NewTCBListing`, and comment factory declarations identify additional raw environments and preserve the declaration itself. The inferred names follow source declarations; recognized command or environment redefinitions and explicit `syntax.commands` entries constrain inference.

Inline raw commands include `\verb`, `\lstinline`, `\mintinline`, `\mint`, and `\tcboxverb`. Minted commands keep their language argument before the code delimiter; supported code braces and delimiters preserve the original content. Comment terminators begin at the start of their physical line; trailing ASCII spaces discarded by TeX's input reader are accepted.

The name `listing` uses package context: an explicit top-level moreverb load selects raw code, while minted's ordinary listing float receives normal formatting. Comments, configured raw regions, disabled regions, and recognized inactive branches stay outside package-load inference. Conflicting package loads preserve the ambiguous body conservatively. Source-hidden loads and dynamic declarations require explicit protection configuration. Comment factory bodies retain their physical line layout and use the package's complete-line terminator.

Physics `\mqty`, `\matrixquantity`, `\smqty`, and `\smallmatrixquantity` preserve their brace, bracket, parenthesis, and vertical-bar arguments, including stars. The internal `&` and `\\` tokens belong to those arguments, so outer alignment measures the command as an opaque cell fragment. Local redefinitions and explicit command syntax control this built-in recognition.

With dynamic catcode protection enabled, literal environment definitions in the current file are checked for tokenization-changing commands. Protection propagates through environment wrappers and command dependencies; affected begin/body/end invocation ranges remain intact. The CLI also supplies supported protection declarations from explicit root and input context. External declarations outside that context require explicit protection configuration. See [dynamic environment behavior](Formatting) for the `%` catcode example and the source-level analysis.

`protect.format-macro-bodies = true` applies indentation to structurally safe LaTeX macro definitions. Their contents remain protected from structural boundary changes, prose wrapping, table alignment, replacements, and trailing-space removal. Environment definitions are checked across their paired begin/end bodies. Structurally safe `\def`, `\gdef`, `\edef`, and `\xdef` bodies also receive indentation. Expansion control, dynamic catcodes, nested definitions, and conditional branches crossing definition bodies retain their source. Set `format-macro-bodies = false` to preserve every macro body exactly. Literal catcode assignments remain protected until their standard categories are restored or their local scope ends. Queries and assignments retaining the standard category preserve only the assignment itself. Nested scopes retain their outer category state. Conditions encountered during recovery, unknown assignments, and changes to escape or grouping syntax keep conservative protection through the reliable enclosing scope or EOF. Expl3 regions end at executed `\ExplSyntaxOff` boundaries; occurrences in comments and macro bodies do not end the region.

## Project declaration context

Use `syntax.input-ignore-extensions` to select the suffixes skipped while reading local `\input` and `\include` declarations. An explicit array replaces the default list. An empty array allows every suffix. Local class and package lookup uses its own rules.

To use declarations from the main file when formatting a chapter, place a root comment such as `% !TEX root = ../main.tex` in the chapter. For import resolution, declaration order and custom signatures, see [project context](Project-Context).

## Comments

`comments.wrap` independently reflows comment-only lines and long trailing comments; prose wrapping does not need to be enabled. `comments.align-trailing` aligns consecutive spaced end-of-line comments at the same indentation. Both options default to `false`.

## Whitespace and output

`whitespace.index-page-spacing` uses one space after commas in index page lists. `whitespace.pangu` separates Han characters from adjacent ASCII letters and digits. `whitespace.normalize-punctuation` adjusts prose spacing around dashes, hyphens and directional quotes. All three default to `false`.

`whitespace.remove-trailing = true` removes unprotected line-end whitespace. `whitespace.before-processing` enables an additional cleanup before layout and defaults to `false`. `whitespace.blank-lines` caps consecutive blank lines at 2 by default. Use 0 to remove them or `"unlimited"` to retain them all. Literal source, macro bodies, multiline Bib values and Bib comment entries keep their protected contents.

`output.line-ending` defaults to `"preserve"` and also accepts `"lf"` and `"crlf"`. `output.final-newline` defaults to `"always"`, which ends editable nonempty text with a newline. Use `"preserve"` to keep the original ending or `"never"` to remove trailing newlines outside protected regions.

## Replacements

Each `[[replacements]]` table requires a nonempty `find`. `replace` supplies its replacement. The defaults are literal matching, the `"before"` stage, `"unprotected"` scope, and `enabled = true`.

```toml
[[replacements]]
find = '(?<=\b)colour\b'
replace = 'color'
match = "enhanced"
stage = "after"
scope = "unprotected"
count = 1
backtrack-limit = 1000000
```

`match = "literal"` matches text literally by default. `"regex"` uses Rust regular expressions and `"enhanced"` supports lookaround and backreferences. Regex replacements support capture interpolation such as `$1` and `${name}`. `count` limits matches across the whole file, including separate unprotected spans. Rules execute in declaration order within their stage. `scope = "all"` permits changes to literal/protected contents. `replacement-only = true` or `--replacement-only` runs configured replacement stages without other layout passes.

## BibTeX and BibLaTeX

These options belong under `[bibtex]` and apply to standalone `.bib` files and eligible embedded bibliographies.

| Field | Default | Behavior |
|---|---|---|
| `separate-entries` | `true` | Leave a blank line between regular bibliography entries |
| `compact-strings` | `true` | Group short literal `@string` assignments within `wrap.columns` |
| `wrap-name-lists`, `wrap-related-lists`, `wrap-keyword-lists`, `wrap-values` | `false` | Wrap author/editor lists, related keys, keywords, or concatenated and literal text values at `wrap.columns` |
| `normalize` | `true` | Normalize assignment layout |
| `name-case` | `"preserve"` | Preserve entry-type and field-name case; select `"lower"` or `"upper"` for uniform case |
| `align-fields` | `true` | Align assignments when normalization is enabled |
| `value-delimiters` | `"preserve"` | Preserve values, or use `"braces"` / `"quotes"` for safe literal pieces |
| `field-order` | `[]` | Preserve order, use `["canonical"]` / `["alphabetical"]`, or list preferred fields |
| `sort` | `false` | Enable stable sorting within movable entry groups |
| `sort-by` | `["key"]` | Successive citation-key, entry-type, or field criteria; `-` prefixes descending criteria |
| `pinyin-sort` | `false` | Use pinyin when sorting Chinese names in author-like fields |
| `normalize-chinese-names` | `false` | Write recognized Chinese personal names in family, given order |
| `case-sensitive` | `false` | Case-sensitive sorting when enabled |

Each enabled option under `[bibtex.cleanup]` applies independently. The [cleanup reference](BibTeX#optional-data-cleanup) lists the operations, author limit, and handling of duplicate records.

## Embedded files

Under `[embedded]`, `filecontents = "bibtex"` (default) formats `.bib` payloads. Choose `"supported"` to dispatch by recognized filename extension, including `.bst`, or `"preserve"` to keep the payload as written. [Filename examples](BibTeX#embedded-files)

## Code and docstrip layout

| Field | Default | Behavior |
|---|---|---|
| `code.algorithm2e` | `true` | Expand recognized braced algorithm2e control flow and separate statements |
| `code.body-style` | `"latex3"` | Place opening braces of structured expl3 and algorithm2e bodies. Choose `"latex3"`, `"inline"`, `"newline"` or `"preserve"`. [Body style](Code-Formatting#body-style) |
| `code.expl3` | `true` | Format recognized expl3 code regions and definitions |

`.dtx` and `.ins` files select docstrip layout automatically. Documented TeX margins, guards, and installation preambles retain their roles. The code options also apply to eligible regions in ordinary TeX, style, and class files and include independent switches for algorithm2e and expl3. Dedicated layout protects formula source while laying out code and uses the configured indentation width. Native named indentation, structural breaks, argument layout, and column-spec alignment currently apply to ordinary TeX stages; the docstrip code layer uses the native code printer. See [code and docstrip formatting](Code-Formatting) for coverage and examples.

## Formula layout

| Field | Default | Behavior |
|---|---|---|
| `math.enabled` | `true` | Enable mathematical layout |
| `math.spacing` | `true` | Normalize horizontal whitespace independently of wrapping |
| `math.wrap` | `"break"` | `"preserve"`, `"single-line"`, or width-based `"break"` |
| `math.break-priority` | `[]` | Highest-first operator classes: `relation`, `additive`, `multiplicative`, `binary`; the default prefers breaks between complete equations or inequalities when they fit |

`math.break-priority` rejects repeated classes.

The native math stage applies to eligible formulas in ordinary TeX, style, class, `.dtx`, and `.ins` files. Code layout preserves math as complete units while laying out surrounding statements; the separate math pass then controls their internal formatting. DTX documentation formulas are processed before prose wrapping. INS preambles and postambles remain literal generated-file data. Protected regions retain their contents.

Set `[math] enabled = false` to retain formula-internal spacing and line breaks. Ordinary TeX indentation and outer equation alignment continue to follow their own settings. Long single-formula displays use `wrap.columns` and follow the corresponding named indentation rules. Known binary and relation gaps are normalized and script attachment gaps are tightened. Slash and paired-parenthesis interior gaps are preserved when both sides contain a space. One-sided gaps are removed. Repeated same-line math spaces collapse to one. Script control-word operator gaps retain their authored spacing. See [formula formatting](Math-Formatting) for examples.

## Tree source layout

`trees.dirtree = true` indents existing directory records by their numeric levels.

The default `[trees]` setting `mode = "branches"` splits Forest and qtree branches while keeping short single-child chains together. Set `mode = "expand"` to split these chains too. Set `forest = false` or `qtree = false` to skip layout for that dialect.

See the [forest and qtree examples](Formatting-Examples#forest-and-qtree-trees) for input and output.

## File selection and inheritance

`files.exclude` is an array of Git ignore patterns. `files.threads` supplies a positive worker count. `extend = "path/to/base.toml"` imports one configuration. `[[overrides]]` requires a nonempty array of `files` patterns and accepts regular configuration tables. Nested overrides and `extend` inside an override are rejected.

Array replacement applies to exclusions, override arrays, command lists, abbreviations, and other array fields. Inherited file patterns retain the directory of the file declaring the array. Patterns outside that directory have no match; the global configuration still applies to explicitly selected inputs there.

The nearest `tift.toml` supplies project settings. Use `extend` for shared defaults and `[[overrides]]` for path-specific changes. To see which settings matched a file, run `tift --show-config path/to/paper.tex`. [Discovery, precedence and worked examples](Configuration-Guide)

## Cache settings

| Field | Default | Behavior |
|---|---|---|
| `cache.enabled` | `true` | Reuse eligible results across CLI runs. |
| `cache.directory` | Platform cache directory | Resolve a relative directory from the file declaring it. |

`--cache-dir` resolves relative paths from the working directory. Use `--no-cache` to bypass persistent storage for one run. [Storage locations and tracing](Cache-and-Tracing)
