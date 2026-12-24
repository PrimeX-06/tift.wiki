# tift documentation

This guide covers **tift 0.5.0**, bundled with the [VS Code extension](VS-Code) **0.1.8**. See the [release notes](https://github.com/PrimeX-06/tift/releases/tag/v0.5.0).

tift formats LaTeX documents, bibliographies and TeX package sources. To see what it would change in a paper, run `tift --diff main.tex`. To try a snippet in your browser, open the [playground](https://primex-06.github.io/tift/#playground).

## First steps

1. Install the executable and preview your first file. [Getting started](Getting-Started)
2. Compare the output for your kind of source. [Formatting examples](Formatting-Examples)
3. Save the settings you want to share in a project `tift.toml`. [Configuration setup](Configuration-Guide)

## Formatting features

| When working on… | What tift can do |
|---|---|
| [Document structure and prose](Formatting) | Indent lists and environments, wrap paragraphs, and lay out command options. |
| [Tables](Table-Alignment) | Line up source cells using the column specification, including wide characters and spanning cells. |
| [Mathematics](Math-Formatting) | Space operators, keep scripts attached, break long displays and align equation pairs. |
| [Graphics and trees](Formatting#graphics-and-trees) | Separate TikZ paths, indent loops and subtrees, and align inline plot data. |
| [Bibliographies](BibTeX) | Align fields, choose an entry order, or clean up selected metadata across a `.bib` file. |
| [Algorithms and package code](Code-Formatting) | Indent pseudocode and expl3 definitions, and format documentation inside docstrip sources. |
| [Custom and literal syntax](Supported-Syntax) | Recognize package syntax, protect literal text and skip a region by directive. |

## Tools and reference

| Task | Guide |
|---|---|
| Select files, preview a diff or check changed lines | [Command line](CLI) |
| Look up a setting or its default | [Configuration reference](Configuration) |
| Format on save or check a repository in CI | [VS Code](VS-Code) · [Editors and repository checks](Editor-Integration) |
| Use declarations from a main file or local package | [Project context](Project-Context) · [Local definitions](Source-Analysis) |
| Explain an unexpected edit or investigate a slow run | [Troubleshooting](FAQ) · [Cache and tracing](Cache-and-Tracing) · [Performance](Performance) |
| Embed or build tift | [Rust library API](Library-API) · [Building from source](Development) |
