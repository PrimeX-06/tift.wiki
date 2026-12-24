# Supported syntax and protection

Look up the file extension first, then the package or environment. A recognized header keeps its options, dimensions and other arguments attached to the opening command. The body can then use prose, math, table or literal formatting as appropriate. Use [formatting controls](#formatting-controls) to preserve a particular block.

## File types

File extensions are recognized without regard to letter case. Explicit files, directory scans and `--stdin-filename` use the same selection.

| Source | Extensions |
|---|---|
| Documents and drivers | `.tex`, `.ltx`, `.drv` |
| TikZ and PGF fragments | `.tikz`, textual `.pgf`. Directory scans skip binary PGF images. |
| Packages, definitions and font declarations | `.sty`, `.def`, `.cfg`, `.fd` |
| Classes, class options and KOMA-Script letter options | `.cls`, `.clo`, `.lco` |
| BibLaTeX styles, languages and data models | `.bbx`, `.cbx`, `.lbx`, `.dbx` |
| Bibliography data | `.bib` |
| Classic BibTeX styles | `.bst` |
| MakeIndex styles | `.ist` (quoted strings retain spaces, escapes and line breaks) |
| Documented TeX and font definitions | `.dtx`, `.fdd` |
| Docstrip installation scripts | `.ins` |

Definition and style files receive package source handling, including internal `@` names. `.fdd` receives documented source handling with comment margins, docstrip guards and `macrocode` boundaries. File-specific settings remain available through normal path overrides.

## Package families

| Family | Representative coverage |
|---|---|
| Quotations | csquotes `displayquote`, `displaycquote`, foreign-language and hyphenation-aware display variants; citation, attribution and punctuation arguments stay in the environment header while quotation text remains formattable prose |
| Tables and math | `tabular`, `tabular*`, long tables, amsmath, mathtools, tabularray, NiceArray/NiceMatrix, `tikzcd`, and TikZ matrix bodies |
| Drawing | PGF/TikZ paths, literal foreach, PGFPlots including static error-bar options, pgfgantt, common diagram utilities, PSTricks/PGF environments |
| Code and literal data | verbatim, FancyVerb/fvextra, listings, minted, moreverb, tcolorbox code factories, PythonTeX, newverbs, codehigh, scontents, filecontents, luacode/luadraw, and algorithmic/algpseudocode |
| Code layout | Algorithm2e statements, expl3 definitions, variants and callbacks, l3keys and kvoptions definition bodies; `.dtx` and `.ins` docstrip source layout |
| Commands and branches | Complete xparse signatures and processors, etoolbox patches and hooks, iftex/ifpdf/ifxetex/ifluatex switches and xifthen tests |
| Layout and floats | minipage, adjustbox, framed/mdframed, wrapfig, multicol, paracol, titlesec heading spacing, subcaption/subfig, caption headers, textpos positioned text, fancybox wrappers |
| Typography and annotations | epigraph, lettrine, relsize, makecell, pifont, cancel, diagbox, marginnote, nicefrac/xfrac, ulem, afterpage and manyfoot setup |
| Lists and documents | standard lists, Fitch subproofs, struktex diagrams, supported theorem wrappers, Beamer/ltx-talk, exam-zh, ElegantBook/ElegantPaper/ElegantNote |
| Bibliography and indexing | natbib `citet/citep/citeauthor/citeyear` and biblatex citation/declaration signatures; makeidx, imakeidx, splitidx, indextools, index, idxlayout, showidx |
| References and terminology | varioref, zref-user, xr-hyper, glossaries, glossaries-extra, acro, acronym, prettyref, fancyref, bibunits |
| Language, theorem and review tools | babel, polyglossia, translations, environ, thmtools, ntheorem, thmbox, todonotes, changes, fixme |
| Scientific notation and proofs | siunitx, chemformula, chemfig, ebproof, bussproofs, mathpartir, interval, derivative, diffcoeff, unicode-math, witharrows, equation helpers, and physics2 matrices |
| Visual and scientific source | OCG layers, animation frames, chemistry reactions, Feynman diagrams, supported raw plotting readers |
| CJK authoring | ctex, xeCJK, xeCJKfntef, xpinyin, zhnumber, zhlipsum, CJK, CJKfntef, CJKnumb, and luatexja-fontspec |

Coverage applies to documented literal forms. Package loading context, local redefinitions, explicit rules, and protection constrain the selected behavior. The [source registries](https://github.com/PrimeX-06/tift/tree/main/src/packages) list recognized package commands and environments.

For example, `displaycquote` keeps its notes, citation key and punctuation in the opening header. The quotation body can then use ordinary paragraph wrapping. In an Xy-pic `\xymatrix`, alignment marks stay inside the matrix even when it appears in an outer table. [Quotation example](Formatting-Examples#csquotes-quotation-headers) · [Table specifications and spans](Table-Alignment)

## Typography and positioned text

`textblock` and `textblock*` retain `{width}[reference position](coordinates)` before their body. `makecell` and `thead` support stars and alignment options; `multirowcell` and `multirowthead` retain row count, offset and alignment. `diagbox` accepts two or three braced labels. `marginnote` reads `[left text]{right text}[vertical offset]`, and `sfrac` reads `[instance]{numerator}[separator]{denominator}`.

`cancel`, `nicefrac` and `sfrac` follow their surrounding text or math mode. Mathematical contents receive operator spacing, while prose punctuation retains its authored spelling. `mathlarger`, `mathsmaller` and `cancelto` have mathematical arguments. Nested explicit formulas remain formattable inside cell, epigraph and note text.

`dinglist`, `dingautolist`, `Pilist`, `Piautolist` and `epigraphs` receive list indentation. `afterpage` code, page box definitions, underline settings and footnote hooks retain delayed contents. Manyfoot setup commands have fixed signatures; generated footnote stream names can use explicit `syntax.commands` rules.

### CJK fonts and annotations

CJK font declarations retain leading and trailing font options. Pinyin, Chinese numeral, and CJK font commands keep their settings together while their text arguments remain available for formatting. CJK, CJK*, and pinyinscope environments retain their headers, and xeCJKfntef/CJKfntef annotations preserve nested prose and formulas.

## Package arguments and context

Exercise and date commands from xsim and datetime2 retain setup data and date fields. Import and subfiles paths retain their contents. Scientific commands distinguish equation style settings, rule labels, and matrix templates from mathematical operands.

Reference commands distinguish label and file operands from printed text, even
when optional notes precede the label or options follow a text argument.
Glossary and acronym declarations retain stored settings. Direct descriptions,
link text, review notes and translation branches remain available for ordinary
text and nested formula formatting. `acronym` bodies receive list indentation;
`bibunit` keeps its bibliography style header attached.

Scientific commands separate literal number, unit, chemical formula and font
settings from mathematical arguments. Derivative switches, embellishments and
evaluation delimiters use the shared argument grammar. Proof commands distinguish
text boxes from mathematical statements. WithArrows options and arrow labels
retain their separate roles, including repeated leading options.

Loaded packages and the enclosing environment resolve shared command names.
For example, `siunitx`'s `\qty` takes number and unit operands, and ebproof's
short `\hypo` / `\infer` forms acquire their proof meaning inside `prooftree`.
Conflicting or conditional package loading produces a located warning and
preserves the affected call. Local redefinitions and explicit syntax settings
take priority.

## Literal regions

Verbatim environments, inline `\verb`, `\lstinline`, supported minted commands, and configured raw regions preserve their content. Raw code factories such as `\newminted`, `\lstnewenvironment`, and supported tcolorbox listing declarations can introduce additional literal environments.

With their defining packages loaded, `forestexample` (forest-doc), `numVblock` (numberedblock), `codeexample` (the PGF manual), sim-os-menus terminal listings, and `ebnf` (naive-ebnf) preserve their example or grammar bodies. In URL wrappers, a braced `\path` argument retains its literal path when `url` is loaded and TikZ is absent.

The `fancyvrb-ex` environments `Example`, `CenterExample`, `SideBySideExample`, `PCenterExample`, and `PSideBySideExample` preserve their recorded source. Their option and coordinate headers remain attached to the environment. This retains indentation used by `gobble` and the exact code displayed in a compiled document.

Local environment definitions that activate `\obeyspaces`, `\obeylines`, or supported category-code changes protect their affected invocations. Definitions inside expl3 regions participate in the same source-order and scope rules. Redefinitions can restore ordinary formatting; definitions in inactive or literal content do not change later calls.

Moreverb's raw `listing` uses package context; minted's listing float receives normal layout. Embedded `\directlua` and `\latelua` retain source whitespace. Physics delimited matrix arguments remain opaque to outer cell and row scans. Inside `filecontents` and `filecontents*`, the default formats `.bib` payloads. With `embedded.filecontents = "supported"`, a recognized extension selects its formatter, including `.tex`, `.sty` and `.bst`. [Embedded file settings](Configuration#embedded-files). Unsupported extensions and unresolved filename macros keep their original contents.

### Embedded music

LilyPond environments and the `\lily` / `\lilypond` recording commands retain their embedded music source. A fixed-signature local wrapper can inherit this protection when source analysis proves that every parameter occurrence stays inside an established recording argument. Parameters passed to delayed TeX hooks retain normal TeX syntax, including formattable mathematics.

Literal `\lynewenvironment` declarations supply the custom music environment's header and recording semantics. Existing environment wrappers converted with `\lyenv` retain their argument data, and `\lysetverbenv` stores its opening and closing code as data. Local scopes, redefinitions, and uncertain conditional definitions determine which recording rule applies at each invocation.

## Formatting controls

When migrating to 0.5.0, replace `% tex-fmt: off`, `% tex-fmt: on` and `% tex-fmt: skip` with the corresponding `% tift:` directives in TeX and BibTeX. The old prefix now marks ordinary comments.

```tex
% tift: off
  literal source stays here
% tift: on

  preserve this line % tift: skip

% tift: skip
  preserve the next physical line
```

Use a space after `%` and after `tift:`. Both `off` and `on` lines are protected. Regions can nest, and an unmatched `off` protects the rest of the file. A trailing `skip` preserves its own line. A standalone `skip` preserves the next line and, when that line opens an environment as below, the entire environment through its matching end. Markers inside literal code remain data.

```tex
% tift: skip
\begin{quote}
      Keep this indentation.
\end{quote}
\begin{quote}
  This quotation uses the configured indentation.
\end{quote}
```

For custom raw commands and environments, use `protect` and `syntax` configuration. Name arrays replace defaults, so retain built-ins needed by the project. Replacements with `scope = "all"` can deliberately change protected contents.

## Macros and conditionals

Collected environments from `\NewEnviron` / `\RenewEnviron`, theorem factories
such as `\declaretheorem` and `\newboxtheorem`, and supported Acro and derivative
command factories publish their declared argument boundaries. A call uses the
declarations visible at its own source position. Local scopes restore previous
bindings, and local project imports become effective at their loader.

Reference and translation conditionals keep their printable alternatives
visible. Definitions and package loads inside an unevaluated alternative remain
uncertain, including global assignments. An ordinary source redefinition can
replace a built-in conditional meaning.

Literal xparse declarations retain their complete signatures: mandatory and optional arguments, defaults, stars and token switches, embellishments, custom delimiters, verbatim arguments, environment bodies, and processors. The same argument boundaries apply to local declarations, imported project declarations, and explicit `syntax.commands` or `syntax.environment-arguments` signatures. Default values and processor code retain their source tokens.

Braced xparse verbatim arguments can contain nested braces. Text-font commands such as `\emph` also accept a single unbraced token. In Beamer, beamerarticle, and ltx-talk contexts, text-font commands and `\label` recognize overlay specifications. The contents of `\addtocontents` are treated as delayed code.

Natbib citations accept their two optional notes and citation-key argument. Subcaption's `subfigure`, `subtable`, and `subcaptionblock` retain `[position][height][inner position]{width}` before their content. Etoolbox patch and hook commands retain their target/search/replacement/inserted code; immediate success and failure branches remain available for formatting.

L3keys and kvoptions declarations retain delayed definition values and their complete argument boundaries. Engine switches from iftex, ifpdf, ifxetex, and ifluatex have unknown runtime outcomes during source formatting; their alternatives receive structural branch handling. Xifthen `ifthenelse` tests keep the test expression together with two branch arguments.

Safe LaTeX definition bodies receive indentation while text and reflow-sensitive layout remain protected. Primitive and complex definitions receive conservative protection. `protect.format-macro-bodies = false` preserves every body exactly.

Known literal conditionals include `\iftrue`, `\iffalse`, `\ifnum`, `\ifdim`, `\ifodd`, and integer `\ifcase`. Literal numeric operands, dimensions, `\unless`, and supported aliases constrain inactive branches. Exact listings switches such as `\lst@ifdisplaystyle` retain both possible branches unless a local assignment determines their meaning. Unknown outcomes retain the smallest interval needed for possible structures to agree. Active source still receives structural validation.

Literal constructed command names and zero-argument macro values support bounded inference. The [source model](Source-Analysis#syntax-trees-and-macro-forwarding) can also follow simple parameterized wrappers that forward a single call. General macro expansion, registers with unknown values, arbitrary execution, and complex dynamic package loading require explicit syntax or protection. Recognized expl3 regions receive dedicated formatting by default; `code.expl3 = false` preserves them. Dynamic catcode regions remain conservatively protected and may produce warnings. See [code and docstrip formatting](Code-Formatting) for options and examples.

## Current limits

- Source analysis covers bounded literal syntax; full TeX execution and arbitrary expansion are outside the implementation.
- Complex macro-generated table grammar, loop headers, or arguments can require explicit signatures and protection.
- Project discovery covers local imports, with bounded cycles and expansion; installed TeX search-path resolution and `\import` need additional configuration.
- Regular expressions use Rust engines with bounded enhanced features. Executable Perl replacements and full Perl regex compatibility are outside the implementation.
- YAML configuration and complete command-line compatibility with other formatters are outside the configuration interface.
- Formatting checks cover source behavior; semantic layout across every package combination requires document compilation and review.

Use `--diff` to inspect changes, `--trace-detail` to identify the formatting stage, and focused name rules or literal regions for custom grammars. [Troubleshooting](FAQ) provides practical diagnosis steps.
