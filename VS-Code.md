# tift for VS Code

Use the tift extension as the default formatter for LaTeX and BibTeX. It formats documents and selections in trusted workspaces and uses the actual document path to resolve project rules. The first release includes tift 0.2.4 for Windows x64, Linux x64 (glibc), and both Intel and Apple Silicon Macs. Use VS Code 1.110 or later. Existing LaTeX Workshop formatter setups can use the [fallback below](#latex-workshop-fallback).

## Install

Download the matching `.vsix` from the [extension releases](https://github.com/PrimeX-06/tift-vscode/releases/latest). In VS Code, run **Extensions: Install from VSIX…** and select the file. Open a `.tex` or `.bib` file, run **Format Document With… → Configure Default Formatter**, and choose **tift**. LaTeX Workshop can still compile and preview your document.

## Workspace settings

Run **Preferences: Open Workspace Settings (JSON)** and merge these settings to format both file types on save.

```json
{
  "[latex]": {
    "editor.defaultFormatter": "primex06.tift-vscode",
    "editor.formatOnSave": true
  },
  "[bibtex]": {
    "editor.defaultFormatter": "primex06.tift-vscode",
    "editor.formatOnSave": true
  }
}
```

For manual formatting, set `editor.formatOnSave` to `false` and run **Format Document** or **Format Selection**. Selection formatting uses the whole document as context.

## Executable and configuration

The extension uses `tift.executablePath` when set. Otherwise it looks for `tift` on `PATH`, then uses its bundled executable. Set `tift.executablePath` to an absolute path if you want to select a specific CLI version.

The extension passes the document's actual filename to tift, so `tift.toml`, filename overrides, and `% !TEX root` resolve from that file. Project and global TOML entries override editor preferences key by key. Use **Tift: Show Effective Configuration** to inspect the values for the active file. [Project configuration](Configuration-Guide) · [Project context](Project-Context)

## Troubleshooting

| Symptom | Check |
|---|---|
| Formatting is unavailable | Verify workspace trust and the language mode, then select **tift** as the default formatter. |
| An unexpected CLI version runs | Check `tift.executablePath` and your `PATH`. Restart VS Code after changing `PATH`. |
| Prose keeps its original line breaks | Enable `wrap.mode = "wrap"` in `tift.toml` or set `tift.format.wrapMode`. |
| A chapter's syntax is misread | Check the root path in `% !TEX root` and the project's declarations. |

Run **Tift: Show Output** for diagnostics and enable `tift.trace` for stage details. For all editor settings and commands, see the [extension repository](https://github.com/PrimeX-06/tift-vscode).

## LaTeX Workshop fallback

LaTeX Workshop can run tift through its configurable `latexindent` adapter. The adapter passes a temporary copy of the LaTeX buffer to tift and reads the result from stdout.

Install the tift CLI and LaTeX Workshop. Verify `tift --version` in the VS Code terminal and restart VS Code after changing `PATH`. You can also set `latex-workshop.formatting.latexindent.path` to an absolute path, such as `C:/Tools/tift/tift.exe`. [Install tift](Getting-Started) · [Install LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)

Run **Preferences: Open Workspace Settings (JSON)** and merge the following settings:

```json
{
  "latex-workshop.formatting.latex": "latexindent",
  "latex-workshop.formatting.latexindent.path": "tift",
  "latex-workshop.formatting.latexindent.args": ["--print", "%TMPFILE%"],
  "[latex]": {
    "editor.defaultFormatter": "James-Yu.latex-workshop",
    "editor.formatOnSave": true
  }
}
```

Open a `.tex` file in LaTeX language mode and run **Format Document**. Set `editor.formatOnSave` to `false` for manual formatting. `--print` writes the result to stdout, and `%TMPFILE%` supplies the temporary input. Use the `latex-workshop.formatting.latexindent.*` settings for the adapter.

### Project formatting rules

The adapter creates its temporary file in the document directory. Configuration discovery starts there, and filename-specific overrides match the temporary name. Keep `% !TEX root` comments relative to the chapter. [Project configuration](Configuration-Guide) · [Project context](Project-Context)

To use a specific config file, replace the adapter's `args` array with:

```json
["--print", "--config", "C:/Projects/paper/tift.toml", "%TMPFILE%"]
```

### Troubleshoot the adapter

| Symptom | Check |
|---|---|
| Executable not found or `ENOENT` | Verify `tift --version`, restart VS Code after changing `PATH`, or use an absolute executable path. |
| Wrong formatter or no format on save | Check the LaTeX language mode and `[latex].editor.defaultFormatter` and `editor.formatOnSave`. |
| Unknown CLI option | Replace the adapter's argument list with `--print` and `%TMPFILE%` before adding tift flags. |
| Docker adapter runs a different executable | `latex-workshop.docker.enabled = false` selects local execution and also affects LaTeX Workshop builds. |

Open **View: Toggle Output** and select **LaTeX Workshop** for adapter diagnostics. Use `tift --show-config path/to/main.tex` to inspect CLI configuration for the original file.
