# Code and docstrip formatting

| Source | What tift formats | Setting |
|---|---|---|
| algorithm2e | Braced loops, branches and statements | `code.algorithm2e` |
| algpseudocode | Indentation between matching opening and closing commands | `indent.algpseudocode` |
| expl3 | Recognized definitions and calls in expl3 regions | `code.expl3` |
| Docstrip | Documentation paragraphs, code regions and installation scripts | `wrap`, `sentences` and `code` |

The three Boolean switches above are enabled by default. The algorithm2e and expl3 code layouts indent with spaces using `indent.width`.

## Body style

`code.body-style` controls the opening brace of recognized structured bodies in both algorithm2e and expl3. To start each such body on a new line, use this setting in `tift.toml`.

```toml
[code]
body-style = "newline"
```

| Value | Opening brace |
|---|---|
| `"latex3"` (default) | Keep short bodies on the call line and move long bodies to the next line. |
| `"inline"` | Keep the brace on the call line. The body can still span multiple lines. |
| `"newline"` | Start the brace on the next line. |
| `"preserve"` | Follow the source placement of the brace. The printer still formats the body. |

## algorithm2e

`code.algorithm2e` selects `algorithm`, `algorithm*`, `algorithm2e`, `algorithm2e*`, `algocf`, and `algocf*`. Known braced control-flow bodies receive structural layout:

```tex
\begin{algorithm}
  \For{$i = 1$}{
    Read $x_i$\;
    Update $s = s + x_i$\;
  }
\end{algorithm}
```

Known calls include `For`, `ForEach`, `ForAll`, `While`, `If`, `ElseIf`, `Else`, `eIf`, and `Repeat`; input/output lines include `KwIn`, `KwOut`, `KwData`, and `KwResult`. Text-mode `\;` separates statements in a confirmed algorithm body. Trailing comments remain attached to their statement. A complete known control-flow call confirms the statement context, allowing ordinary spacing commands in generic algorithm floats to keep their behavior.

The algorithm stage preserves math-mode `\;` and formula source while laying out surrounding statements. The separate `[math]` stage controls formula spacing and line breaks. Current-source redefinitions of core algorithm commands disable dedicated layout for the environment. Dynamically generated command names and custom parameter grammars retain generic TeX handling.

## algorithmic and algpseudocode

Inside `algorithmic`, tift indents matched algpseudocode blocks such as `\If` … `\EndIf` and `\For` … `\EndFor`. The `\Else` and `\ElsIf` lines align with their opening `\If`. The optional line-number header stays attached. Bodies with mismatched blocks or a recognized legacy `algorithmic` package retain their indentation. Set `indent.algpseudocode = false` to preserve the authored body layout.

Stored algpseudocode segments carry validated block indentation across `\algstore` and `\algrestore`, including nested blocks. The formatter leaves an incomplete or ambiguous stored stack in its authored layout.

## expl3

`code.expl3` selects explicit `\ExplSyntaxOn` / `\ExplSyntaxOff` regions and implicit regions introduced by `\ProvidesExplPackage`, `\ProvidesExplClass`, or `\ProvidesExplFile`. Known definition bodies expand with indentation, and calls follow their argument signatures:

```tex
\ExplSyntaxOn
\cs_new:Npn \sample:n #1 {
    \tl_set:Nn \l_tmpa_tl {#1}
    \msg_info:nn {sample} {ready}
  }
\ExplSyntaxOff
```

The printer follows recognized user-defined signatures, including xparse arguments and expl3 variants. It indents nested conditionals, loops and callback bodies according to their argument roles.

The enabled stage uses expl3's ignored source whitespace. Expl3 protection applies when the switch is disabled. Dynamic catcode regions, literal content, configured raw regions, and formatting directives remain protected.

Fixed character-category assignments such as `\char_set_catcode_other:N \%` enter the same scoped protection as primitive `\catcode` assignments. The affected source retains its exact bytes until the enclosing scope restores the category codes.

## Documented source and installation scripts

Directory scans and single-file formatting recognize `.dtx`, `.fdd`, and `.ins`. `.fdd` uses the documented TeX source workflow. DTX parsing preserves documentation margins at column zero, docstrip guards such as `%<*package>` / `%</package>`, and `macrocode` markers. INS parsing uses package-source syntax and normalizes indentation in existing multiline `\generate` bodies:

```tex
\generate{
    \file{sample.sty}{\from{sample.dtx}{package}}
    \file{extra.sty}{\from{sample.dtx}{extra}}
}
```

Preserve layout retains a single-line `\generate{\file{...}{...}}`. Installation preambles and postambles remain literal generated-file data, including their internal spaces and line breaks.

DTX documentation paragraphs use tift's `wrap` and `sentences` options. For example, `wrap.mode = "rewrap"` joins old documentation lines and wraps to `wrap.columns`. Every output line receives a `% ` margin, whose two columns count toward the width budget. Double-percent comments, guards, `macrocode` markers, protected regions, and atomic math keep their boundaries.

Docstrip formats documentation and code separately. Prose settings apply to the `%` documentation margin. The code layer uses `indent.width` and the `code` switches. Named indentation rules, structural break rules, command-argument layout and specification-based cell justification apply in ordinary TeX sources.

Embedded `filecontents` payloads use `embedded.filecontents`. The default `"bibtex"` formats BibTeX payloads. Set it to `"supported"` to format every recognized payload type, or `"preserve"` to retain payload bytes.

In documented code, `ltxdoc` short-verbatim delimiters protect literal characters such as `$`. Arguments to `\DoNotIndex` retain their macro names, and code comments stay with their statements.

### Source listings printed by DocInput

When an `ltxdoc` driver uses `\DocInput` to typeset its own documented source, tift preserves the source printed inside `macrocode`. For example, run `tift --print sample.dtx` on this file:

```tex
%<*driver>
\documentclass{ltxdoc}
\begin{document}
\DocInput{sample.dtx}
\end{document}
%</driver>
% Before: $a+b$.
%    \begin{macrocode}
  \ensuremath{x=y}
%    \end{macrocode}
% After: $x=y$.
```

With default settings, the documentation formulas become `$a + b$` and `$x = y$`. The printed line keeps its two leading spaces and the literal `x=y`.

## Literal code protection

Literal protection covers supported listings, minted, FancyVerb, PythonTeX, newverbs, codehigh, scontents, and tcolorbox readers. Recognized factories can declare custom raw environments and inline commands. Package context selects ambiguous names such as `codebox` and `python`; source redefinitions and explicit syntax rules determine which reader applies. Formatting retains the code body's spaces, special characters, and line breaks.

## Formulas inside code

An algorithm can contain both a statement terminator and a mathematical spacing command spelled `\;`. The code formatter distinguishes the two. Formula spacing and display wrapping are controlled by `[math]`, including in eligible docstrip regions. Set `math.enabled = false` to preserve formula-internal layout. [Formula formatting](Math-Formatting)

Formatting directives and raw regions preserve their internal whitespace. When tift cannot safely lay out a code fragment, it keeps the authored layout. [Supported syntax and protection](Supported-Syntax)
