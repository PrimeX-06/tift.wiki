# Editor and repository integration

The VS Code extension includes the formatter. For other editors, install tift on `PATH`. Whole-document stdin with the actual document path provides file-kind selection, configuration discovery, overrides, and root-comment context.

```sh
tift - --stdin-filename /path/to/main.tex
```

Formatted text goes to stdout and diagnostics to stderr. The virtual path may refer to an unsaved file.

## Visual Studio Code

Use the tift extension for document formatting, selection formatting, and format on save. LaTeX Workshop can still compile and preview documents, and its formatter adapter remains available for existing setups. [Recommended extension setup](VS-Code) · [LaTeX Workshop fallback](VS-Code#latex-workshop-fallback)

## Neovim / Conform

```lua
require("conform").setup({
  formatters_by_ft = {
    tex = { "tift" },
    bib = { "tift" },
  },
  formatters = {
    tift = {
      command = "tift",
      args = { "-", "--stdin-filename", "$FILENAME" },
      stdin = true,
    },
  },
})
```

Add formatting-on-save through your normal Conform setup. Root comments in chapter buffers remain available to tift.

## pre-commit

Add a local hook to `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: tift
        name: tift
        entry: tift --check
        language: system
        types: [file]
        files: '(?i)\.(tex|ltx|drv|tikz|sty|def|cfg|fd|cls|clo|lco|bbx|cbx|lbx|dbx|bib|bst|ist|dtx|fdd|ins)$'
```

For projects with text-only PGF files, add `pgf|` alongside `tikz|` in the pattern. Binary PGF images share that extension.

Install the hook with `pre-commit install`. Run `pre-commit run --all-files` to check the repository. This hook requires an installed tift executable. Change `entry` to `tift` if your preferred hook writes formatting before a commit.

## GitHub Actions for a LaTeX project

```yaml
name: LaTeX formatting
on: [push, pull_request]
permissions:
  contents: read
jobs:
  format:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.99.1
      - name: Install tift
        run: cargo install tift --version 0.5.0 --locked --registry crates-io
      - name: Check formatting
        run: tift --no-cache --check .
```

Pin a release version to keep shared project tooling consistent. Commit `tift.toml` and ignore generated TeX outputs. A formatting difference returns 1 and fails the check.

## Selections

Editors with one-based line selections can pass `--lines '10-25'` while sending the whole document. Parsing and width calculation use complete-document context; unselected lines retain their bytes. Cross-boundary changes are retained and reported, so extend a selection to the full paragraph or block when required.
